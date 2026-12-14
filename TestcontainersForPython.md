# Using Testcontainers for testing different Python versions
*December 14, 2026*
>There are many different Python versions, but how can you test your code against all of them?

Let's assume you are developing an agent for finding a hotel. The first request gives you 42 hotels near the desired location. 
Now you need to make a request for each hotel to find available rooms. To emulate a slow upstream service, we will use a FastAPI server that returns the last digit of `item_id` with a hardcoded delay of 1 second.

**`server.py`**
```python
import uvicorn
import asyncio
from fastapi import FastAPI

app = FastAPI()

@app.get("/info/{item_id}")
async def info(item_id: int):
    await asyncio.sleep(1)
    return item_id % 10

@app.get("/health")
async def health():
    return {"status": "ok"}

uvicorn.run(app, host="0.0.0.0", port=8000)
```

## Linear processing

Now we create a trivial client that makes requests one by one, output the returned digits to the console and measures elapsed time.

**`linear.py`**
```python
import os
import time

import requests

SERVER_URL = os.environ.get("SERVER_URL", "http://127.0.0.1:8000/")
NUMBER_OF_TASKS = int(os.environ.get("NUMBER_OF_TASKS", "42"))

start = time.perf_counter()

for i in range(NUMBER_OF_TASKS):
    response = requests.get(SERVER_URL + "info/" + str(i), timeout=10)
    print(response.text, end="")

print()
print("%.4f" % (time.perf_counter() - start))

```

The result will be like this:
```
012345678901234567890123456789012345678901
42.5909
```
All last digits are in order and elapsed time is slightly more than 42 seconds.

## Async processing

The `async/await` approach performance is much better in this case:

**`async.py`**
```python
import os
import time

import asyncio
import httpx

SERVER_URL = os.environ.get("SERVER_URL", "http://127.0.0.1:8000/")
NUMBER_OF_TASKS = int(os.environ.get("NUMBER_OF_TASKS", "42"))

async def async_payload(client, i):
    response = await client.get(SERVER_URL + "info/" + str(i), timeout=10)
    print(response.text, end="")

async def async_run():
    async with httpx.AsyncClient() as client:
        tasks = [async_payload(client, i) for i in range(NUMBER_OF_TASKS)]
        await asyncio.gather(*tasks)

start = time.perf_counter()

asyncio.run(async_run())

print()
print("%.4f" % (time.perf_counter() - start))
```

The response would be like the following:
```
012342345678956789012345678901012345678901
1.5528
```

The order is not guaranteed, and the elapsed time is about 1.5 seconds, close to the time of a single request. 
The performance will vary depending on the hardware setup and other running tasks on the system.

## Threads approach

Now we try to use threads:

**`threads.py`**
```python
import os
import time

from concurrent.futures import ThreadPoolExecutor
import requests

SERVER_URL = os.environ.get("SERVER_URL", "http://127.0.0.1:8000/")
NUMBER_OF_TASKS = int(os.environ.get("NUMBER_OF_TASKS", "42"))

def payload(i):
    response = requests.get(SERVER_URL + "info/" + str(i), timeout=10)
    print(response.text, end="")


def threads_run():
    with ThreadPoolExecutor(max_workers=NUMBER_OF_TASKS) as executor:
        for i in range(NUMBER_OF_TASKS):
            result = executor.submit(payload, i)
            # in real project results shouldn't be ignored

start = time.perf_counter()
threads_run()

print()
print("%.4f" % (time.perf_counter() - start))
```

The output looks something like this:
```
120345687910243567809123456879401235798601
1.0779
```

On my machine, it was even faster than the async approach, though a thorough performance comparison is outside the scope of this article. With a large enough number of tasks, total time won't stay around 1 second: you'll start hitting bottlenecks.

## Testing against multiple Python versions

On your machine you work with a relatively new Python version, but what versions are compatible with your code? Many companies still run older versions, sometimes well past their end-of-life date. I suggest using Testcontainers 
for the parametrized compatibility tests, where you can set Python version, different implementations and other parameters configuring environment variables. Our example is very small, so here is a script that tests each Python version with three different implementations in a loop:

**`run_matrix.py`**
```python
from pathlib import Path

from testcontainers.core.container import DockerContainer
from testcontainers.core.network import Network
from testcontainers.core.wait_strategies import HttpWaitStrategy


class Approach:
    name: str
    dependencies: str

    def __init__(self, name: str, dependencies: str):
        self.name = name
        self.dependencies = dependencies


def main():
    server_path = Path(__file__).resolve().with_name("server.py")
    with (
        Network() as network,
        DockerContainer("python:3.12-slim")
                .with_volume_mapping(str(server_path), "/app/server.py", "ro")
                .with_network(network)
                .with_network_aliases("server")
                .with_exposed_ports(8000)
                .waiting_for(HttpWaitStrategy(8000, "/health").for_status_code(200))
                .with_command(
            "sh -c 'pip install fastapi uvicorn && python -u /app/server.py'"
        )
    ):
        url = "http://server:8000/"

        approaches = [Approach("linear", "requests"),
                      Approach("async", "httpx"),
                      Approach("threads", "requests")]

        print(" | Python", end=" | ")
        for approach in approaches:
            print(approach.name + " output", end=" | ")
            print(approach.name + " time", end=" | ")
        print()
        print(" | ---", end=" | ")
        for _ in approaches:
            print("---", end=" | ")
            print("---", end=" | ")

        for i in range(3, 16):
            print()
            print(" | 3." + str(i), end=" | ")
            for approach in approaches:
                with (
                        DockerContainer("python:3." + str(i) + "-slim")
                                .with_volume_mapping(str(server_path.with_name(approach.name + ".py")),
                                                     "/app/" + approach.name + ".py", "ro")
                                .with_network(network)
                                .with_env("SERVER_URL", url)
                                .with_command(
                            f"sh -c 'pip install " + approach.dependencies + " && python -u /app/" + approach.name + ".py'"
                        )
                ) as client:
                    wrapped = client.get_wrapped_container()
                    previous_line = ""
                    last_line = ""
                    full = ""
                    for line in wrapped.logs(stream=True, follow=True, stdout=True, stderr=True):
                        previous_line = last_line
                        last_line = line.decode("utf-8", errors="replace").strip()
                        full += last_line + "\n"

                    result = wrapped.wait()
                    if result["StatusCode"] != 0:
                        print("PROCESS FAILED", end=" | ")
                        # uncomment the line below to see a full log from the failed container
                        # print("error: " + full, end=" | ")
                        print("", end=" | ")
                    else:
                        result = previous_line
                        if len(result) != 42:
                            print("WRONG RESULT: " + result, end=" | ")
                        else:
                            print(result[0:10] + "...", end=" | ")
                        print(last_line, end=" | ")

if __name__ == "__main__":
    main()

```

It generates a Markdown table, that looks like this:

| Python | linear result | linear time | async result | async time | threads result | threads time | 
 | --- | --- | --- | --- | --- | --- | --- | 
 | 3.3 | 0123456789... | 42.2135 | PROCESS FAILED |  | 0136287549... | 1.1500 | 
 | 3.4 | 0123456789... | 42.2192 | PROCESS FAILED |  | 1056472398... | 1.1218 | 
 | 3.5 | 0123456789... | 60.0120 | PROCESS FAILED |  | 0367142589... | 1.1244 | 
 | 3.6 | 0123456789... | 42.2154 | PROCESS FAILED |  | 2415360921... | 1.1571 | 
 | 3.7 | 0123456789... | 42.1982 | 0123456789... | 1.3295 | 2710436859... | 1.1699 | 
 | 3.8 | 0123456789... | 42.1901 | 2104763890... | 1.3234 | 2304174356... | 1.1025 | 
 | 3.9 | 0123456789... | 42.1787 | 1023486597... | 1.6724 | 0628157943... | 1.1615 | 
 | 3.10 | 0123456789... | 42.2471 | 0132547869... | 1.3770 | 9413026208... | 1.1196 | 
 | 3.11 | 0123456789... | 42.1710 | 0124536780... | 1.1762 | 0132475896... | 1.1580 | 
 | 3.12 | 0123456789... | 42.1674 | 0124536793... | 1.2226 | 0251463789... | 1.1076 | 
 | 3.13 | 0123456789... | 42.1657 | 6024135923... | 1.3000 | 0432168579... | 1.1526 | 
 | 3.14 | 0123456789... | 42.1897 | 4901234587... | 1.3950 | 3120495708... | 1.1336 | 
 | 3.15 | 0123456789... | 54.9411 | 5280132416... | 1.2257 | 0512746938... | 1.0826 |

Most combinations succeed here, except for the async approach on Python 3.6 and earlier[^1]. Of course, this isn't a comprehensive test suite; the HTTPX version installed on Python 3.7 differs from the one installed on Python 3.15.

Many developers would rather pin a Python version indefinitely, but that isn't really an option since every version eventually reaches end-of-life.
If you're on 3.14 now, start testing against 3.15 before upgrading becomes an urgent fire drill. It's much easier to stay ahead of upgrades than to do a disruptive migration that halts other work.

## Testcontainers perspective

This is a toy example. But if you deploy to Kubernetes, you ship not only your code, you ship the base container with it. And sometimes you must change the base container because of security reasons. A company might switch vendors, which can force even the underlying operating system to change. Python, Node.js, Java, Go, and even Rust require periodic version updates. And this is only the tip of the iceberg: libraries keep changing, and even your own microservices sometimes have to work with different versions of each other.

For complex systems, maintaining VMs for every supported combination is a headache. Testcontainers offers a practical way to write parametrized tests across different configurations.

[^1]: `asyncio` was introduced in Python 3.4, but sample code for Python 3.4 - 3.6 out of scope of this article

# Using Testcontainers to test different approaches to concurrency in Python
*December 14, 2026*
>There are many different Python versions, but how can you test your code against all of them?

Let's assume you are developing an agent for finding a hotel. The first request gives you 42 hotels near the desired location. 
Now you need to make a request for each hotel to find available rooms. To emulate the load, we will use a FastAPI server that returns the last digit of `item_id` in the request with the hardcoded delay of 1 second.

```python
import uvicorn
import asyncio
from fastapi import FastAPI

app = FastAPI()

@app.get("/info/{item_id}")
async def root(item_id: int):
    await asyncio.sleep(1)
    return item_id % 10

@app.get("/health")
async def root():
    return

uvicorn.run(app, host="0.0.0.0", port=8000)
```

## Linear processing

Now we create a trivial client that makes requests one by one, output the returned digits to the console and measures time.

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
All last digits are in order and elapsed time is a little bit bigger than 42 seconds.

## Async processing

The better approach is to use `async/await` approach:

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
    client = httpx.AsyncClient()
    try:
        tasks = [async_payload(client, i) for i in range(NUMBER_OF_TASKS)]
        await asyncio.gather(*tasks)
    finally:
        await client.aclose()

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
Of course, the performance will vary depending on the hardware setup and other running tasks on the system.

## Threads approach

Now we try to use threads:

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

The response would be like the following:
```
120345687910243567809123456879401235798601
1.0779
```

On my machine it was even faster than the async approach, but performance comparison is beyond this article. 
With the number of tasks large enough, the total time will not be around 1 second, you will encounter bottlenecks.

## Matching with Python versions

On your machine you work with a relatively new Python version, but what versions are compatible with your code? A lot of companies 
are trying to use old versions, sometimes after their end-of-life date. I suggest using Testcontainers 
for the compatibility test. Here is the script that checks different approaches against different Python versions:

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
            print(approach.name + " result", end=" | ")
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

It generates a Markdown table with the results, something like this:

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

Here you can see that all combinations work fine, except for an async approach with Python 3.6 and below[^1]. Of course, this is nothing like a complete test suite; HTTPX library installed for Python 3.7 is different from installed for Python 3.15.

Many developers would rather pin a Python version forever, but there is no such an option: each version has an end-of-life date on it. If you use 3.14 now, start running tests on 3.15 before this is a top priority. I think it's better to avoid challenging migrations that stop everything else.  

## Testcontainers perspective

Of course, this is a toy example. But if you deploy to Kubernetes, you ship not only your code, you ship the base container with it. And for security reasons the base container can be changed, it is a variable. Company can make a deal with another vendor, and it can be required to change even the operating system. Not only Python versions are changing; Node.js, Java, Go, even Rust are changing. And this is only the tip of the iceberg: libraries are changing, your own microservices sometimes need to work with different versions of each other.    

For the complex software systems maintaining VMs for every supported combination can be a real nightmare. Testcontainers are a practical approach to develop parametrized tests that can cover different configurations. 

[^1]: `asyncio` was introduced in Python 3.4, but modern idiomatic code doesn't work there.

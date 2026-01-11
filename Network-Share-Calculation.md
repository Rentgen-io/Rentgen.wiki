## Why it matters
When an API feels slow, teams almost always assume the backend is the problem. In practice, a large part of the response time is often spent on the network path itself. Without separating these two, performance discussions quickly turn into guesswork.

Network Share Calculation answers a simple but rarely measured question: how much of the API response time is actually network latency.

## What was tested
Rentgen compares two values collected during a normal test run:
- the best (lowest) ping result
- the median API response time across generated requests

From these, it calculates the percentage of time spent on the network relative to the total response time.

To avoid noise, this insight is only evaluated when the median response time is at least 300 ms. Faster endpoints are excluded because network share is rarely the limiting factor there.

## How to read the result
The output is intentionally simple:
- network share < 30% → OK
- 30–49% → Warning
- ≥ 50% → Fail

A high network share does not mean the backend is slow. It usually means the API is far away, routed inefficiently, or accessed through too many layers.

## Why Rentgen checks this
Most tools show response time but don’t explain where that time is spent. Network Share Calculation turns vague “API is slow” complaints into a measurable signal and helps teams avoid optimizing the wrong thing.

When this insight flags an issue, Rentgen also provides a ready-to-share bug report with all relevant numbers to speed up investigation.

Read the full story on rentgen.io →  
https://rentgen.io/api-stories/network-share-calculation.html

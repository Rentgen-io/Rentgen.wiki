## Why it matters
Performance problems usually start long before load testing.
APIs are often slow even when nobody is using them — and functional tests rarely make that visible.

Median response time shows what a *typical* request actually experiences, not best-case or cached results.

## What was tested
Rentgen executes many real API requests generated from a single valid cURL.
Requests are sent sequentially, without concurrency.

For each run, Rentgen measures response times and calculates the median.

Expected behavior:
- median response time ≤ 500 ms
If the median exceeds this threshold, the test fails.

## Why median is important
Averages lie.
One fast response can hide multiple slow ones.

Median cuts through that noise.
If the median is slow, the API is slow — even if some requests look fine.

## Why this is important without load
A slow API under no load is a bigger warning sign than a slow API under pressure.
It usually points to inefficient queries, blocking logic, or unnecessary work executed on every request.

These problems are baked into the system and won’t fix themselves with scale.

## Why Rentgen checks this
Rentgen generates real requests as part of normal API testing.
That makes performance visible by default — without a separate tool or test phase.

This helps teams catch slow behavior early, before it becomes a production problem.

Read the full story on rentgen.io →  
https://rentgen.io/api-stories/performance-insights-median-response-time.html

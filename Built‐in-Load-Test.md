## Why it matters
Load testing is usually postponed until “later”. Later often means production, real data, and real users. By then, performance problems are expensive to diagnose and even more expensive to fix.

Rentgen’s built-in load test answers a simpler, earlier question: does this API already slow down when you add a little concurrency?

## What was tested
Rentgen runs a lightweight concurrent load using the same request you already validated functionally. You only choose:
- number of threads (1–100)
- total number of requests (1–10 000)

No extra tools, scripts, or setup.

During execution, Rentgen measures response time percentiles and evaluates them against opinionated thresholds:
- median < 500 ms → Pass  
- median < 1000 ms → Warning  
- median ≥ 1000 ms → Fail  

## Why this is valuable
Ten parallel requests is not real traffic. It’s barely a warm-up.  
If an API already slows down at this level, it usually points to problems that already exist:
inefficient queries, blocking I/O, missing caching, N+1 patterns, or pool saturation.

Sequential manual testing hides these issues. A small amount of concurrency exposes them early.

## Why Rentgen checks this
Because performance degradation rarely appears suddenly. It starts small, looks harmless, and grows quietly. Rentgen makes that moment visible while fixing it is still cheap.

Read the full story on rentgen.io →  
https://rentgen.io/api-stories/load-test.html

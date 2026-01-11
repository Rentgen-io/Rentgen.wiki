## Why it matters
API response times are meaningless without a network baseline.  
If network latency is high, slow responses may have nothing to do with backend performance at all.

Most teams skip ping checks and jump straight to response time metrics. That’s how performance discussions turn into guesswork instead of diagnosis.

## What was tested
Rentgen measures basic network latency to the API host before any application logic executes.

The check is intentionally simple:
- 5 ping probes are sent to the target host
- At least 3 out of 5 must be ≤ 100 ms
- If 3 or more exceed 100 ms, the check fails

This is designed for typical internal testing: same region, same network, VPN, or staging environment.

## Why this can fail
High ping usually points to infrastructure problems, not application code:
- wrong region or routing
- DNS resolving to unexpected endpoints
- overloaded gateways or proxies
- unnecessary network hops
- packet loss or congestion

When ping is high, optimizing the API itself is often the wrong first move.

## Why Rentgen checks this
Ping acts as a guardrail. It prevents teams from blaming the API when the real issue is the path to it.

If the baseline is unhealthy, performance conclusions cannot be trusted. Rentgen makes that visible early and explicitly.

Read the full story on rentgen.io →  
https://rentgen.io/api-stories/ping-latency.html

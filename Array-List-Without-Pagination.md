## Why it matters
Unpaginated list endpoints almost always start with the same assumption: “it won’t be that many records”. Then real data arrives. Response sizes grow, latency increases, clients slow down, and fixing it is suddenly expensive.

This is not a functional bug. It is design debt that turns into outages later.

## What was tested
Rentgen detects GET endpoints that:
- return a JSON array (list / collection)
- have no query parameters controlling size or navigation

This pattern usually means an unbounded “return everything” endpoint.

## Why this is risky
When a collection endpoint has no pagination or limits:
- response size grows linearly with data growth
- latency and memory usage increase over time
- mobile and low-bandwidth clients suffer first
- client-side pagination does not help (the full dataset is already transferred)

The worst part is that this failure mode is delayed. Everything works fine early on, then breaks under real usage.

## Why this is a warning, not a fail
Sometimes an endpoint is intentionally bounded:
- a hard server-side limit exists
- the list is truly small and cannot grow

Rentgen flags this as a **warning** to force the question: is this endpoint intentionally bounded, or was pagination simply forgotten?

## How to react
If the list can grow, add pagination early. It is cheap now and expensive later. Support limits, paging, or cursors, and enforce a safe default.

If product insists it will never grow, add a hard limit anyway. That way the API stays safe even if assumptions turn out to be wrong.

## Why Rentgen checks this
Because manual testing rarely catches design risks. A list response “works”, so nobody questions it. Rentgen makes this risk visible early and provides a ready-to-copy bug report when you need to raise it with the team.

Read the full story on rentgen.io →  
https://rentgen.io/api-stories/array-list-without-pagination.html

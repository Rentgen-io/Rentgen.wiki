## Why it matters
`404 Not Found` is one of the most basic API signals: *this endpoint does not exist*.

When an API returns `200 OK` for a non-existent endpoint, clients receive a false signal. Debugging becomes guesswork, because the API claims everything is valid when it is not.

This issue is far more common than teams expect — even in mature production systems.

## What was tested
- A valid API request is taken
- The URL path is deliberately corrupted by appending non-existent segments
- The request is otherwise unchanged

**Expected:** `404 Not Found`  
**Observed:** `200 OK`  
**Result:** 🔴 Fail

## Why this is a real problem
Returning success for missing endpoints breaks the API contract.

Instead of a clear error:
- developers debug headers, payloads, auth, permissions
- monitoring shows everything as “healthy”
- real issues surface only through user complaints or support tickets

By the time it’s noticed, clients often already depend on the broken behavior.

## Common causes
- catch-all routes returning default responses
- gateways or proxies rewriting paths
- frameworks overriding default 404 handling
- “temporary” compatibility logic left in production

## Why Rentgen checks this
Because this bug hides in plain sight.

It doesn’t crash systems.  
It doesn’t trigger alerts.  
It quietly wastes engineering time and erodes trust in API behavior.

**Read the full story:**  
https://rentgen.io/api-stories/404-not-found-handling.html

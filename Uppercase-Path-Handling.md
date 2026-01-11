## Why it matters
URL paths are usually case-sensitive.
That means `/v1` and `/V1` are different resources — and that’s fine, as long as the API communicates it clearly.

The problem starts when the API responds with misleading status codes.
Instead of a clear signal, developers are sent debugging in the wrong direction.

## What was tested
Rentgen takes a valid request and converts only the URL path to uppercase.
Everything else stays exactly the same.

The API is expected to either:
- return `404 Not Found` if paths are case-sensitive, or
- return `2xx` if paths are normalized internally

Anything else is considered misleading behavior.

## Why this is important
When an API responds with `400`, `403`, or `500` for a simple path casing mistake, developers start debugging payloads, headers, and authentication.
The real issue — a single uppercase letter — hides in plain sight.

This bug doesn’t break systems.
It silently burns engineering time.

## Why Rentgen checks this
Almost nobody tests path casing manually.
It feels too small, too embarrassing, and too unlikely — until it happens.

Rentgen runs this check automatically to ensure the API gives clear, predictable signals when a resource does not exist.

Read the full story on rentgen.io →  
https://rentgen.io/api-stories/uppercase-path-handling.html

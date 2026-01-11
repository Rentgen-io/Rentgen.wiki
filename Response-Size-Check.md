## Why it matters
Large API responses rarely look like bugs at first. The endpoint works, the JSON is valid, and clients receive data. That’s exactly why oversized responses survive unnoticed until performance degrades, mobile clients suffer, and nobody remembers when it started.

Response size is a design signal. If it is big today, it will almost always get worse over time.

## What was tested
During normal test execution, Rentgen observes response sizes. No special requests, no load testing. If **any single JSON response exceeds 100 KB**, the check fails.

The limit is intentionally strict. Megabyte-sized JSON payloads are almost never a good default for APIs used by web or mobile clients.

## Why this becomes a real problem
Oversized responses usually mean:
- overfetching (too many fields returned by default)
- missing pagination
- missing filtering or field selection
- internal or debug data leaking into public responses

The impact is practical, not theoretical:
- slower responses, especially on mobile networks
- higher memory usage on clients
- slower parsing and rendering
- increased bandwidth costs
- clients tightly coupled to bloated payloads

Client-side pagination does not fix this. By the time the client paginates, the data has already been transferred and parsed.

## Why teams miss this
Manual testing focuses on correctness, not scale. A response “looks fine” in a tool, so nobody questions its size. By the time performance problems appear, clients already depend on the response shape, making fixes expensive and risky.

## Why Rentgen checks this
Because oversized responses quietly turn into long-term performance and maintenance problems. Rentgen catches them automatically, early, during normal testing.

When the check fails, Rentgen also provides a ready-to-copy bug report with the measured size and concrete design-level suggestions, so the issue can be addressed before it becomes painful.

Read the full story on rentgen.io →  
https://rentgen.io/api-stories/response-size-check.html

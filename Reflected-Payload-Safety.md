## Why it matters
When an API reflects user input back in error responses, it creates a silent security risk.
Even if the API returns only JSON, that response is often rendered later by web apps, mobile WebViews, admin dashboards, logs, or internal tools.

Once reflected input reaches any UI layer, it can turn into reflected XSS.

## What was tested
Rentgen sends a request containing script-like input and checks that:
- the API rejects it with a proper client error (400 or 422)
- the response does not include the original payload in any form

## Why this is important
Reflected input is rarely added intentionally.
It usually comes from “helpful” error messages copied across endpoints.
Everything works, tests pass, and the issue stays invisible until someone renders the response.

At that point, the problem is no longer theoretical.

## How teams usually miss this
Because JSON is assumed to be safe.
Because error messages feel harmless.
Because no one tests how errors are displayed downstream.

## Why Rentgen checks this
This is an easy mistake to prevent and a painful one to explain later.
Rentgen flags it early so bad patterns don’t get copied across the API.

Read the full story on rentgen.io →  
https://rentgen.io/api-stories/reflected-payload-safety.html

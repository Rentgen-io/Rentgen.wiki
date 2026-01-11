## Why it matters
Domain names are effectively case-insensitive in real-world usage.
DNS, browsers, proxies, and client libraries all treat `api.example.com` and `API.EXAMPLE.COM` as the same host.

If an API breaks when the domain casing changes, it usually means something in the infrastructure is incorrectly treating the host as case-sensitive.

## What was tested
Rentgen takes a valid request and changes only one thing: the domain casing.
The host is converted to uppercase, while everything else remains identical.

The expected behavior is simple: the API should respond the same way as with a lowercase domain.

## Why this is important
This bug is rare, which is exactly why it’s dangerous.
When it happens, developers debug payloads, headers, authentication, and query params — never suspecting capitalization.

Most failures here come from misconfigured proxies, gateways, or local development setups, not application logic.

## Why Rentgen checks this
Almost nobody tests this manually.
When it fails, it wastes hours on debugging something that should never matter.

Rentgen runs this check automatically and catches infrastructure-level instability early.

Read the full story on rentgen.io →  
https://rentgen.io/api-stories/uppercase-domain-handling.html

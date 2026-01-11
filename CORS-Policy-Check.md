**Rentgen API Stories · January 2026**

This check looks at how an API is exposed to browsers by inspecting its CORS configuration.
It does not judge security. It answers a more fundamental question: is this API meant to be private or public?

Rentgen detects whether the API:
- restricts access to specific origins (typical for private, browser-based APIs), or
- allows requests from any origin (typical for public integration APIs).

CORS configuration is only correct in context.
A private API using cookies should usually restrict origins.
A public API using explicit bearer tokens can safely allow open origins.

The most common problem is not open CORS itself, but open CORS combined with browser-managed credentials.
That combination is frequently missed and often introduced accidentally.

This check is marked as **Info** to force teams to make the decision consciously, early.

Full explanation and examples: https://rentgen.io/api-stories/cors-policy-check.html
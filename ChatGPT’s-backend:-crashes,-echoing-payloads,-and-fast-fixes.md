I pointed a Rentgen at one of ChatGPT’s browser-facing backend endpoints — the exact cURL request captured from the Network tab. What started as a small experiment turned into something more interesting: three real issues surfaced, and all three were fixed within days of being publicly documented.

This wasn’t fuzzing thousands of payloads. It was one real user request, automatically mutated into edge cases: oversized bodies, invalid types, missing fields, alternative methods, and unexpected auth states. Here’s what broke.

**⚙️ What I tested**
```
Endpoint: https://chatgpt.com/backend-api/f/conversation/prepare
```

**Results overview:**

![overview](https://media.licdn.com/dms/image/v2/D4D12AQHg4vDIjT3X3g/article-inline_image-shrink_1500_2232/B4DZnc6JjgHsAU-/0/1760347856986?e=1769040000&v=beta&t=OOrLurTXgd7Cm4Ox80Tdf0Xy2IC1lXAScG4-G2AiUyE)

## 1. Large payloads caused a backend 500

Sending ~10 MB of JSON didn’t produce 413 Payload Too Large — the server simply crashed with a 500.
That means input-size validation was happening too late, inside deeper logic instead of at the boundary.
Not catastrophic, but definitely not expected from a hyperscale API.

A few days later, the 500 disappeared. The endpoint now handles the condition gracefully.

## 2. The fix introduced another problem: the API echoed the entire invalid payload back

After the crash was fixed, invalid payloads started returning: `422 Unprocessable Entity` plus the full original user input (including all 10 MB)

![alt](https://media.licdn.com/dms/image/v2/D4D12AQFGf48aR8-BnQ/article-inline_image-shrink_1000_1488/B4DZp.pn6MJIAY-/0/1763061436081?e=1769040000&v=beta&t=wZ3ENJ195v44fNXuztINxm18qVVc8kTDgDonCoPs7gg)

This is a well-known anti-pattern for three reasons:

**Security**: reflected input is a building block for XSS chains if any UI surface misbehaves.

**Performance**: 10 MB in → 10 MB out = 20 MB per request, plus CPU/memory overhead.

**Design**: production APIs should return minimal error messages, not full user submissions.

Again — within days of documenting it, the echo behavior disappeared and error responses became minimal.

## 3. CORS rules were overly permissive

Originally, the endpoint behaved as if it was callable from anywhere. Even with tokens and firewalls in place, overly-broad CORS on sensitive endpoints is still unnecessary exposure — and usually considered bad hygiene.

Shortly after publication, this changed too: cross-origin behavior tightened.

**Why this is interesting**

This wasn’t a targeted security audit. It was one captured browser request, run through automated input mutations — the kind of tests most teams never apply to their own APIs.

Yet from that single request came:

* a crash on large inputs

* a regression that mirrored user payloads

* overly-permissive CORS behavior

And all three were fixed almost immediately after being published. That is very impressive.

In nearly 20 years of testing, I haven’t seen a large company respond to findings this quickly, three times in a row. Whatever else one might say about OpenAI, their engineering response time is world-class.

The APIs behind AI systems are still just APIs: human, imperfect, and occasionally surprising. Mutation-style testing — even applied to a single real request — can surface issues that traditional happy-path automation never touches.

If one browser cURL can reveal this much, it raises a simple question: `How many similar issues sit undiscovered in everyday production APIs?`
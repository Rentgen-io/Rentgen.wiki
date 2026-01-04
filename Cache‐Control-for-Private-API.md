**Why it matters**  
HTTPS does not prevent caching. Browsers, mobile WebViews, proxies, and CDNs may still store API responses unless explicitly told not to.  
If private or authenticated responses are cacheable, sensitive data can be left behind without any attack involved.

**What was tested**  
- **TEST:** Cache-Control for Private API  
- **Scope:** Authenticated / private API responses  
- **Expected:** Explicit cache restriction  
  - `Cache-Control: no-store` and/or `private`  
  - often combined with `no-cache, must-revalidate`  
- **If missing:** 🔴 Fail (not a warning)

**Why this is a fail**  
This is not hygiene — it’s a real data exposure risk.  
Cacheable private responses can lead to:
- account data appearing after logout (Back / refresh)
- tokens or identifiers persisting on disk
- PII remaining in browser or proxy caches

**Who should care**  
Any API returning user-specific or sensitive data:
- fintech, healthcare, government portals
- internal admin tools and dashboards
- B2B systems using sessions, cookies, or bearer tokens

“Internal only” does not eliminate caching risks.

**Common misconceptions**
- `no-cache` does **not** mean “do not store” — it means “revalidate before reuse”
- “API-only” does not mean “no browser or proxy caching”
- gateways and reverse proxies often override headers inconsistently

**Pragmatic default fix**
Disable caching explicitly for private endpoints:
- `Cache-Control: no-store, private`
- often add `no-cache, must-revalidate`
- sometimes add `Pragma: no-cache` and `Expires: 0` for legacy clients

**Why this check exists in Rentgen**  
Because simple, boring mistakes cause real incidents.  
This check is fast, easy to fix, and high impact when missed.

[Read the full story on rentgen.io →](https://rentgen.io/api-stories/cache-control-for-private-api.html)

## API Story: HSTS (Strict-Transport-Security)
_The header that prevents silent HTTP downgrade_

HTTPS is everywhere — until it isn’t.
Most APIs work fine without HSTS, which is exactly why teams forget it.
Nothing crashes, nothing fails, but the security posture quietly gets weaker.

### What was tested
Rentgen checks HTTPS responses for the presence of the
`Strict-Transport-Security` header.

- If the header is missing → 🟠 **Warning**
- The API still works, so this is not a failure

### Why this matters
HSTS tells clients (especially browsers) one simple rule:
**always use HTTPS for this host, never downgrade to HTTP**.

Without HSTS:
- HTTPS is negotiated, not enforced
- clients may accept HTTP on first contact
- downgrade scenarios (like SSL stripping) remain possible on untrusted networks

OWASP commonly recommends HSTS as part of transport-layer protection,
because it reduces accidental or forced HTTP usage where HTTPS should be mandatory.

### Why this is a warning, not a bug
Many APIs are consumed server-to-server or by mobile apps.
In those cases, clients often hardcode HTTPS and don’t rely on HSTS behavior.

That’s why Rentgen doesn’t fail the API —
it forces an intentional decision instead of an accidental omission.

### Who should take this seriously
- APIs called from web frontends (browser traffic)
- systems using cookies or session-based authentication
- platforms sharing domains across frontend, API, and auth
- public-facing services behind CDNs or legacy proxies

### Why this check exists
Missing HSTS won’t break anything.
It won’t show up in tests.
But it removes a layer that prevents silent HTTP downgrade.

Rentgen includes this check to turn forgotten security into a deliberate choice.

➡️ **Full story:** https://rentgen.io/api-stories/hsts-strict-transport-security.html

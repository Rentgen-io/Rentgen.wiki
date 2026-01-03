## API Story: Clickjacking Protection  
_When your UI can be clicked through someone else’s page_

Clickjacking is one of those findings that often gets ignored because nothing crashes.
Your API can work perfectly — but if your web app can be framed,
a real user can be tricked into clicking actions they never intended.

### What was tested
Rentgen checks whether standard clickjacking protections are enabled on web responses:
- `X-Frame-Options` (`DENY` or `SAMEORIGIN`)
- or a modern `Content-Security-Policy` rule with `frame-ancestors`

### What Rentgen found
- Missing `X-Frame-Options`
- Missing `CSP frame-ancestors`
- Result: the page can potentially be embedded and UI actions can be clicked through overlays

**Status:** 🟠 Warning

### Why this is a warning (not a bug)
This is not a functional defect.
Endpoints still behave correctly.
The risk appears only when a malicious site frames your app and tricks a real user into clicking
hidden actions — approvals, settings changes, payments, permissions.

That’s why Rentgen treats this as a risk amplifier, not a crash.

### When it matters
You should take this seriously if your product includes:
- financial actions
- permission or role changes
- account or security settings
- admin or internal tooling

Fintech, government portals, and enterprise systems are especially exposed.

### When it can be ignored
If the page is intentionally embeddable (widgets, dashboards)
or truly read-only, this warning may be acceptable —
but it should be a conscious, documented decision.

### Why this check exists
People don’t forget hard security work.
They forget simple headers.

Rentgen includes this check to make clickjacking protection a default habit,
not a once-a-year audit surprise.

➡️ **Full story:** https://rentgen.io/api-stories/clickjacking-protection.html

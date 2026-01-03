## API Story: MIME Sniffing Protection
_When the browser decides what your API really is_

MIME sniffing is one of those issues that stays invisible until it suddenly isn’t.
Your API may return valid JSON, but if the browser is allowed to guess the content type,
it can reinterpret the response as HTML or JavaScript.

Nothing crashes.
Nothing looks broken.
And that’s exactly why this survives.

### What was tested
Rentgen checks whether API responses disable MIME sniffing by sending:

`X-Content-Type-Options: nosniff`

This header forces browsers to respect the declared `Content-Type`
instead of trying to “figure it out” themselves.

### What Rentgen found
- Missing `X-Content-Type-Options: nosniff`
- Result: the browser may sniff the response body and reinterpret it
- Severity: 🔴 **Fail**

### Why this is a fail (not a warning)
Without `nosniff`, you’re letting the client reinterpret your data.
That opens the door to content-type confusion and browser-exploitable attack paths,
especially when responses include user-controlled values or error messages.

“This is just an API” is how this slips through.
Modern APIs are often called directly from browsers,
share domains with frontend assets,
and return data that ends up rendered in a user context.

There is no real upside to leaving this header out.
The fix is a one-line configuration change.

### Why this check exists
People don’t forget hard security work.
They forget simple headers.

`X-Content-Type-Options: nosniff` prevents a whole class of
“the browser got creative” problems.
Rentgen fails this check so it becomes a default habit,
not a future incident footnote.

➡️ **Full story:** https://rentgen.io/api-stories/mime-sniffing-protection.html

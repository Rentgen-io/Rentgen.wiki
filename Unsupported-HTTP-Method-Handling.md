**Why it matters**  
HTTP methods are part of the API contract.  
If an endpoint responds with `200 OK` to an unsupported method, the API is lying to the client — and debugging becomes guesswork.

**What was tested**  
- **TEST:** Unsupported HTTP Method Handling  
- **Scenario:** Requests sent with methods the endpoint should not support (e.g. `PUT`, `DELETE`, `PATCH`)  
- **Expected:**  
  - `405 Method Not Allowed` — endpoint exists but method is not supported  
  - or `501 Not Implemented` — method not implemented at all  
- **Observed:** `200 OK`  
- **Result:** 🔴 Fail

**Why this is a fail**  
Returning success for an unsupported method breaks a fundamental assumption: that HTTP status codes reflect reality.  
Once that trust is gone, client-side errors become harder and slower to diagnose.

**Real impact**  
This issue rarely causes incidents — but it constantly wastes engineering time:
- developers debug payloads instead of methods
- errors look like validation or data problems
- simple mistakes turn into long investigations

**Industry expectation**  
Correct method handling is standard behavior.  
Most frameworks and gateways already support it out of the box. When it’s missing, it’s usually a configuration issue — not a design decision.

**How to fix it**  
- Explicitly reject unsupported methods  
- Return `405 Method Not Allowed` with a correct `Allow` header when applicable  
- Do not reuse generic `400` or `200` responses  

**Why this check exists in Rentgen**  
Because this is an obvious issue that almost nobody tests — until it costs real time.  
It’s easy to detect, easy to fix, and expensive to ignore.

Read the full story on rentgen.io → https://rentgen.io/api-stories/unsupported-http-method-handling.html

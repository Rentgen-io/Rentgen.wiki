**Why it matters**  
OPTIONS is a standard HTTP method used to discover server capabilities.  
If a valid OPTIONS request returns `400 Bad Request`, the API is not speaking HTTP correctly — and that breaks real-world integrations.

**What was tested**  
- **TEST:** OPTIONS Method Handling  
- **Request:** `OPTIONS` (no payload)  
- **Expected:**  
  - `200 OK` or `204 No Content`  
  - `Allow` header listing supported methods (e.g. `GET, POST`)  
- **Observed:** `400 Bad Request`  
- **Result:** 🔴 Fail

**Why this is a fail (not a warning)**  
OPTIONS is part of baseline HTTP semantics for REST-style APIs.  
Returning `400` for a syntactically valid request is a protocol smell that causes:
- failing CORS preflight requests
- confused SDKs, gateways, and proxies
- inconsistent method and authorization handling

**Real impact**  
- Browsers abort requests due to failed preflights  
- Clients guess supported methods incorrectly  
- Debugging shifts between frontend, backend, and infrastructure teams  

The system becomes unreliable for other systems.

**Who should care**  
Any API consumed by:
- browsers or mobile WebViews  
- front-end applications  
- third-party clients  
- API gateways, reverse proxies, or WAFs  

The more infrastructure layers involved, the harder this issue is to debug.

**When it can be ignored**  
Only if the service is not HTTP-facing and does not rely on HTTP semantics.  
If an API uses HTTP and calls itself REST-ish, OPTIONS handling is not optional.

**Common causes**  
- routing rules that only allow GET/POST/PUT/DELETE  
- middleware rejecting unknown methods too early  
- security filters returning `400` instead of proper method semantics  

**Pragmatic fix**  
- Route and handle OPTIONS requests  
- Return `204 No Content` (or `200 OK`)  
- Include an accurate `Allow` header  
- If related to CORS, include the appropriate `Access-Control-Allow-*` headers  

No business logic is required — only correct capability responses.

**Why this check exists in Rentgen**  
Because broken method handling creates long, pointless debugging cycles.  
Rentgen treats OPTIONS as a baseline protocol requirement, not a nice-to-have.

Read the full story on rentgen.io → https://rentgen.io/api-stories/options-method-handling.html

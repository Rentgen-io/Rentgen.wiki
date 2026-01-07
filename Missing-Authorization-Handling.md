**Why it matters**  
When authentication is missing, the API must respond with a clear `401 Unauthorized`.  
Anything else creates confusion and turns simple client mistakes into long debugging sessions.

**What was tested**  
- **TEST:** Missing Authorization Cookie / Token  
- **Scenario:** Authentication (cookie or bearer token) is removed from an otherwise valid request  
- **Expected:** `401 Unauthorized`  
- **Observed:** `401 Unauthorized`  
- **Result:** 🟢 Pass

**Why this check exists**  
Missing authentication is one of the most common real-world failure modes:
- cookies are dropped
- authorization headers are stripped
- gateways or proxies modify requests
- mobile WebViews behave differently

In these cases, the HTTP status code becomes a navigation signal for developers.  
A wrong signal wastes time.

**401 vs 403 — practical difference**  
- `401 Unauthorized` means authentication is missing or invalid  
- `403 Forbidden` means authentication is present, but permissions are insufficient  

Returning `403` when no authentication is provided tells a false story.  
Clients start debugging roles, scopes, and permissions while the real issue is simply a missing token.

**Why 400 and 500 are also wrong**  
- `400 Bad Request` shifts attention to payload validation instead of authentication  
- `500 Internal Server Error` indicates broken auth flow or unsafe assumptions  

Authentication must be evaluated before business logic or payload validation.

**Common failure pattern**  
Many APIs default to `403` due to framework or gateway behavior.  
The endpoint “works” for happy paths, so the issue goes unnoticed until debugging becomes painful.

**How to fix it**  
- If authentication is missing → return `401`  
- If authentication exists but permissions are insufficient → return `403`  
- Do not validate business payloads before authentication  
- Verify that gateways and proxies do not strip or rename auth headers  

Do not blindly trust framework defaults.

**Why this check exists in Rentgen**  
Incorrect authorization handling doesn’t just affect security — it destroys trust in API signals.  
This check is deterministic, fast, and exposes misleading behavior immediately.

Read the full story on rentgen.io → https://rentgen.io/api-stories/missing-authorization-handling.html

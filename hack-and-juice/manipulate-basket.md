# Manipulate Basket

**Category:** Broken Access Control | **Difficulty:** 3/6 | **Target:** OWASP Juice Shop

## Methodology
### Technique used:
- **Enumeration**.
- **Parameter Tampering**.
- **JSON Parameter Overloading**.
1. Logged in with a regular user account.
2. Added a product to the basket and observed the HTTP request using the **Firefox DevTools Network tab** (Right-click → Inspect → Network).
3. Located the POST request to the basket endpoint, copied it as cURL, then imported it into **Postman**.
4. Inspected the POST body:
   - Noted the following JSON structure:
```json
{"ProductId": 6, "BasketId": "6", "quantity": 1}
```
5. Identified that `BasketId` is supplied by the client and corresponds to the authenticated user's basket.
6. Attempted to directly change `BasketId` to another user's value (e.g., `"BasketId": "5"`) — the server rejected the request (invalid basket error).
7. Bypassed the validation using JSON parameter overloading by duplicating the key at the end of the body:
```json
{"ProductId": 6, "BasketId": "6", "quantity": 1, "BasketId": "5"}
```
8. Sent the modified request via Postman.
9. Verified that the item was successfully added to the target user's basket without their consent.

---
## Vulnerabilities
- **Vulnerability name**:
  Broken Access Control — JSON Parameter Overloading.
- **Affected component**:
- The **Basket API** (e.g., `/api/BasketItems` POST endpoint).
- The **basket assignment logic**, which relies on the `BasketId` value sent from the client instead of deriving it from the authenticated session.
- **Severity level**:
- **High**, because it allows an attacker to **silently modify another user's shopping cart** without any authentication or interaction from the victim.

---
## Risks
- **Shopping cart manipulation**:
- An attacker can **add arbitrary products to another user's basket** without their knowledge, potentially leading to forced or fraudulent purchases.
- **Privacy violation**:
- Interacting with another user's basket can reveal information about their shopping behaviour and preferences.
- **Denial of Service (cart flooding)**:
- An attacker could **flood a victim's basket** with a large number of items, making it unusable and degrading the user experience.
- **Broken accountability**:
- Basket operations are attributed to the wrong user, making **audit logs unreliable** and complicating fraud investigations.
- **Trust erosion**:
- Users who discover unauthorized items in their cart lose confidence in the platform's security, with potential reputational and legal consequences for the business.

---
## Actions
### Mitigation strategies
- **Enforce server-side basket ownership**:
- On the backend, **never trust the `BasketId` supplied by the client**. Derive the basket ID exclusively from the authenticated session.
- Reject any request where the provided `BasketId` does not match the session-authenticated user's basket.
- **Reject duplicate JSON keys**:
- Enforce strict JSON parsing that raises a `400 Bad Request` when a body contains duplicate keys, rather than silently taking the last value.
- Use a JSON schema validator that explicitly forbids duplicate property names.
- **Input validation**:
- Validate and whitelist all fields in incoming JSON bodies; reject unexpected or duplicate parameters before any processing.
### Remediation fixes
- Bind basket assignment to the authenticated user's session: use `session.basketId` server-side and **never accept a client-supplied `BasketId`**.
- Add middleware to detect and reject malformed JSON bodies containing duplicate keys.
### Best security practices to recommend
- Never trust **client-controlled parameters** for ownership or identity; always derive them from the authenticated session.
- Apply the **principle of least privilege**: a user should only ever be able to modify resources they own.
- Use robust JSON parsers configured to **reject ambiguous or duplicate-key payloads**.
- Log and monitor anomalous basket modifications (e.g., `BasketId` in request body differing from session `BasketId`).

# Admin Registration

**Category:** Improper Input Validation | **Difficulty:** 3/6 | **Target:** OWASP Juice Shop

## Methodology
### Technique used:
- **Parameter tampering and enumeration**.
1. Navigated to: `Account` → `Register` (registration page).
2. Filled in a normal registration form with email and password.
3. Intercepted the HTTP request using **Burp Suite Proxy**.
4. Noted that the request was a `POST` to `/api/Users` with a JSON body:
   ```json
   {
     "email": "admin@mail.com",
     "password": "admin"
   }
   ```
   - Modified the JSON body to include the `role` field set to `admin`:
   ```json
   {
     "email": "admin@mail.com",
     "password": "admin",
     "role": "admin"
   }
   ```
5. Forwarded the modified request.
6. The application accepted the request and created the new user with the **admin role**.
   - After logging in with the new account, the **Administration panel** became visible and the flag **“Register as a user with administrator privileges”** was unlocked.

---

## Vulnerabilities

- **Vulnerability name**:
  Improper Input Validation.

- **Affected component**:
  - The **user registration API** (`POST /api/Users`) and the logic that assigns user roles.

- **Severity level**:
  - **High**, because this allows anyone to become an **administrator** simply by crafting a malicious registration request.

---

## Risks

- **Full privilege escalation**:
  - An attacker can create an account with **administrator privileges**, gaining access to:
    - Admin panel.
    - User management.
    - Product management.
    - Potentially sensitive data and configuration.
- **Reputation and integrity damage**:
  - An attacker can modify products, prices, reviews, and other critical data.
- **Data breach**:
  - Admin access may lead to **data exfiltration** (user emails, passwords, orders).
- **Business impact**:
  - Loss of control over the e‑commerce platform, potential fraud, and severe reputational damage.

---

## Actions


### Mitigation strategies
- **Never trust client‑supplied role or privilege fields**:
  - The `role` field must be **assigned only server‑side**, based on explicit logic (e.g., only first user = admin, or via an admin‑only provisioning flow).
- **Implement strong input validation**:
  - Reject any registration request containing a `role` field unless it comes from a strictly controlled internal endpoint.
### Remediation fixes
- Remove the `role` field from the public registration payload.
- If the `role` parameter is present in the request, **ignore it** or **reject the request** with an error if it’s not part of an internal, authenticated admin flow.
- **role assignment must never be client‑controlled**.
### Best security practices to recommend
- **Enforce authorization on the server** for all sensitive fields (role, permissions, privileges).
- Apply the **principle of least privilege**: public registration must never grant admin rights.
- Use **separate endpoints and deployment units** for admin functionality.
- Regularly audit and test user creation and privilege‑escalation paths using tools like **Burp Suite**.

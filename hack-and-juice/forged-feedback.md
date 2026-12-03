# Forged Feedback

**Category:** Broken Access Control | **Difficulty:** 3/6 | **Target:** OWASP Juice Shop

## Methodology
### Technique used:
- **Enumeration**.
- **Parameter tampering**.
1. Logged in with a regular user account
2. Navigated to: `Customer Feedback` (or `Feedback` menu).
3. Filled in the form normally and submit it.
4. Intercepted the HTTP request using Burp Suite.
5. Inspected the POST body:
   - Noted a parameter similar to `"UserId":1,`, corresponding to the displayed author name.
6. Modified the number by changing the `UserId` value to that of another user (e.g., `UserId=2`).
7. Click on forward.
8. Return on the site and it's done.

---

## Vulnerabilities

- **Vulnerability name**:
  Broken Access Control.

- **Affected component**:
  - The **Customer Feedback API** (e.g., `/api/Feedbacks` or similar endpoint).
  - The **logic that attributes feedback to a user**, which relies on the `name`/`author` parameter sent from the client instead of the authenticated user ID.

- **Severity level**:
  - **High**, because it allows **impersonation** and **reputation abuse** (posting fake feedback in someone else’s name).

---

## Risks

- **Reputation damage**:
  - An attacker can post **negative or misleading feedback** in the name of another user (including admins or colleagues).
- **User‑trust erosion**:
  - Users may lose trust if they realize that the shown name can be forged and the platform doesn’t reliably link feedback to real accounts.
- **Broken accountability**:
  - Audit logs based on `name` instead of authenticated user ID become meaningless or misleading.
- **Social‑engineering leverage**:
  - Fake feedback posted as “Björn Kimminich” or “admin” can be used to manipulate support staff or other users.

---

## Actions

### Mitigation strategies
- **Bind feedback to authenticated user ID**:
  - On the backend, ignore the `name`/`author` field from the request and set the feedback author **from the authenticated session**.
- **Do not trust client‑side names**:
  - Remove the `name` parameter from the POST for logged‑in users, or log it only as an optional display field, not as the source of truth.
- **Use strong access‑control checks**:
  - Ensure that every user‑generated content endpoint verifies the requester’s identity server‑side.

### Remediation fixes
- Make the author field **read‑only** and display the real user name, without sending it as a modifiable parameter.

### Best security practices to recommend
- Never trust **client‑controlled parameters** for identity or ownership; always derive them from the authenticated session.
- Use **server‑side validation and binding** of user‑generated content (feedback, reviews, comments) to authenticated users.
- Log and audit user actions using **user ID and timestamp**, not just the displayed name.

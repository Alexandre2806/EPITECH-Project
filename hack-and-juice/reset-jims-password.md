# Reset Jim's Password

**Category:** Broken Authentication | **Difficulty:** 3/6 | **Target:** OWASP Juice Shop

## Methodology
### Technique used:
- **Brute-force with Burp Suite Intruder using a list of 100 most common names**.
1. Find Jim's email address in the review under the green smoothie.
2. Go to the login section and go to the password reset section.
3. Fill all the fields and intercept the request using **Burp Suite Proxy**.
4. Sent the request to **Intruder**.
5. Set the `answer` parameter as the payload position.
   - Loaded a list of the **100 most common names** as the payload set.
   - Configured the Payload type to `Simple list`.
6. Sent the Intruder attack and monitored the responses.
7. Identified the successful response (different status code) when the correct name was used.
   - Used the correct name to reset Jim’s password or log in as Jim.

---

## Vulnerabilities

- **Vulnerability name**:
  Broken Authentication.

- **Affected component**:
  - The **password-reset** for Jim’s account and the logic that verifies the user’s identity based on a name or email.

- **Severity level**:
  - **High**, because it allows an attacker to **guess or brute-force** a user’s identity and reset their password, leading to **account takeover**.

---

## Risks

- **Account takeover**:
  - An attacker can gain full access to an account, including personal data, orders, and potentially admin privileges if the account belongs to an admin.
- **Data breach**:
  - Sensitive information (email, address, order history, payment data) can be exfiltrated.
- **Reputational damage**:
  - Users lose trust if they realize their accounts can be compromised via simple brute-force or enumeration.
- **Business impact**:
  - Fraudulent orders, data manipulation, or further lateral movement within the system.

---

## Actions

### Mitigation strategies
- **Implement strong rate-limiting and account lockout**:
  - Limit the number of password-reset or login attempts per IP, per user, and per session.
- **Use multi-factor authentication (MFA)**:
  - Require an additional factor for password reset or login.
- **Avoid predictable user identifiers**:
  - Do not rely on simple names or common emails as the sole identifier for password reset.
### Remediation fixes
- Add strict rate-limiting on password-reset and login endpoints:
- Require a **time-limited, single-use token** sent by email before allowing password reset.
- Do not expose user existence or valid names via response differences (use constant-time responses).
- **password reset must require a verified, time-limited token** and strong rate-limiting.

### Best security practices to recommend
- **Never rely solely on name or email** for identity verification in password-reset flows.
- Implement **MFA** for all sensitive operations (password reset, login from new devices).
- Use **constant-time responses** to avoid leaking whether a user exists or not.
- Regularly audit authentication and password-reset endpoints with tools like **Burp Suite Intruder** to detect weak mechanisms.

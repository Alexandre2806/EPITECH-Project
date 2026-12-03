# CAPTCHA Bypass

**Category:** Broken Anti Automation | **Difficulty:** 3/6 | **Target:** OWASP Juice Shop

## Methodology
### Technique used:
- **Brute-force** attack using Burp Suite.
- **Enumeration**.
1. Go to the Customer feedback menu.
2. Open Burp Suite and connect with Foxy Proxy extension.
3. Go to "target" menu and search for /api/Feedbacks/
4. Send the request to "intruder" menu.
5. Put the payloads type to : "Null payloads" and put generate on 10.
6. Start the Brute-Force attack.

---

## Vulnerabilities
- **Vulnerability name**
    Broken Anti Automation.
- **Affected components**
    The **CAPTCHA** in the menu "Customer Feedback".
- **Severity**
    **High** -> allows brute-force attacks and bot automation.

---

## Risks
- **Automated abuse**:
  - Attackers can bypass CAPTCHA to:
    - Spam contact / feedback forms.
    - Register large numbers of fake accounts.
    - Abuse rate‑limited APIs.
- **Service degradation**:
  - High‑volume automated submissions can overload the database
- **Reputational damage**:
  - Users may see a home page full of spam comments or fake accounts.

---

## Actions
### Mitigation strategies:
- **Strengthen CAPTCHA logic**:
  - Use a **cryptographically strong, random token** per request.
  - Bind the CAPTCHA answer to the **user session** or a **single‑use token ID**.
- **Enforce server‑side validation**:
  - The backend must:
    - Verify that the provided CAPTCHA matches the **exact token** stored server‑side.
    - Mark the CAPTCHA as **used** and reject replay attempts.
- **Add rate‑limiting**:
  - Limit the number of CAPTCHA attempts or form submissions per IP/session.
- **Use modern CAPTCHA services**:
  - Consider using **reCAPTCHA v3**, **hCaptcha**, or similar that rely on behavioral analysis instead of simple puzzles.
### Remediation fixes:
- Store CAPTCHA tokens in a **server‑side session** or in a **database** with a short TTL.
- Validate submitted CAPTCHA against the **stored token** on the server, not on the client.
- If the CAPTCHA is guessed incorrectly, **expire it** and force regeneration.
### Best security practices:
- Always perform CAPTCHA validation server‑side, never client‑only.
- Use **unpredictable tokens** and avoid simple patterns.
- Combine CAPTCHA with **rate‑limiting**, **IP reputation**, and **behavioral analysis** for better bot mitigation.
- Regularly audit and test CAPTCHA mechanisms using tools like **Burp Suite** or custom scripts to ensure they cannot be trivially brute‑forced.

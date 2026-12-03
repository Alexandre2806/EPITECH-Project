# Bjoern's Favorite Pet

**Category:** Broken Authentication | **Difficulty:** 3/6 | **Target:** OWASP Juice Shop

## Methodology
### OSINT
1. Search on google : Bjoern Kimminich cat name / Bjoern Kimminich favorite pet on google.
2. Browsed the first few links like blog, youtube videos, social media.
3. identified that one of his cat is named Zaya, explicitly mentioned in youtube video : https://youtu.be/Lu0-kDdtVf4?si=7Nw1AoCCbchUtI4y at 4:20.

---

## Vulnerabilities
   - Vulnerability name : Broken Authentication / Weak Security Questions.
   - Affected components : the "Forgot Password" with the security question.
   - Severity : High -> full account access with no technical skills and less effort.

---

## Risks
### Account takeover risk:
- An attacker can reset the password of a privileged user like an admin or a dev just by googling public info.
### Data-leak potential:
- If the account have high privilege, the attacker can have access at a lot of data and privilege.
### Reputational damage:
- This can lead to an undermine trust in the platform and its security practices.

---

## Actions
### Mitigation strategies:
- Replace security question with email/sms verification and implement 2FA.
- Educate users not to use public info like ; pet name, school name; parents name...
### Remediation fixes:
- Remove the security question by email verification or not put public or personal info for the answer.
### Best security practices:
- Avoid security questions based on personal life.
- Encrypt password-reset and make them temporal.
- Train the user that using OSINT and weak question make the account takeover easy.

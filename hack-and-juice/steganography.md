# Steganography

**Category:** Security through Obscurity | **Difficulty:** 4/6 | **Target:** OWASP Juice Shop

## Methodology
### Technique used:
- **Steganography**.
- **Image Analysis**.
1. Installed **OpenStego**, a steganography tool that supports `.bmp` and `.png` image formats.
2. Browsed the different pages of the Juice Shop application looking for `.png` or `.bmp` images.
3. Located a relevant image (`5.png`) on the **About Us** page.
4. Loaded `5.png` into OpenStego and extracted the hidden data.
   - The extracted content revealed an image of **Pickle Rick**.
5. Navigated to the **Customer Feedback** page.
6. Filled in the feedback form:
   - Set the **rating** and solved the **captcha**.
   - Entered `Pickle Rick` in the **comment** field.
7. Submitted the form — the challenge was validated.

---
## Vulnerabilities
- **Vulnerability name**:
  Information Disclosure — Hidden Data via Steganography.
- **Affected component**:
- The **static image assets** served by the application (e.g., images on the About Us page).
- The **Customer Feedback endpoint**, which accepts and validates free-text comments without restriction.
- **Severity level**:
- **Low**, because exploitation requires manual discovery and a dedicated tool, and the immediate impact is limited to challenge completion. However, it demonstrates that **sensitive information can be hidden in plain sight** within publicly served assets.

---
## Risks
- **Covert data exfiltration channel**:
- Steganography can be used by insiders or attackers to embed and exfiltrate sensitive data within image files served by the application, bypassing standard DLP controls.
- **Undetected malicious payloads**:
- Hidden data in images could carry malicious instructions, secondary payloads, or command-and-control information that goes unnoticed by firewalls and antivirus tools.
- **Intellectual property leakage**:
- Confidential documents or keys could be concealed within publicly accessible images without raising alerts.

---
## Actions
### Mitigation strategies
- **Sanitize and re-encode uploaded or served images**:
- Strip all metadata and non-visual data from images before serving them (e.g., using ImageMagick's `convert` with `-strip`), which destroys embedded steganographic content.
- **Content Security Policy for static assets**:
- Restrict which image files are served and from where, reducing the attack surface for covert channels.
- **Monitor static asset changes**:
- Implement integrity checks (e.g., file hashes) on static assets to detect unauthorized modifications.
### Remediation fixes
- Run all served images through a **lossless re-encoding pipeline** on upload or deployment to eliminate hidden data.
- Implement **automated steganography detection tools** in the asset processing pipeline.
### Best security practices to recommend
- Treat all externally supplied or publicly served images as **untrusted**; process and sanitize them before use.
- Incorporate **steganography detection** into security audits and penetration testing scopes.
- Log and alert on **unexpected changes to static assets**.

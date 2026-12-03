# Upload Type

**Category:** Improper Input Validation | **Difficulty:** 3/6 | **Target:** OWASP Juice Shop

## Methodology
### Technique used:
- **Parameter tampering and enumeration using Burp Suite**.
1. Navigated to the `Complaint` page.
2. Selected a pdf file with a size under 100 KB.
3. Intercepted the HTTP request using **Burp Suite Proxy**.
4. Noted that the request was a `POST` with URL `/file-upload`.
   - Send the request to the Repeater.
5. Replace the content of the pdf by the content of txt file.
   - Find the `filename` header and change it to `yourfile.txt`.
   - Find the `Content-Type` header and change it to `application/txt`.
6. Forwarded the modified request.
7. The application accepted the upload even though its type was not allowed.

---

## Vulnerabilities

- **Vulnerability name**:
  Improper Input Validation.

- **Affected component**:
  - The **file upload endpoint** and the logic that enforces the type of uploaded files.

- **Severity level**:
  - **High**, because it allows attackers to upload **malicious files** that can lead to **remote code execution**, **data theft**, or **full system compromise**.

---

## Risks

- **Remote code execution (RCE)**:
  - Attackers can upload **web shells** and execute arbitrary code on the server, potentially taking full control.
- **Malware distribution**:
  - Forbidden file types like `.exe`, `.dll`, or `.sh` can be uploaded and used to spread malware to users or internal systems.
- **Security bypass**:
  - File type restrictions are a critical security control; bypassing them defeats the purpose of whitelisting safe file types.
- **Reputational and business impact**:
  - A compromised server can lead to data breaches, service outages, legal liability, and severe reputational damage.

---

## Actions

### Mitigation strategies
- **Enforce file type restrictions server-side only**:
  - Never rely on client-side checks, `Content-Type` headers, or filename extensions alone; always validate the **actual file content** on the server.
- **Whitelist allowed file types by content**:
  - Use server-side library functions to detect the real file type instead of trusting headers or extensions.
### Remediation fixes
- Validate the file’s actual content using a file-type detection library:
- Do not trust the `Content-Type` header or filename extension as the sole source of truth.
- Rename uploaded files to a safe, random name with a fixed, allowed extension.
- **File type validation must be performed server-side on the actual content**, not on client-supplied headers or extensions.

### Best security practices to recommend
- **Always validate file type server-side** using file signatures, not just `Content-Type` or extensions.
- Use a **strict whitelist** of allowed file types based on content, not on client-provided values.
- Combine file type validation with:
  - **File size limits**.
  - **Antivirus/malware scanning**.
  - **Storing uploaded files outside the web root** or in a sandboxed directory.
  - **Serving uploaded files via a separate domain** with appropriate headers.
- Regularly audit file upload functionality with tools like **Burp Suite** to ensure type and size restrictions cannot be bypassed.

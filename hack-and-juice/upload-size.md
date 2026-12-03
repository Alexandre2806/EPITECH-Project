# Upload Size

**Category:** Improper Input Validation | **Difficulty:** 3/6 | **Target:** OWASP Juice Shop

## Methodology
### Technique used:
- **Parameter tampering and enumeration using Burp Suite**.
1. Navigated to the `Complaint` page.
2. Selected a pdf file with a size under 100 KB.
3. Intercepted the HTTP request using **Burp Suite Proxy**.
4. Noted that the request was a `POST` with URL `/file-upload`.
   - Send the request to the Repeater.
5. Replace the content of the pdf by the content of a larger one.
6. Forwarded the modified request.
7. The application accepted the upload despite the file being larger than the official limit.

---

## Vulnerabilities

- **Vulnerability name**:
  Improper Input Validation.

- **Affected component**:
  - The **file upload endpoint** and the logic that enforces the maximum file size.

- **Severity level**:
  - **Medium**, because it allows attackers to upload larger files than intended, potentially leading to resource exhaustion, denial of service, or enabling other attacks.

---

## Risks

- **Resource exhaustion**:
  - Attackers can upload very large files, consuming disk space, memory, or bandwidth, potentially causing **service degradation** or **denial of service**.
- **Security bypass**:
  - Size limits are often used to block malicious payloads; bypassing them may allow uploading **larger malware**, **web shells**, or other harmful content.
- **Operational impact**:
  - Unexpected large files can overflow quotas, break backups, or interfere with storage and processing pipelines.
- **Reputational damage**:
  - If large, harmful files are uploaded and cause outages or leaks, trust in the platform can be severely damaged.

---

## Actions

### Mitigation strategies
- **Enforce file size limits server-side only**:
  - Never rely on client-side checks or headers alone; always validate the **actual file size** on the server after receiving the full upload.
- **Validate Content-Length and file metadata independently**:
  - Compare the `Content-Length` header with the actual received bytes and reject mismatches.
### Remediation fixes
- Read the full uploaded file and check its size **after** receiving it:
- Do not trust any client-provided size parameter; always derive the size from the actual data.
- Set strict limits in the upload middleware configuration (e.g., `limits: { fileSize: MAX_ALLOWED_SIZE }`).
- **file size validation must be performed server-side on the actual content**, not on client-supplied values.

### Best security practices to recommend
- **Always validate file size server-side** on the actual uploaded data.
- Do not trust headers like `Content-Length` or client-provided size fields as the sole source of truth.
- Combine size limits with:
  - **File type validation** (content-type, magic numbers).
  - **Scan for malware** (antivirus, static analysis).
  - **Storage quotas** and monitoring for abnormal uploads.
- Regularly audit file upload functionality with tools like **Burp Suite** to ensure size and type restrictions cannot be bypassed.

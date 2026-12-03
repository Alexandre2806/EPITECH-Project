# Login Jim

**Category:** Injection | **Difficulty:** 3/6 | **Target:** OWASP Juice Shop

## Methodology
### Technique used:
- **Hash Analysis**.
- **Hash Cracking**.
1. From the previously extracted credentials (see User Credentials report), retrieved Jim's password hash from the **Users** table.
2. Used an online **hash analyzer** tool to identify the hash format.
   - The hash was identified as **MD5**.
3. Used an online **MD5 decryption / lookup tool** to crack Jim's password hash.
   - The plaintext password was recovered: `ncc-1701`.
4. Logged in to the application using Jim's credentials — the **Login Jim** challenge was completed.

---
## Vulnerabilities
- **Vulnerability name**:
  Weak Password Hashing — MD5 Without Salt.
- **Affected component**:
- The **password storage mechanism**, which uses **MD5** — a cryptographically broken, fast, and unsalted hashing algorithm.
- **Severity level**:
- **Critical**, because MD5 hashes can be cracked near-instantly using online lookup tables or rainbow tables, allowing immediate account takeover once hashes are obtained.

---
## Risks
- **Immediate account takeover**:
- Any MD5 hash obtained through a data breach can be cracked in seconds using freely available online tools, granting full access to the account.
- **Privilege escalation**:
- If an admin or high-privilege account uses a weak or common password, cracking their hash enables complete control over the application.
- **Credential reuse attacks**:
- Recovered plaintext passwords can be tested against other services (email, banking, etc.) where the user may have reused the same password.
- **Regulatory non-compliance**:
- Storing passwords with MD5 violates OWASP, NIST SP 800-63b, and GDPR data protection requirements.

---
## Actions
### Mitigation strategies
- **Replace MD5 with a strong password hashing algorithm**:
- Migrate all stored passwords to a modern, slow hashing algorithm such as **bcrypt**, **Argon2id**, or **scrypt**, with an appropriate work factor.
- **Salt all password hashes**:
- Each password hash must use a unique, randomly generated salt to prevent rainbow table and lookup attacks.
- **Enforce a strong password policy**:
- Require a minimum length and complexity to reduce the effectiveness of dictionary attacks even if hashes are leaked.
### Remediation fixes
- Run a one-time migration to re-hash all existing MD5 passwords to **bcrypt** or **Argon2id** upon next user login (rehash on authentication).
- Enforce a **minimum password complexity policy** to reduce the effectiveness of dictionary attacks.
### Best security practices to recommend
- **Never use MD5, SHA-1, or SHA-256 for password storage** — these are general-purpose hashes, not password hashes.
- Always use **bcrypt, Argon2id, or scrypt** with a suitable cost factor (e.g., bcrypt work factor ≥ 12).
- Store only **salted, hashed passwords** — never plaintext or reversible encrypted values.
- Combine SQL injection prevention with strong credential storage: **both layers must be secure independently**.

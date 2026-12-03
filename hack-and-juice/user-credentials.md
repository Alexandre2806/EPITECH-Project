# User Credentials

**Category:** Injection | **Difficulty:** 4/6 | **Target:** OWASP Juice Shop

## Methodology
### Technique used:
- **SQL Injection** (schema extraction — see Database Schema report).
- **Credential Extraction**.
1. Used the previously extracted database schema (via `UNION SELECT` injection) to identify the **Users** table and its columns (e.g., `email`, `password`).
2. Crafted a `UNION SELECT` injection payload to dump all usernames and password hashes from the **Users** table:
```sql
UNION SELECT email, password FROM Users -- -
```
3. Retrieved the full list of credentials for all registered users — this completed the **User Credentials** challenge.

---
## Vulnerabilities
- **Vulnerability name**:
  SQL Injection — Mass Credential Extraction.
- **Affected component**:
- The **Users table** in the database, accessible via the previously identified SQL injection point.
- The **password storage mechanism**, which uses **MD5** — a cryptographically broken and unsalted hashing algorithm.
- **Severity level**:
- **Critical**, because it allows full extraction of all user credentials in a single query.

---
## Risks
- **Mass user data breach**:
- Dumping the entire Users table exposes all registered users' emails and password hashes at once.
- **Credential stuffing**:
- Recovered credentials can be used in attacks against other services where users reuse passwords.
- **Regulatory non-compliance**:
- Exposing user data through SQL injection may constitute a breach under GDPR or similar data protection regulations.

---
## Actions
### Mitigation strategies
- **Fix the SQL injection vulnerability** (see Database Schema report — all mitigations apply here):
- Use parameterized queries to prevent any data extraction via injection.
- **Replace MD5 with a strong password hashing algorithm**:
- Migrate all stored passwords to a modern, slow hashing algorithm such as **bcrypt**, **Argon2id**, or **scrypt**, with an appropriate work factor.
- **Salt all password hashes**:
- Each password hash must use a unique, randomly generated salt to prevent rainbow table and lookup attacks.
### Remediation fixes
- Run a one-time migration to re-hash all existing MD5 passwords to **bcrypt** or **Argon2id** upon next user login (rehash on authentication).
- Apply **least privilege** on the database account used by the application — it should not have read access to the Users table from a public-facing query context.
### Best security practices to recommend
- **Never use MD5, SHA-1, or SHA-256 for password storage** — these are general-purpose hashes, not password hashes.
- Always use **bcrypt, Argon2id, or scrypt** with a suitable cost factor (e.g., bcrypt work factor ≥ 12).
- Store only **salted, hashed passwords** — never plaintext or reversible encrypted values.
- Implement **breach detection and notification** processes to respond quickly in the event of a data leak.

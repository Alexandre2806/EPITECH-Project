# Database Schema

**Category:** Injection | **Difficulty:** 3/6 | **Target:** OWASP Juice Shop

## Methodology
### Technique used:
- **SQL Injection**.
- **Error-based Enumeration**.
- **UNION-based Extraction**.
1. Logged in with a regular user account.
2. Identified an input field vulnerable to SQL injection by injecting a single quote `'` and observing a server error.
3. Used `ORDER BY` clauses to determine the number of columns in the original query:
```sql
ORDER BY 1 -- -
ORDER BY 2 -- -
ORDER BY 3 -- -
-- repeated until an error occurred, revealing the column count
```
4. Crafted a `UNION SELECT` statement to dump the database schema:
```sql
UNION SELECT sql FROM sqlite_master -- -
```
5. Retrieved the full table definitions and column names from the schema.
6. Identified the relevant tables and their structure for further exploitation.

---
## Vulnerabilities
- **Vulnerability name**:
  SQL Injection — UNION-based Database Schema Extraction.
- **Affected component**:
- The **search or filtering endpoint** where user input is directly interpolated into a SQL query without sanitization.
- The **database layer**, which exposes internal schema metadata through error messages and `UNION` responses.
- **Severity level**:
- **Critical**, because it allows an attacker to **enumerate the entire database structure**, enabling further data extraction, authentication bypass, and privilege escalation.

---
## Risks
- **Full database schema disclosure**:
- An attacker can retrieve all table names, column names, and data types, providing a complete map for further attacks.
- **Sensitive data exposure**:
- Knowledge of the schema enables targeted extraction of credentials, personal data, and business-critical information.
- **Authentication bypass**:
- With schema knowledge, an attacker can craft precise injection payloads to bypass login mechanisms.
- **Privilege escalation**:
- Identifying admin or role tables allows an attacker to manipulate permissions or extract high-privilege credentials.
- **Regulatory and legal consequences**:
- Exposure of user data through SQL injection may constitute a breach under GDPR or similar data protection regulations.

---
## Actions
### Mitigation strategies
- **Use parameterized queries (prepared statements)**:
- Never interpolate user input directly into SQL queries. Use bound parameters for all user-supplied values.
- **Input validation and sanitization**:
- Reject or escape characters with special SQL meaning (e.g., `'`, `"`, `;`, `--`) at the input layer.
- **Least privilege database accounts**:
- The application database user should have no access to system tables (e.g., `sqlite_master`, `information_schema`) and only the minimum permissions required.
- **Suppress detailed error messages**:
- Do not expose raw SQL errors to the client; log them server-side only and return generic error messages.
### Remediation fixes
- Replace all raw SQL string concatenation with **ORM queries or prepared statements**.
- Implement a **Web Application Firewall (WAF)** to detect and block common SQL injection patterns.
### Best security practices to recommend
- Always use **parameterized queries or stored procedures** — never build SQL strings from user input.
- Apply **defence in depth**: input validation + prepared statements + least-privilege DB accounts + error suppression.
- Perform regular **automated SQL injection scans** (e.g., SQLMap) as part of the CI/CD pipeline.
- Log and alert on **unusual query patterns** or repeated error responses from the database layer.

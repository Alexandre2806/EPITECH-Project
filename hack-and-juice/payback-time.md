# Payback Time

**Category:** Improper Input Validation | **Difficulty:** 3/6 | **Target:** OWASP Juice Shop

## Methodology
### Technique used:
- **Parameter Tampering**.
- **Negative Value Injection**.
1. Logged in with a regular user account.
2. Added a product to the basket.
3. Observed the POST request to the basket endpoint using the **Firefox DevTools Network tab**, then copied it as cURL and imported it into **Postman**.
4. Modified the request parameters:
   - Changed the **ProductId** to a different product.
   - Set the **quantity** to a **negative value** (e.g., `-100`) to produce a negative line total.
5. Sent the modified request via Postman — the server accepted it without validation.
6. Proceeded to checkout and confirmed the payment.
   - The negative quantity resulted in a **negative total price**, effectively crediting the account.

---
## Vulnerabilities
- **Vulnerability name**:
  Improper Input Validation — Negative Quantity Accepted.
- **Affected component**:
- The **Basket / Order API** (e.g., `/api/BasketItems` POST/PUT endpoint).
- The **checkout and payment logic**, which does not validate that the total order amount is positive before processing.
- **Severity level**:
- **High**, because it allows an attacker to **manipulate pricing and obtain goods or credits at no cost**, causing direct financial loss to the business.

---
## Risks
- **Direct financial loss**:
- An attacker can submit orders with negative totals, potentially receiving account credits or forcing refunds, causing measurable monetary damage.
- **Inventory manipulation**:
- Accepting negative quantities could corrupt stock levels, leading to incorrect inventory counts.
- **Business logic abuse**:
- Any downstream system that processes order totals without re-validating them (e.g., accounting, ERP) could be affected by fraudulent negative values.
- **Reputational damage**:
- Exploitation at scale could expose significant financial losses before detection.

---
## Actions
### Mitigation strategies
- **Server-side quantity validation**:
- Reject any request where `quantity` is zero or negative. Enforce a minimum value of `1` server-side, regardless of client input.
- **Order total validation before payment**:
- Before processing any payment, verify server-side that the total order amount is strictly positive. Reject and log any order with a zero or negative total.
- **Input schema enforcement**:
- Define strict JSON schemas for all basket endpoints that enforce `quantity` as a positive integer (`minimum: 1`).
### Remediation fixes
- Add a **backend guard** on all basket item endpoints:
```
if (quantity <= 0) return 400 Bad Request
```
- Add a **pre-payment check**:
```
if (orderTotal <= 0) reject and log the transaction
```
### Best security practices to recommend
- **Never trust client-supplied numeric values** for pricing, quantities, or discounts; always re-validate server-side.
- Apply **business logic testing** as a mandatory part of security reviews, specifically targeting boundary values (zero, negative, very large numbers).
- Log and alert on **orders with unusual quantities or totals** for fraud detection.
- Implement **rate limiting** on basket modification endpoints to slow down automated abuse.

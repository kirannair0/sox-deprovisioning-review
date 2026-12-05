# SOX Deprovisioning Control Test

Testing whether a (fictional) auto-finance company removes access for
terminated employees on time — a core SOX IT general control.

## Control
Access for terminated employees is disabled in all in-scope applications
within **1 business day** of the termination date.

## Scope
- **Applications:** Loan Servicing System, Payments Platform
- **Period:** Oct 1 – Nov 30, 2026
- **Population:** all 8 terminations; 12 accounts tested
  (11 belonging to terminated employees + 1 with no HR record)

## Method
1. Reconciled the HR roster to each application's access export using **XLOOKUP** (matched on email)
2. Measured time to disable with **NETWORKDAYS** (still-active accounts measured to the 11/30 review date)
3. Checked for **logins after termination** and accounts with **no HR record**
4. Logged exceptions with severity, owner and due date; summarized with a **pivot table**

📊 **Full workbook:** [Coastline_Review_Kiran.xlsx](Coastline_Review_Kiran.xlsx)

**Business-days-late formula (NETWORKDAYS)**

![Formula](03-formula.png)

## Results
**6 of 12 accounts failed the control.** 4 of the 6 exceptions, including
both Critical findings, were in the Payments Platform — the system that can move money.

| Severity | Count | Examples |
|---|---|---|
| Critical | 2 | Former employee logged into Payments 3 business days after termination; Payments approver still active 27 business days after leaving |
| High | 3 | Loan account still active; orphaned test account with payment-approval rights; Payments access removed 8 business days late |
| Medium | 1 | Loan account removed 4 business days late |


**Summary — findings by severity and application**

<img src="04-pivot-summary.png" alt="Summary" width="550">

**Payments Platform — all tested accounts**

![Payments exceptions](02-payments-exceptions.png)

**Loan Servicing System — all tested accounts**

![Loan exceptions](01-loanapp-exceptions.png)


**Findings log — owner, due date and remediation**

![Findings log](05-findings-log.png)

## Recommendations
1. **Immediately disable** the 3 still-active terminated accounts and investigate the post-termination login
2. **Automate deprovisioning** — trigger account disablement from the HR termination event instead of manual tickets
3. **Same-day removal** for high-risk systems that can move money (Payments)
4. **Ownership for non-human accounts** — every test/service account needs an accountable owner; remove test accounts from production

## What I learned
I learned that a termination control can look fine on paper while still missing accounts because the HR process only starts when HR terminates a person. Accounts that don't belong to anyone in HR, like the orphan test account, would never be caught by the HR process. Measuring business days instead of calendar days also changed which accounts passed. This showed me how much the exact wording of a control matters. The biggest risk seen in this review was in the Payments Platform where a terminated employee, whose account should have been disabled, could still approve real payments. As a result, I would opt for automating the process between HR terminations and each application while prioritizing systems that can move money if running this review monthly.


## Tools
Excel (XLOOKUP, NETWORKDAYS, conditional formatting, pivot tables)

*All data is fictional and was created for this exercise.*

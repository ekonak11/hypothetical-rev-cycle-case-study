[README.md](https://github.com/user-attachments/files/36693610/README.md)
# hypothetical-rev-cycle-case-study
**Simulated incident built for practice. All systems, people and data are fictional. 

# Incident Case Study: Signed Encounters Never Billed

> Simulated incident built for practice. All systems, people and data are fictional.

## Summary
A new provider's signed encounters were silently left out of the claim export. No job failed and no error was raised.

**Severity:** High. Revenue is delayed and could be lost if payer filing deadlines pass.

## Symptoms
- Billing reports lower claim volume than expected.
- A patient account shows a completed visit with no claim.
- The export job reports success and the error queue is empty.

## Environment
An hourly job selects signed encounters, joins them to the provider's billing setup and sends claims to a clearinghouse.

```mermaid
flowchart LR
    A[Signed test_encounter] --> B{Billing setup<br>exists?}
    B -->|yes| C[Claim file] --> D[Clearinghouse]
    B -->|"no (before fix)"| E[Silently dropped]
    B -->|"no (after fix)"| F[Error work queue]
    F -->|add setup| A
```

Load [`sample_data.sql`](sample_data.sql) into an empty SQL Server or SQLite database to reproduce.

## Investigation

**1. Which signed encounters have no claim?**
```sql
SELECT e.test_encounter_id, e.provider_id, e.service_date, e.charge
FROM test_encounter e
LEFT JOIN claim c ON c.test_encounter_id = e.test_encounter_id
WHERE e.status = 'signed' AND c.test_encounter_id IS NULL
ORDER BY e.test_encounter_id;
```
Result: ENC003, ENC005 and ENC006.

**2. Is there a pattern?**
```sql
SELECT p.test_provider_name,
       COUNT(*) AS signed,
       COUNT(c.test_encounter_id) AS billed,
       SUM(CASE WHEN c.test_encounter_id IS NULL THEN e.charge ELSE 0 END) AS unbilled
FROM test_encounter e
JOIN provider p ON p.provider_id = e.provider_id
LEFT JOIN claim c ON c.test_encounter_id = e.test_encounter_id
WHERE e.status = 'signed'
GROUP BY p.test_provider_name
ORDER BY p.test_provider_name;
```
| test_provider_name | signed | billed | unbilled |
|---|---|---|---|
| Dr. Adams | 2 | 2 | 0 |
| Dr. Baker | 1 | 1 | 0 |
| Dr. Chen | 3 | 0 | 555 |

All missing claims belong to one provider.

**3. What is different about that provider?**
```sql
SELECT p.provider_id, p.test_provider_name
FROM provider p
LEFT JOIN billing_setup b ON b.provider_id = p.provider_id
WHERE b.provider_id IS NULL;
```
Result: P03, Dr. Chen has no billing setup record.

**4. Why was there no error?** The export query was:
```sql
SELECT e.test_encounter_id, e.charge, b.npi
FROM test_encounter e
JOIN billing_setup b ON b.provider_id = e.provider_id
WHERE e.status = 'signed';
```

## Root cause
- **Technical:** the inner `JOIN` drops encounters with no billing setup before validation can see them.
- **Process:** provider onboarding did not require billing setup before the first visit.

## Fix
1. **Contain:** confirm the provider's NPI and payer enrollment with the credentialing team.
2. **Recover:** add the setup record, send the three encounters once, then rerun query 1 and expect no rows. Check filing deadlines.
3. **Correct:** use `LEFT JOIN` and send rows with no setup to the error queue instead of the claim file.

## Prevention
- Reconcile signed encounters against claims daily, allowing for the hourly schedule.
- Add billing setup to the provider onboarding checklist.
- Test with a provider that has no setup and expect a held record.

## Lessons learned
An empty error queue does not prove that everything was processed. Count what went in and what came out.

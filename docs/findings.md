# Findings and Observations

## PortSwigger Training Labs

### Retrieving hidden data
The source PDF reports that the product `category` parameter was modified in the training lab and that hidden data was retrieved. The lab screenshot is marked solved.

### Login bypass
The source PDF reports that SQL syntax was entered in the username field and that the training lab allowed login as the administrator user. The original screenshot page containing a browser password-save overlay was not exported to avoid reproducing potentially sensitive browser content.

### UNION attack
The source PDF reports successful UNION-based testing to determine the number of columns returned by the query. A lab screenshot is marked solved.

## AI-Assisted SQLi Validation

- Query discussed: `SELECT * FROM products WHERE category = 'Gifts'`
- Test environment: authorized PortSwigger Web Security Academy lab, as described in the source
- Tool: Burp Suite Repeater
- Reported test: UNION-based request with three `NULL` values
- Reported response: HTTP/2 200 OK and an additional empty table row
- Source conclusion: the three-column UNION structure was accepted in that lab

## Live-Practice Target 1 — Kroslinks Tech / Charmcity

- Injection point: `id` GET parameter
- Source-reported SQLi type: Boolean-based Blind SQL Injection
- Source-reported DBMS: MySQL
- Source-reported database name: `kroslf43_charmcity`
- Source notes: ModSecurity (Trustwave) detected
- Data minimization: the source says no tables, records, or sensitive user information were extracted

## Live-Practice Target 2 — eSCMT / News Details

- Injection point: `id` GET parameter
- Source-reported SQLi type: Time-based Blind SQL Injection
- Source-reported DBMS: MySQL >= 5.0.12 (MariaDB fork)
- Source notes: HTTP 403 and HTTP 500 responses occurred during testing
- Data minimization: the source says no tables, records, or sensitive user information were extracted

## Important Qualification

The live-practice observations above are transcribed from the supplied assignment. This repository does not independently verify authorization, reproduce the tests, or confirm that the vulnerabilities remain present. Treat them as historical, source-reported observations only.

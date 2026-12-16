# SQL Injection & AI-Assisted Security Testing

**Author:** Sheikh Sabbir Hossain  
**Email:** sabbirhossensk10@gmail.com  
**LinkedIn:** https://www.linkedin.com/in/sheikh-sabbir-hossain-661157368/

## Overview

A practical web application security project covering SQL Injection (SQLi), Blind SQL Injection, PortSwigger Web Security Academy exercises, AI-assisted analysis, manual validation with Burp Suite, and SQLMap-based assessment notes.

The project documentation is based on the supplied 34-page assignment PDF. The original cover page and training-provider branding have been excluded. Evidence images are extracted from selected pages of that PDF.

## Project Scope

### Part 1 — SQL Injection
- SQL and database query fundamentals
- SQL Injection causes, common types, impacts, and prevention
- PortSwigger labs: retrieving hidden data, login bypass, and UNION-based SQL Injection

### Part 2 — Blind SQL Injection
- Blind SQL Injection fundamentals
- Boolean-based and time-based techniques
- Comparison of conventional and blind SQL Injection

### Part 3 — AI-Assisted SQLi
- AI-assisted explanation of a SQL query
- Identification of a possible SQL Injection issue in an authorized PortSwigger lab
- UNION-based testing hypothesis
- Manual validation using Burp Suite Repeater
- Human verification of AI-generated suggestions

### Part 4 — Authorized Live Practice (as described in the source PDF)
- Kroslinks Tech — Charmcity: `id` GET parameter; SQLMap reported Boolean-based Blind SQL Injection and MySQL; current database name was identified.
- eSCMT — News Details: `id` GET parameter; SQLMap reported Time-based Blind SQL Injection and MySQL/MariaDB.

**Authorization note:** The source assignment describes these live-practice targets as authorized. This repository preserves that description but does not independently verify permission, ownership, or current testing scope. Do not repeat testing against either live website unless you have explicit, current written authorization from the owner and the activity is within the approved scope. The repository records only the observations reported in the source PDF; it does not include database dumps or extracted user records.

## Key Observations Reported in the PDF

| Exercise | Reported observation |
|---|---|
| PortSwigger hidden-data lab | Lab marked solved; hidden data retrieved |
| PortSwigger login-bypass lab | Lab marked solved; authentication bypass demonstrated in the lab |
| PortSwigger UNION lab | Lab marked solved; UNION-based column-count testing |
| AI-assisted validation | Three-`NULL` UNION test; HTTP/2 200 response and additional empty table row reported |
| Kroslinks Tech practice | Boolean-based Blind SQLi reported on `id` GET parameter; MySQL; database name `kroslf43_charmcity` |
| eSCMT practice | Time-based Blind SQLi reported on `id` GET parameter; MySQL/MariaDB |

These are source-document observations, not independent reproductions by this repository.

## Evidence

Selected screenshots from the original assignment are stored in [`evidence/`](evidence/). See [`docs/evidence-index.md`](docs/evidence-index.md) for the page mapping and notes.

## Technical Notes

- **SQLMap:** Automated SQL Injection testing tool used in the source assignment.
- **Burp Suite Repeater:** Used to modify and manually inspect HTTP requests in the authorized PortSwigger lab.
- **PortSwigger Web Security Academy:** Deliberately vulnerable training environment used for SQLi exercises.
- **AI/LLM:** Used as an assistant for query explanation, test planning, and report organization. AI suggestions were manually checked.

## Defensive Recommendations

- Use prepared statements / parameterized queries.
- Validate input against expected formats and allow-lists where appropriate.
- Use safely implemented stored procedures.
- Apply least-privilege database permissions.
- Avoid relying on input escaping as the primary defense.
- Keep AI-generated findings provisional until manually verified.
- Do not submit credentials, personal data, or confidential customer information to AI systems unnecessarily.

## Limitations

- The repository is a documentation and evidence package derived from a supplied PDF.
- No original HTTP capture, Burp project, SQLMap output files, database dump, or raw target logs were supplied.
- The live-target authorization claims were not independently verified.
- No independent retesting was performed while preparing this repository.
- No claim is made that the listed websites remain vulnerable today.

## References

- OWASP SQL Injection Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- PortSwigger SQL Injection: https://portswigger.net/web-security/sql-injection
- PortSwigger Blind SQL Injection: https://portswigger.net/web-security/sql-injection/blind
- PortSwigger SQL Injection Learning Path: https://portswigger.net/web-security/learning-paths/sql-injection
- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- OWASP GenAI Security Project: https://genai.owasp.org/

---
*Prepared as a technical learning portfolio project by Sheikh Sabbir Hossain.*

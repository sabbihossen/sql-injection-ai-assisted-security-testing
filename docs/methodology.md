# Methodology

## 1. SQL Injection Fundamentals
The source assignment explains how SQL queries interact with relational databases and how unsafe incorporation of untrusted input can alter query logic. It covers In-band, Blind, and Out-of-band SQL Injection, common impacts, and defensive controls.

## 2. PortSwigger Web Security Academy
The source PDF reports completion of the following deliberately vulnerable labs:
- SQL Injection — Retrieving hidden data
- SQL injection vulnerability allowing login bypass
- SQL Injection — UNION attack, determining the number of columns returned by the query

These are training-lab exercises. Screenshots are included as source evidence, not as independently reproduced results.

## 3. Blind SQL Injection
The assignment describes Boolean-based testing as comparing responses to true/false conditions and time-based testing as observing conditional response delays. It emphasizes that response timing must be distinguished from ordinary network/application variability.

## 4. AI-Assisted Analysis and Manual Validation
The source describes using an AI assistant to explain:
`SELECT * FROM products WHERE category = 'Gifts'`

The AI suggested a controlled UNION-based test in the authorized PortSwigger lab. The assignment then reports manual inspection with Burp Suite Repeater and a three-NULL test. The recorded HTTP/2 200 response and additional empty table row were used to support the column-count conclusion.

AI output was treated as a hypothesis, not proof. Manual validation and objective evidence were required.

## 5. Live-Practice Notes in the Source PDF
The assignment reports SQLMap 1.10.9 findings for two websites:
- Kroslinks Tech — Charmcity (`id` GET parameter): Boolean-based Blind SQLi; MySQL; current database name identified.
- eSCMT — News Details (`id` GET parameter): Time-based Blind SQLi; MySQL/MariaDB; HTTP 403 and 500 responses were noted as limitations.

The source PDF labels these exercises authorized. This project does not independently establish that authorization existed or remains valid. No live testing instructions are provided here. Do not test these systems without explicit written permission and a defined scope.

## 6. Evidence Handling
Screenshots were rendered from selected pages of the supplied PDF. They are labeled by exercise and source page in the evidence index. One page containing a browser password-save overlay was intentionally omitted from the exported evidence set.

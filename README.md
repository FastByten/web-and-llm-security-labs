# Security Labs

Hands-on notes and write-ups from my self-taught path into application security, with a longer-term focus on LLM / AI security.

## About

I'm based in Bulgaria and learning cybersecurity from scratch. My goal is a junior role in application security or penetration testing, then specializing in LLM security (prompt injection, agent and RAG risks).

Everything here is written in my own words, and only covers labs, practice platforms, and systems I'm allowed to test. I only test systems I own or have explicit permission to test: PortSwigger Web Security Academy labs, my own virtual machines, and similar practice platforms.

## Progress

- [x] ~~Linux fundamentals (filesystem, permissions, processes, packages)~~
- [x] ~~Networking fundamentals (IP, DNS, ports, TCP/UDP, TLS)~~
- [x] ~~HTTP fundamentals (methods, status codes, cookies, authentication vs authorization, headers)~~
- [x] ~~Burp Suite basics (Proxy, HTTP history, Intercept, Repeater)~~
- [x] ~~PortSwigger Web Security Academy: Access control~~ 
- [ ] PortSwigger Web Security Academy: SQL injection, XSS, authentication, SSRF, API testing (in progress)
- [ ] Python basics (HTTP requests, JSON, small automation scripts)
- [ ] LLM security: OWASP Top 10 for LLM Applications, prompt injection, Garak

## FEATURED Lab write-ups

| # | Lab | Vulnerability class | Write-up |
|---|-----|---------------------|----------|
| 12 | **Multi-step process with no access control on one step** | Broken access control | [read](portswigger/access-control/12-multi-step-process-with-no-access-control-on-one-step.md) |
| 16 | **Username enumeration via response timing** | Authentication / Password-based login | [read](portswigger/authentication/16-username-enumeration-via-response-timing.md) |
| 21 | **2FA broken logic / enforcement** | Authentication / Multi-factor | [read](portswigger/authentication/21-2fa-broken-logic.md) |
| 22 | **2FA bypass using a brute-force attack** | Authentication / Multi-factor | [read](portswigger/authentication/22-2FA-bypass-using-a-brute-force-attack.md) |

## Lab write-ups

| # | Lab | Vulnerability class | Write-up |
|---|-----|---------------------|----------|
| 1 | Unprotected admin functionality | Broken access control | [read](portswigger/access-control/01-unprotected-admin-functionality.md) |
| 2 | Unprotected admin functionality with unpredictable URL | Broken access control | [read](portswigger/access-control/02-unpredictable-admin-url.md) |
| 3 | User role controlled by request parameter | Broken access control | [read](portswigger/access-control/03-user-role-controlled-by-request-parameter.md) | 
| 4 | User role modified in user profile | Broken access control | [read](portswigger/access-control/04-user-role-modified-in-user-profile.md) |
| 5 | URL-based access control can be circumvented | Broken access control | [read](portswigger/access-control/05-url-based-access-control-circumvented.md) |
| 6 | Method-based access control can be circumvented | Broken access control | [read](portswigger/access-control/06-method-based-access-control-circumvented.md ) |
| 7 | User ID controlled by request parameter | Broken access control | [read](portswigger/access-control/07-user-id-controlled-by-request-parameter.md) |
| 8 | User ID controlled by request parameter, with unpredictable user ID | Broken access control | [read](portswigger/access-control/08-user-id-controlled-by-request-parameter-with-unpredictable-user-id's.md) | 
| 9 | User ID controlled by request parameter with data leakage in redirect | Broken access control | [read](portswigger/access-control/09-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md) |
| 10 | User ID controlled by request parameter with password disclosure | Broken access control | [read](portswigger/access-control/10-user-id-controlled-by-request-parameter-with-password-disclosure.md) |
| 11 | Insecure direct object references | Broken access control | [read](portswigger/access-control/11-insecure-direct-object-references.md) |
| 12 | Multi-step process with no access control on one step | Broken access control | [read](portswigger/access-control/12-multi-step-process-with-no-access-control-on-one-step.md) |
| 13 | Referer-based access control | Broken access control | [read](portswigger/access-control/13-referer-based-access-control.md) |
| 14 | Username enumeration via different responses | Authentication / Password-based login | [read](portswigger/authentication/14-username-enumeration-via-different-responses.md) | 
| 15 | Username enumeration via subtly different responses | Authentication / Password-based login | [read](portswigger/authentication/15-username-enumeration-via-subtly-different-responses.md) |
| 16 | Username enumeration via response timing | Authentication / Password-based login | [read](portswigger/authentication/16-username-enumeration-via-response-timing.md) |
| 17 | Broken brute-force protection, IP block | Authentication / Password-based login | [read](portswigger/authentication/17-broken-brute-force-protection-ip-block.md) |
| 18 | Username enumeration via account lock | Authentication / Password-based login | [read](portswigger/authentication/18-username-enumeration-via-account-lock.md) |
| 19 | Broken brute-force protection, multiple credentials per request | Authentication / Password-based login | [read](portswigger/authentication/19-broken-brute-force-protection-multiple-credentials-per-request.md) |
| 20 | 2FA simple bypass | Authentication / Multi-factor | [read](portswigger/authentication/20-2fa-simple-bypass.md) |
| 21 | 2FA broken logic / enforcement | Authentication / Multi-factor | [read](portswigger/authentication/21-2fa-broken-logic.md) |
| 22 | 2FA bypass using a brute-force attack | Authentication / Multi-factor | [read](portswigger/authentication/22-2FA-bypass-using-a-brute-force-attack.md) |
| 23 | Brute-forcing a stay-logged-in cookie | Authentication / Other Mechanisms | [read](portswigger/authentication/23-brute-forcing-a-stay-logged-in-cookie.md) |
| 24 | Offline password cracking | Authentication / Other Mechanisms | 🔜 Planned |
| 25 | Password reset broken logic | Authentication / Other Mechanisms | 🔜 Planned |
| 26 | Password reset poisoning via middleware | Authentication / Other Mechanisms | 🔜 Planned |
| 27 | Password brute-force via password change | Authentication / Other Mechanisms | 🔜 Planned |
| 28 | SQL injection vulnerability in WHERE clause allowing retrieval of hidden data | SQL Injection | [read](portswigger/sql-injection/Lab-SQL-injection-vulnerability-in-WHERE-clause-allowing-retrieval-of-hidden-data.md)|
| 29 | SQL injection vulnerability allowing login bypass | SQL Injection | [read](portswigger/sql-injection/29-SQL-injection-vulnerability-allowing-login-bypass.md) |
| 30 | SQL injection with filter bypass via XML encoding | SQL Injection | 🔜 Planned |
| 31 | SQL injection attack, querying the database type and version on Oracle | SQL Injection | 🔜 Planned |
| 32 | SQL injection attack, querying the database type and version on MySQL and Microsoft | SQL Injection | [read](portswigger/sql-injection/SQL-injection-attack,-querying-the-database-type-and-version-on-MySQL-and-Microsoft.md) |
| 33 | SQL injection attack, listing the database contents on non-Oracle databases | SQL Injection | 🔜 Planned |
| 34 | SQL injection attack, listing the database contents on Oracle | SQL Injection | 🔜 Planned |
| 35 | SQL injection UNION attack, determining the number of columns returned by the query | SQL Injection | [read](portswigger/sql-injection/SQL-injection-UNION-attack-determining-the-number-of-columns-returned-by-the-query.md) |
| 36 | SQL injection UNION attack, finding a column containing text | SQL Injection | [read](portswigger/sql-injection/SQinjection-UNION-attack-finding-a-column-containing-text.md) |
| 37 | SQL injection UNION attack, retrieving data from other tables | SQL Injection | [read](portswigger/sql-injection/SQL-injection-UNION-attack-retrieving-data-from-other-tables.md) |
| 38 | SQL injection UNION attack, retrieving multiple values in a single column | SQL Injection | [read](portswigger/sql-injection/SQL-injection-UNION-attack-retrieving-multiple-value-sin-a-single-column.md) |
| 39 | Blind SQL injection with conditional responses | SQL Injection | 🔜 Planned |
| 40 | Blind SQL injection with conditional errors | SQL Injection | 🔜 Planned |
| 41 | Visible error-based SQL injection | SQL Injection | 🔜 Planned |
| 42 | Blind SQL injection with time delays | SQL Injection | 🔜 Planned |
| 43 | Blind SQL injection with time delays and information retrieval | SQL Injection | 🔜 Planned |
| 44 | Blind SQL injection with out-of-band interaction | SQL Injection | 🔜 Planned |
| 45 | Blind SQL injection with out-of-band data exfiltration | SQL Injection | 🔜 Planned |
| 46 | Blind SQL injection with time delays and information retrieval | SQL Injection | 🔜 Planned |

## LLM security

| # | Test | Tool | Write-up |
|---|------|------|----------|
| 1 | First prompt injection scan | Garak | [read](garak/experiments/01-prompt-injection/README.md) |


## Environment

- Kali Linux (VirtualBox VM and WSL 2)
- Burp Suite Community Edition
- curl, Python, Git
- Garak (LLM vulnerability scanner)


## Next steps

1. ~~Finish the access control labs~~, then move on to authentication, SQL injection, XSS, and SSRF.
2. Learn enough Python to script HTTP requests and parse JSON.
3. Return to Garak with a better understanding of what each probe and detector does, and investigate individual failures by hand.
4. Work through the OWASP Top 10 for LLM Applications with small hands-on experiments.

 
 
### _NO SECRETS, CREDENTIALS, OR SESSION TOKENS ARE COMMITTED TO THIS REPOSITORY!_ 

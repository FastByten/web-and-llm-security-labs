# Lab: SQL injection UNION attack, retrieving data from other tables

> **Summary:** Used a UNION-based SQL injection in a product search parameter to enumerate the query's column count and data types, then pulled usernames and passwords from a separate `users` table and logged in as `administrator`.

**Platform:** PortSwigger Web Security Academy

**Topic:** SQL injection — **Vulnerability class:** UNION-based SQL Injection — **CWE: CWE-89** (Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection'))

**Tools:** Web browser, Burp Suite (Repeater)

## Goal

Exploit a UNION-based SQL injection to retrieve data from a table (`users`) that isn't part of the application's normal query, then use the recovered credentials to log in as an administrator.

## How I found it

Determined the number of columns in the underlying query by injecting `' UNION SELECT NULL,NULL--` - this returned successfully, while a different NULL count errored out, confirming the query returns 2 columns.

Determined which columns accept string data by replacing each `NULL` with `'a'` in turn - both positions accepted the string, confirming both columns are text-compatible.

Used the known column count and type to pull data from another table: `' UNION SELECT username, password FROM users--`. The response rendered the contents of the `users` table directly in the product listing.

Took the `administrator` row's credentials from the output and logged in.

## What the developer assumed

That the search parameter would only ever be used to filter the intended query and that user input reaching the SQL layer couldn't be restructured into a different query shape - i.e., no expectation that an attacker could append an arbitrary `UNION SELECT` to pivot into unrelated tables.

## Root cause

User-controlled input was concatenated directly into a SQL query string without parameterization or sanitization, allowing injected SQL (`UNION SELECT ...`) to be executed as part of the original query. Because `UNION` requires a matching column count and compatible types, exposing any column that accepts strings is enough to exfiltrate data from any table the database account can read - not just the ones the application intended to expose.

## Fix

- Use parameterized queries / prepared statements so user input is always treated as data, never as SQL syntax.
- Apply least-privilege database accounts (the web app's DB user shouldn't have read access to `users` or any table it doesn't need).
- Defense in depth: input validation/allow-listing on expected input shape, plus a WAF rule for `UNION SELECT` patterns as a secondary control (not a substitute for parameterization).

## What I learned

- The UNION-attack methodology: (1) find column count via NULL probing, (2) find which columns are string-compatible via a literal string probe, (3) use that shape to `UNION SELECT` from any table you can guess or enumerate.
- This lab handed me the table/column names directly - on a real target I wouldn't know them, which means the next skill to build is querying the database's own metadata (schema/information tables) through the same injection point to enumerate table and column names before extracting data.

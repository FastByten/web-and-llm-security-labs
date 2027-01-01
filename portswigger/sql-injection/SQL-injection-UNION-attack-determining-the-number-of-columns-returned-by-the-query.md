# Lab: SQL injection UNION attack, determining the number of columns returned by the query
>**Summary:** Used the `ORDER BY` clause to binary/incrementally probe a query until it broke, confirming the column count with a matching `UNION SELECT NULL` injection, validated via Burp Comparer.

**Platform:** PortSwigger Web Security Academy

**Topic:** SQL Injection — **Vulnerability class:** UNION-based SQL Injection — **CWE:** CWE-89 (Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection'))

**Tools:** Web browser, Burp Suite (Comparer)

## Goal

Determine how many columns the backend SQL query returns, as a prerequisite for a UNION-based injection that will later extract data from other tables.

## How I found it

Injected an `ORDER BY` clause into the vulnerable parameter, incrementing the column index each request:

- `ORDER BY 1`, `ORDER BY 2`, `ORDER BY 3` = normal 200 responses.
- `ORDER BY 4` = 500 Internal Server Error.

Since `ORDER BY n` fails once `n` exceeds the number of columns in the result set, this placed the column count at 3.

Confirmed independently with `UNION SELECT NULL,...`:

- `UNION SELECT NULL` and `UNION SELECT NULL,NULL` = both returned 500 errors.
- `UNION SELECT NULL,NULL,NULL` = succeeded.

Compared the failing responses in Burp Comparer and found them byte-for-byte identical, reinforcing that the failures were the same underlying rule (column count mismatch between the original query and the UNION'd SELECT), not unrelated errors.

## What the developer assumed

- That user-supplied input in the parameter would only ever contain the expected value type (e.g. a category name), never additional SQL syntax.
- That verbose database error messages were safe to return to the client, without considering that they leak internal query structure (e.g. column count) to an attacker.

## Root cause

User input is concatenated directly into a SQL query without parameterization, allowing injected SQL syntax (`ORDER BY`, `UNION SELECT`) to be interpreted by the database. Combined with this, unhandled database exceptions are surfaced to the client as raw errors, turning a blind injection point into one with an observable oracle (200 vs. 500).

## Fix

- Use parameterized queries / prepared statements (or a vetted ORM) instead of string-concatenated SQL.
- Disable verbose database error messages in production; return generic error pages instead.
- Apply least-privilege database accounts so even a successful injection has limited reach.
- Validate/allowlist input where the expected values are a known, fixed set.

## What I learned

- `ORDER BY` incrementing is a reliable, low-noise way to fingerprint column count before attempting `UNION SELECT`.
- `NULL` is the right placeholder when probing column count because it's implicitly convertible to virtually any column type - it isolates the *count* question from the *type* question.
- A 500 response isn't just "broken" - in injection testing it's information. Comparing failing responses (via Burp Comparer) helps confirm that two different payloads are hitting the same underlying constraint, which increases confidence before moving to the next step (identifying which columns accept string data).

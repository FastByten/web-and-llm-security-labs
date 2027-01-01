# Lab: SQL injection UNION attack, finding a column containing text
> **Summary:** The product category filter is injectable. I used a UNION attack to find the number of columns returned by the original query, then worked out which column accepts string data by probing each position. That let me make the lab's random value appear in the page output.

**Platform:** PortSwigger Web Security Academy

**Topic:** SQL injection — **Vulnerability class:** SQL injection (UNION-based) — **CWE: CWE-89** (Improper Neutralization of Special Elements used in an SQL Command, "SQL Injection")

**Tools:** Web browser

## Goal

Make the database return a specific random string (provided by the lab) inside the query results. This confirms I can find a string-compatible column in a UNION attack, which is the prerequisite for extracting data from other tables.

## How I found it

Injected `' UNION SELECT NULL-- ` with an increasing number of `NULL`s. One and two `NULL`s returned an error; three did not. `NULL` is convertible to any data type, so this showed the original query returns **3 columns**.

Replaced one `NULL` at a time with a string literal (`'a'`) and watched the response. Putting it in two of the positions returned a 500 error. Putting it in the **second** position returned a normal page with the string reflected in the results, so that column is string-compatible.

Swapped `'a'` for the random value the lab provided, in the same column, and that was it.

## What the developer assumed

- That the `category` parameter would only ever contain a category name, so it was safe to place directly into the query.
- That the structure of the query (number of columns and their types) was private, so an attacker couldn't build a matching second `SELECT`.
- That the application's error behaviour (a 500 on a type mismatch) was harmless. It actually works as an oracle for the attacker.

## Root cause

User input is concatenated into the SQL string, so the database can't tell the developer's query from attacker-supplied syntax. Once the attacker can close the string literal and append `UNION SELECT`, they control a second result set that is merged with the original and rendered by the page.

UNION only works if both queries have the same number of columns and compatible data types in each position. Those two constraints are what make the column count and column type probing necessary.

## Fix

- Use **parameterized queries / prepared statements** so input is always treated as data, never as SQL syntax.
- Where dynamic values are unavoidable (e.g. sort columns), validate against an **allowlist**.
- Run the application's database account with **least privilege** to limit what a successful injection can read.
- Return generic error pages and log details server-side, so error behaviour can't be used to infer query structure.

## What I learned

- `NULL` is the right placeholder for counting columns because it is compatible with any type. Errors on too few columns and success on the right number give the column count.
- A UNION attack has two constraints: the same number of columns, and compatible types per position. Probing with `'a'` in each position tests the second constraint.
- A 500 error on a type mismatch is itself information leakage.
- Usually only some columns are string-compatible, so in later labs I may need to extract multiple values (e.g. username and password) through a single string column by concatenating them.

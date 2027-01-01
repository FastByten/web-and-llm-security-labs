# Lab: SQL injection attack, querying the database type and version on MySQL and Microsoft
> **Summary:** Exploited a UNION-based SQL injection in a product category filter to extract the backend database's type and version string, demonstrating how a single unsanitized input parameter can leak sensitive environment metadata.

**Platform:** PortSwigger Web Security Academy

**Topic:** SQL injection — **Vulnerability class:** UNION-based SQL Injection — **CWE: CWE-89** (Improper Neutralization of Special Elements used in an SQL Command)

**Tools:** Web browser

## Goal

The objective was to perform a UNION-based SQL injection against a vulnerable filter parameter and use it to retrieve the database type and version string, rather than just extracting application data. This tests whether arbitrary read access to database metadata is possible through a query that was only ever intended to filter a product listing.

## How I found it

The application filtered products by category through a parameter that was passed directly into a backend SQL query. After confirming the parameter was injectable and establishing the correct number of columns in the original query using a UNION SELECT with NULL placeholders, I attempted to substitute one of the NULL values with `@@version` to pull the database version string.

The first few attempts returned no visible change in the response, which suggested either the column count was still wrong or the statement was being rejected outright before reaching the UNION clause.

Testing the comment syntax directly revealed the actual issue: a trailing `--` with nothing after it was not always being treated as a valid SQL comment terminator by the backend parser, so the rest of the original query (appended after my injected clause) was breaking the statement.

Adding a character after the `--` and a space resolved this, allowing the injected UNION SELECT to execute cleanly and the database version to be reflected in the page response.

## What the developer assumed

The developer assumed that user-supplied input to the category filter would only ever contain expected values (e.g., predefined category names or IDs) and that concatenating this input directly into a SQL query string was safe because the input came from a constrained UI element like a dropdown or link, not free-form text entry.

## Root cause

The application built SQL queries by directly concatenating user-controlled input into the query string instead of using parameterized queries or prepared statements. This allowed an attacker to break out of the intended query structure, append an arbitrary UNION SELECT clause, and comment out the remainder of the original query to avoid a syntax error.

## Fix

Use parameterized queries (prepared statements) for all database access involving user input, ensuring that input is always treated as data and never as part of the SQL command structure. Additionally, apply the principle of least privilege to the database account used by the application so that even a successful injection cannot access sensitive system views or version metadata.

## What I learned

Column-count confirmation via UNION SELECT with NULLs is only half the battle — comment syntax matters just as much as column alignment, since a malformed comment terminator can silently break the injected query even when the column count is correct. I also learned that MySQL's single-line comment syntax (`--`) requires a following whitespace character to be parsed as a comment, which is a subtle, engine-specific detail worth checking early when a UNION injection appears "close" but isn't returning results. Going forward, I'll verify comment syntax requirements per database engine (MySQL vs. MSSQL vs. Oracle) as a standard troubleshooting step rather than assuming `--` alone is universally sufficient.

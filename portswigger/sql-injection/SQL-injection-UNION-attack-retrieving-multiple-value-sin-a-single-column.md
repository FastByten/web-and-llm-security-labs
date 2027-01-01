# Lab: SQL injection UNION attack, retrieving multiple values in a single column
> **Summary:** Used a UNION-based SQLi to exfiltrate two columns' worth of data (username and password) through a single text-compatible output column, by concatenating them with a delimiter.

**Platform:** PortSwigger Web Security Academy

**Topic:** SQL injection — **Vulnerability class:** UNION-based SQL Injection — **CWE: CWE-89** (Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection'))

**Tools:** Web browser

## Goal

Retrieve all usernames and passwords from the `users` table, even though the vulnerable query only returns two columns to the page and only one of them is text-compatible - meaning there's only one "slot" available to display exfiltrated data.

## How I found it

I confirmed the query returns 2 columns using `' UNION SELECT NULL,NULL--`, then replaced each `NULL` with `'a'` one at a time to find which columns accept string data - only the second column came back without error, so only that one is text-compatible.

My first attempt to pull both fields, `' UNION SELECT username || '~' || password FROM users--`, returned a 500. The issue wasn't the concatenation syntax, it was that the `SELECT` list only had one expression in it, while the query needs exactly two to match the original column count.

Fixed the arity mismatch by padding with `NULL` for the non-text column and placing the concatenated payload in the text-compatible slot: `' UNION SELECT NULL,username || '~' || password FROM users--`, which returned both values packed into the single usable column, separated by `~`.

## What the developer assumed

That the number of columns rendered on the page limited what data an attacker could retrieve - i.e. "only one displayable column" was treated as "only one piece of data." The developer didn't account for string concatenation letting multiple values ride in a single column.

## Root cause

User input is concatenated directly into a SQL query without parameterization, allowing an attacker to append an arbitrary `UNION SELECT`. Combined with the lab's narrow output surface (one text column rendered), this made column count the main constraint - one solvable with concatenation.

## Fix

Use parameterized queries / prepared statements so user input can never alter query structure, regardless of the application's output surface. Column-count and type matching become irrelevant as an attack vector if the input can't break out of its intended data context in the first place.

## What I learned

- Column-count mismatches in a `UNION SELECT` throw errors (e.g. 500) independent of whether the data types or concatenation syntax are correct - always match arity to the baseline established via `NULL` probing first.
- When only one column is text-compatible, string concatenation (`||`, or `CONCAT()`/`+` depending on DBMS) lets you fit multiple fields through that single channel using a delimiter.
- Worth checking DBMS-specific concatenation syntax (`||` vs `CONCAT` vs `+`) if errors persist after fixing arity.

# Lab: Username enumeration via subtly different responses
>**Summary:** Enumerated a valid username using Intruder's Grep-Extract to isolate a single-character discrepancy (a trailing period) in an otherwise identical error message, bypassing random response noise that defeated simple length-sorting — then brute-forced the password via the one `302` redirect in the results.

**Platform:** PortSwigger Web Security Academy

**Topic:** Authentication — **Vulnerability class:** Username enumeration (response differences too subtle to see by eye / credential brute force)

**Tools:** Burp Suite (Proxy, Intruder, Comparer)

## Goal

Enumerate a valid username, brute-force that user's password, and log into their account. The twist compared to the previous lab: the app's responses look identical at a glance, and even the response lengths jump around for reasons that have nothing to do with the username.

## How I found it

I captured the login POST, sent it to Intruder, and ran Sniper with the username list. This time the results were messy: statuses and lengths varied from response to response, so sorting by length like in the previous lab was useless. The biggest response wasn't the valid username, it was just noise.

I picked a few responses and diffed them in Comparer. I found differences, like a random analytics ID in a script tag and some extra whitespace, but none of them correlated with a specific username. Doing this by hand for a hundred responses would take forever.

Second time around I used Intruder's Grep-Extract (Intruder - Settings - Grep-Extract) to pull the error message `Invalid username or password.` out of every response into a column. After the run, exactly one row was different: its message ended with a trailing period while all the others didn't. That row was the valid username.

With the username fixed, I ran the same setup with the password list as the payload. One response came back as a 302, which means the login succeeded. Logged in with those credentials.

## What the developer assumed

They knew that printing "This user doesn't exist" would leak usernames, so they made both cases print the same message. What they missed is that they didn't make the messages *exactly* identical: one code path appends a period. They also didn't account for the random noise (analytics ID, layout jitter) that defeats naive length-sorting, which ironically made the real signal harder to find by accident but also hid it from lazy defenders.

## Root cause

Two code paths in the login handler produce **nearly** identical error messages, differing by one character (a period). Any observable difference in the response, even one byte, is enough to enumerate usernames. And with no brute-force protection on the endpoint, that username leads straight to a password attack.

## Fix

- Make the failure response byte-for-byte identical on every path: same message, same length, same everything. If possible, run the same work for both cases (e.g. hash a dummy password) so even timing matches.
- Add brute-force defenses on top: rate limiting, lockout/throttling, monitoring. Enumeration fixes and rate limits go together.

## What I learned

- Length-sorting is not a universal trick. When responses contain random content (analytics IDs, nonces, timestamps), lengths jitter and the "odd length" method breaks. This lab is deliberately built to punish that habit.
- **Comparer trick to find noise:** send the same request twice and diff those two responses. Anything that differs between two identical requests is noise by definition, so I can ignore it in every other response. Here that immediately explained the analytics ID.
- **Grep-Extract is the scalpel.** Instead of diffing pages by hand, tell Intruder to extract the field that matters (here, the error message) into a column, and scan that column. One row stood out instantly.
- A one-character difference (a period!) is a vulnerability. If I can measure it, I can automate it.

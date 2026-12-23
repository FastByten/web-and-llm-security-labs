# Lab: Username enumeration via account lock
> **Summary:** Enumerated a valid username in Burp Intruder by scaling to 40 concurrent requests and spotting a response-length shift at the 3-attempt lockout threshold. Then exploited a logic flaw where the locked-out login still leaked whether a password was correct via a distinct response length — recovering the valid password without bypassing the lockout timer itself.

**Platform:** PortSwigger Web Security Academy

**Topic:** Authentication — **Vulnerability class:** Username enumeration via account lock (inconsistent lockout error messages / logic flaw during lockout)

**Tools:** Burp Suite (Proxy, Intruder)

## Goal

Enumerate a valid username by triggering the application's account lockout mechanism, brute-force that user's password despite the active lockout, and log into their account page.

## How I found it

I captured the login POST request and set up a Sniper attack in Burp Intruder targeting the `username` parameter with a static dummy password. The strategy was to send multiple consecutive failed login attempts per candidate username to see which account would trigger an account lock response.

I started by picking the 10 usernames I thought were most likely to exist and configured each to run 10 times in sequence, but none of them triggered an account lock. I repeated the exact same process with the next 10 most likely usernames, and again got no lockout responses.

Next, I loaded all 81 remaining candidate usernames, each repeated 10 times (810 requests total), into a single Sniper attack. Because the scan was moving too slowly on the default settings, I created a custom Resource pool and increased the Maximum concurrent requests from `10` to `40` to speed up the run.

Sorting the results by response Length revealed one username whose responses changed starting on its fourth attempt - confirming that it was a valid account that had triggered the lockout threshold.

With the valid username identified, I configured a second Sniper attack - this time hardcoding the valid username and placing the payload marker on the `password` parameter using the candidate password list.

Just like before, the account lock triggered after the third failed attempt, causing subsequent wrong guesses to return standard lockout responses (length `3396`, with earlier non-locked failures at `3344`). However, the lockout did not stop the backend from evaluating the password properly: sorting by Length showed a single anomaly-payload `summer` returned status `200` with a distinct response length of `3266` because the error message was omitted. After waiting for the 1-minute lockout window to clear, I logged in with the valid username and `summer` to access the account page.

## What the developer assumed

The developer assumed that displaying an account lockout message after three failed attempts prevents brute-force attacks, and that differentiating error messages between locked and non-existent accounts is harmless. They also assumed that as long as login is blocked during the lockout window, any response returned while locked won't leak whether a submitted password was actually correct.

## Root cause

Two flaws combined to make the attack possible:
1. Only valid usernames enter a locked state and return a distinct lockout message (changing response length after 3 failed attempts), allowing an attacker to enumerate valid accounts.
2. When the valid password is submitted while the account is locked, the application suppresses the lockout/invalid-credential error message, creating a measurable difference in response length (`3266` vs. `3396`) that leaks the valid password without needing to bypass the lockout timer.

## Fix

* Use identical status codes, response bodies, and timing regardless of whether a username exists, whether an account is locked, or whether a valid password is entered during a lockout period.
* Check the account lock state *before* validating the password hash, and immediately return the exact same generic failure message without altering response structure on a password match.
* Combine per-account lockouts with progressive delays, IP/rate-based throttling, and monitoring for repeated failed login bursts across multiple usernames.

## What I learned

* Increasing Maximum concurrent requests from `10` to `40` in a custom resource pool dramatically cuts down scan time when testing hundreds of repeated payloads.
* Getting a lockout message on every request doesn't mean the attack is dead—a single response with a shorter length (`3266` instead of `3396`) means the backend handled that payload differently and omitted the error text.
* Testing high-probability candidates first is good practice, but if they miss, automating the remaining list with repeated entries and higher concurrency quickly isolates edge-case accounts.

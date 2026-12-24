# Lab: 2FA bypass using a brute-force attack 

> **Summary:** Bypassed PortSwigger's 2FA by automating the full login-to-MFA cycle in Python (`requests` + threading), working around a 2-attempt lockout and a resetting 4-digit code. Account takeover confirmed in ~4,200 attempts.

**Platform:** PortSwigger Web Security Academy

**Topic:** Authentication — **Vulnerability class:** Broken authentication (2FA brute-force / lockout evasion)

**Tools:** Burp Suite (Repeater, Proxy history), Python [Script](https://github.com/FastByten/web-and-llm-security-labs/blob/main/pentest-toolkit/multithreaded_auth_bruteforce.py) (`requests`, `re`, `concurrent.futures`), Kali Linux terminal, 




## Goal

Brute-force **carlos**’s 4-digit 2FA verification code and log in to his account.

## How I found it

I started by walking through a normal login as a real user would, just watching what Burp picked up. One request stood out immediately: `/login2` carried both a `csrf` token and an `mfa-code` field, which an earlier, simpler 2FA lab hadn’t needed. That was the first sign this lab had an extra layer built in.

To understand that layer, I sent two deliberately wrong codes through Repeater. The app’s response made the rule clear: two failed `mfa-code` attempts kill the session outright and bounce the user back to `/login`. So this wasn’t a simple “guess a four-digit number” problem - it was “guess twice, then log back in from scratch, then guess twice more,” over and over, until the right code turned up.


Tracing the full round-trip through Burp’s Proxy history, the login breaks into four steps, each one dependent on a value handed off by the step before it:

1. `GET /login` = issues the initial session cookie and a first CSRF token
2. `POST /login` = submits the username and password, authenticates, and lands on `/login2`
3. `GET /login2` (or the redirect from step 2) = issues a second, 2FA-specific CSRF token
4. `POST /login2` = submits one candidate `mfa-code`

The code itself is a four-digit number (0000–9999) that also expires and regenerates on its own every so often. So brute-forcing it meant automating this entire four-step cycle, fast enough to outrun both the two-attempt lockout and the code’s reset window.


This was my first time writing Python, so I built the attack up incrementally - one working piece at a time - rather than trying to write the whole thing in one sitting.

1. **Staying logged in.** `requests.Session()` is an object that automatically remembers and resends cookies between requests, the way a browser tab does. Without it, every request looks like a brand-new, logged-out visitor - this is what lets a script carry a login across several steps.
2. **Pulling the CSRF token out of raw HTML.** The token only exists inline in the page, e.g. `<input name="csrf" value="abc123">`. Python’s `re` module searches text for a pattern and pulls out just the part that matters: `re.search(r'name="csrf" value="([^"]+)"', page_text).group(1)` means “find that pattern, then hand back only what’s inside the quotes.”
3. **First working script.** `GET /login` to load the page, regex out the first CSRF token, then `session.post()` the username and password. `requests` follows the server’s redirect automatically, so the response already contains the `/login2` page - no separate request needed to fetch it.
4. **Telling success from failure.** My first attempt checked the response text for “Incorrect verification code,” which gave a false negative - PortSwigger’s actual wording was slightly different. The reliable signal turned out to be the final URL instead: a failed attempt leaves you on `/login2`; a correct one redirects to `/my-account`.
5. **Working around the lockout.** Since two wrong codes kill the session, I wrapped the “load `/login`, authenticate, grab a fresh CSRF token” steps into one reusable function, `get_fresh_csrf()`. A function is just a named, reusable block of code - instead of retyping those lines every time, calling the function runs them and hands back a new token.
6. **Getting two guesses per login instead of one.** After a failed first attempt, the server’s response page already contains a new CSRF token for a second try. So I extracted that one too and submitted a second candidate code before the session reset - doubling the attack’s speed for the same number of logins.
7. **A crash that looked like a bug, but wasn’t.** The script died with `AttributeError: 'NoneType' object has no attribute 'group'`, meaning the regex had found nothing in the page. Right before adding debug `print()` statements to chase it down, I checked the lab instance directly and found it had simply timed out in the background - not a logic error in the code at all.


Single-threaded, the script could only test about one code per second - worst case, that’s two to three hours against a code that resets every 15–30 minutes. Too slow to be reliable.

`concurrent.futures.ThreadPoolExecutor` fixes this by running several copies of the same function at once, each in its own thread. The detail that actually matters: every thread needs its own `requests.Session()`. Share one session across threads and they overwrite each other’s cookies and tokens mid-attack, breaking the whole flow for everyone.

I also used `os._exit(0)` to kill the entire process the instant one thread found the right code - including every other thread still running. A plain `break` would only have stopped that one thread’s loop, leaving the rest to keep guessing uselessly.


Around attempt 3,400, throughput degraded badly for no obvious reason. The cause: none of the requests specified a `timeout=`, and by default `requests` waits indefinitely on a slow connection. A handful of stalled requests were quietly tying up most of the worker threads, starving the rest of the pool. Adding `timeout=5` to every request fixed it immediately.


With eight worker threads, an isolated session per thread, and timeouts in place, the attack found Carlos’s correct code at around attempt \~4,200 and landed on `/my-account` - confirming the account takeover.

## What the developer assumed

That pairing a short, expiring numeric code with a 2-failed-attempt session lockout would make brute-forcing impractical, without accounting for an attacker automating the full re-authentication cycle around that lockout.

## Root cause

The 2FA step had no protection against the underlying weakness of a 4-digit code (only 10,000 possibilities) beyond a session-level attempt counter. Because failing the counter only forces a cheap, fully scriptable re-login rather than blocking the account or the source, an attacker can reset their way around the lockout indefinitely and keep guessing, especially with concurrency. The lockout added friction, not a real ceiling on attempts.

## Fix

Rate-limit or lock the account (not just the session) after a small number of failed 2FA attempts, independent of how many times the user re-authenticates. Use a longer, non-numeric, or longer-lived single-use code, and add IP- or device-based throttling and alerting on repeated failed MFA attempts.

## What I learned

- How to map a multi-step, token-chained HTTP flow from Burp history before trying to automate it.
- First hands-on Python: `requests.Session()`, regex extraction, functions, loops, and eventually `concurrent.futures.ThreadPoolExecutor`.
- Why GUI brute-force tools (Burp Community Intruder, even Turbo Intruder) struggle against stateful, multi-token flows, and why scripting is the standard approach for this class of attack.
- Two practical gotchas that look like bugs but aren’t: default-infinite timeouts silently starving a thread pool, and transient lab/container expiry producing the same symptom as a parsing bug.
- A session-based lockout is not the same as an account-based one - the gap between the two is often the actual vulnerability.

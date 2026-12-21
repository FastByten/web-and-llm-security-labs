# Lab: 2FA bypass using a brute-force attack (PortSwigger)


**Platform:** PortSwigger Web Security Academy\

**Topic:** Authentication — **Vulnerability class:** Broken authentication (2FA brute-force / lockout evasion)

**Tools:** Burp Suite (Repeater, Proxy history), Python (`requests`, `re`, `concurrent.futures`), Kali Linux terminal

## Goal

Brute-force **carlos**’s 4-digit 2FA verification code and log in to his account.

## How I found it

In Burp, I walked the normal login flow and noticed the `/login2` request carried both a `csrf` token and an `mfa-code` field, unlike an earlier, simpler 2FA lab. Testing an intentionally wrong code twice in Repeater showed the app enforces an attempt limit: two failed `mfa-code` submissions invalidate the session and kick the user back to `/login`, forcing a fresh login before another guess.

Mapping the full state machine in Proxy history showed four steps, each depending on a value from the one before it:

1. `GET /login` = initial cookie + `csrf_1`
2. `POST /login` = authenticate carlos, land on `/login2`
3. `GET /login2` (or the redirect from step 2) = `csrf_2`
4. `POST /login2` = submit a candidate `mfa-code`

Since the code space is 0000–9999 and the code itself also expires and regenerates periodically, brute-forcing it meant automating the entire login-to-2FA cycle fast enough to outrun both the attempt lockout and the code’s reset window.

I had never written a line of Python before this, so I built it up gradually, one working piece at a time, rather than writing the whole attack at once:

- **Reusing cookies across requests.** `requests.Session()` is an object that automatically remembers and resends cookies, the same way a browser tab does. Without it, the server would treat every request as a brand-new, logged-out visitor, so this is what lets the script “stay logged in” between steps.
- **Pulling a value out of raw HTML.** The CSRF token only exists inside the page’s HTML, e.g. `<input name="csrf" value="abc123">`. `re` (Python’s regex library) lets you search text for a pattern and pull out just the part you want - `re.search(r'name="csrf" value="([^"]+)"', page_text).group(1)` means “find that pattern, and give me back only what’s inside the quotes.”
- **First working script:** `GET /login` to load the page, regex out `csrf_1`, then `session.post()` the username/password form data. `requests` automatically follows the server’s redirect, so the response already contains the `/login2` page - no extra request needed to get there.
- **Telling success from failure.** My first attempt checked for the literal text “Incorrect verification code” in the response, which gave a false negative because PortSwigger’s actual wording was slightly different. The reliable signal turned out to be the final URL: a failed attempt leaves you on `/login2`, a successful one redirects to `/my-account`.
- **Hitting the lockout.** Burp confirmed two failed `mfa-code` submissions kill the session. To avoid relogging in for every single guess, I wrapped the “load /login, log in, grab the new csrf” steps into a function, `def get_fresh_csrf():`. In Python, a function is just a named, reusable block of code - instead of retyping those four lines every time, calling `get_fresh_csrf()` runs them and hands back a fresh token.
- **Testing two codes per login instead of one.** After a failed first attempt, the server’s response page already contains a *new* CSRF token for a second try, so I regex-extracted that one too and submitted a second candidate code before the session reset - doubling the attack’s speed for the same number of logins.
- **A crash that looked like a bug but wasn’t.** The script died with `AttributeError: 'NoneType' object has no attribute 'group'`, meaning my regex found nothing in the page. Right before adding a couple of debug `print()` lines (showing the response URL and status code), I checked the PortSwigger lab instance and realized the lab had simply timed out in the background - it wasn't a logic error in the code.
- **Going concurrent.** Single-threaded, the script could only test about 1 code per second - roughly 2 or 3 hours worst case against a code that resets every 15–30 minutes. `concurrent.futures.ThreadPoolExecutor` runs several copies of the same function at once, each in its own “thread”. The key detail: every thread needs its *own* `requests.Session()`, otherwise threads overwrite each other’s cookies and tokens mid-attack. I used `os._exit(0)` to instantly kill the whole process, and every thread with it, the moment one thread found the right code - a plain `break` would only have stopped that one thread’s loop, leaving the rest running.
- **A silent slowdown.** Throughput degraded badly after \~3,400 attempts. The cause was that none of the requests had a `timeout=` set, so by default `requests` waits forever on a slow connection - a handful of stalled requests ended up quietly tying up most of the worker threads. Adding `timeout=5` to every request fixed it immediately.
- With all of that in place - 8 worker threads, isolated sessions, and timeouts - the attack found Carlos’s correct code at around attempt **\~4,200** and landed on `/my-account`, confirming the takeover.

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

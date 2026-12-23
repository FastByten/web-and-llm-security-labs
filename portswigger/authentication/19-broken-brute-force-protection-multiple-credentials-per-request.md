# Lab: Broken brute-force protection, multiple credentials per request
> **Summary:** Bypassed a 3-attempt request limiter (and ruled out `X-Forwarded-For` spoofing) by submitting a JSON array of candidate passwords in `"password"` for `carlos` in Burp Repeater. Spotted the valid batch via a `302` response, then binary-searched the list down to the exact password for account takeover just because.

**Platform:** PortSwigger Web Security Academy

**Topic:** Authentication — **Vulnerability class:** Broken brute-force protection (request-level rate limiting bypassed via a JSON array in a single field)

**Tools:** Burp Suite (Proxy, Repeater)

## Goal

Brute-force `carlos`'s password and log into his account. No username enumeration needed this time, the username's given, the challenge is purely about getting past the brute-force protection.

## How I found it

Same opening move as the last brute-force lab: ran a quick Sniper attack with a dummy password just to see when the IP block kicks in. Got blocked after the third request, "You have made too many incorrect login attempts." Same message, same threshold as before.

Tried the trick that worked two labs ago: a Pitchfork attack with an `X-Forwarded-For` header, prefixed `1.1.1.` and a `Numbers` payload from 0 to 100, step 1, to make every request look like it came from a different IP. Didn't work, still blocked after the third request. Worth ruling out, since the lab names sound similar, but this one clearly isn't about a spoofable IP header.

The lab's actual name (multiple credentials per request) was the real hint: instead of sending many requests with one password each, what if a single request could carry more than one guess?

Switched to Repeater to experiment by hand. A few things I tried that didn't work:

- Copying the whole `username=...&password=...` line twice in the body. Doesn't make sense in hindsight, the server just reads one `username`/`password` field, not a list of lines.
- Adding a second password as another key-value pair, like `"password": "guess1", "password": "guess2"`, inside the JSON body. Invalid, a JSON object can't have two keys with the same name, the parser would just keep whichever one it reads last (or reject it outright).

What actually worked: the login request was already JSON, so instead of giving `"password"` a single string, I gave it an array of strings:

```json
{
  "username": "carlos",
  "password": ["fasdasfsad", "dafasdad"]
}
```

First attempt failed on a missing comma, fixed the syntax, and got a `200` back, no error, meaning the server accepted multiple password guesses in one request without complaint.

From there, I split the full candidate password list into 2 batches of around 50 passwords each, formatted ready to paste straight into that array. Ran the first batch in Repeater and got a `302`, meaning one of those ~50 passwords was correct, but I had no way to tell which one from a single response. I could've just followed the redirect into the browser to access the account page and solve the lab, but since the `302` response doesn't tell you which entry in the array matched, I wanted to pinpoint the exact password.

To narrow it down without sending 50 individual requests, I used a binary search: split the winning batch roughly in half, sent just one half, checked whether I still got the `302`. Whichever half still produced it, contained the real password. Repeated that, halving the remaining candidates each time, until only one password was left. Entered the credentials in the browser, got into the account.

## What the developer assumed

That the brute-force protection, counting failed attempts and blocking after a handful of them, was sufficient as long as it counted correctly. They assumed each login *request* represented exactly one login *attempt*, and built the rate limiter around that assumption, without validating that the `password` field actually contained a single value rather than a list.

## Root cause

**The brute-force counter tracks requests, not credential attempts.** The login endpoint happily accepts an array of passwords in a single JSON request and checks all of them against the account, but the protection only sees "one request came in", so it only counts as one strike. That lets dozens of guesses get smuggled past a limiter that was only ever designed to count requests one at a time.


## Fix

- Parse and validate the expected shape of every field, reject a request where `password` is anything other than a single string, don't silently accept an array just because the underlying language or framework happens to allow it.
- Count brute-force attempts per credential guess actually evaluated, not per HTTP request received.
- Layer on IP/account-based throttling that can't be bypassed by batching, and alert on requests with unusually large or unusually-shaped payloads for a login endpoint.

## What I learned

- A field accepting a single value "by convention" isn't the same as a field validated to only accept a single value. If the parser is permissive, the application logic has to be the thing that enforces the constraint, and here, nothing did.
- The difference between what works and what doesn't in JSON injection attempts comes down to actual JSON syntax rules: duplicate keys are invalid/ambiguous, but a single key holding an array is completely valid JSON, that's *why* the array trick worked where the duplicate-line and duplicate-key attempts didn't.
- Binary search is a fast, general way to find one correct value hidden inside a known-good batch, don't brute-force-delete one at a time when you can halve the search space each step instead.
- Two labs can share almost the same name and symptom ("blocked after too many attempts") and still have completely unrelated root causes. Worth testing the obvious prior trick quickly, but not assuming it'll transfer just because the surface behavior looks the same.

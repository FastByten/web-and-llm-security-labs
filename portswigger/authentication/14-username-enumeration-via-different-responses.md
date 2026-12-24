# Lab: Username enumeration via different responses
>**Summary:** Enumerated a valid username via a 2-byte response-length difference in Burp Intruder, then brute-forced its password by spotting the single `302` redirect among otherwise identical `200` responses — successfully logging into the account with no rate limiting in place.

**Platform:** PortSwigger Web Security Academy

**Topic:** Authentication — **Vulnerability class:** Username enumeration (overly informative login error messages / credential brute force)

**Tools:** Burp Suite (Proxy, Intruder)

## Goal

Enumerate a valid username, brute-force that user's password, and log into their account.

## How I found it

I opened the login page and tried a random login, captured the POST request in Burp, and sent it to Intruder.

 Intruder I put a payload marker on the `username` parameter (Sniper attack) and loaded the list of candidate usernames. Ran the attack and sorted the results by response length. Almost everything came back with status 200 and the same length (3352), but the username `an` returned 200 with a length of 3354. That tiny difference means the app treated `an` differently from every other username, so `an` is a valid account. The lesson: a login form doesn't have to say "invalid username" out loud for you to enumerate users; a 2-byte difference in the response is enough.

Same setup, but this time the payload marker went on the `password` field, with `an` fixed as the username and the candidate passwords as the payload. This time I sorted by status code: one entry came back with **302** while everything else stayed 200. A 302 after a login POST means "redirect to the logged-in page", i.e. success. That was the password (`pass` in my run).

Entered the credentials in the browser, got into the account.

## What the developer assumed

They assumed the login form's error handling was safe because it never prints anything dramatic. But the app does behave differently for valid vs invalid usernames: a valid username gets a password check (and a slightly different response), an invalid one fails fast. Any difference the client can observe is a difference an attacker can measure.

They also assumed nobody would send hundreds of login attempts in a loop. There was no rate limiting or lockout stopping Intruder.

## Root cause

Two problems stacked:

1. Observable difference between "invalid username" and "invalid password" paths. The response length (and probably the message text) leaks which usernames exist.
2. No brute-force protection on the login endpoint, so once the username is known, the password can be attacked at full speed.

## Fix

- Return a generic error ("Invalid username or password") with an identical response body and length regardless of which part was wrong. Ideally verify a dummy password hash even for unknown users, so timing matches too.
- Add brute-force defenses: rate limiting, account lockout or throttling, CAPTCHA, and monitoring of failed-login patterns.

## What I learned

- Enumeration doesn't need obvious tells. Sorting Intruder results by length (and by status code) finds differences the eye would miss in the message text.
- A lone 302 in a sea of 200s on a login endpoint almost always means success, because most apps redirect after a valid login.
- Sniper was the right attack type here: one parameter varies, the other stays fixed. For future labs: both positions varying together is Pitchfork, and trying full username+password pairs is Cluster bomb.
- Next time I should also glance at the actual response bodies or use grep-extract for the error message, not only the length column, because some apps keep the length identical and change only the wording.

# Lab: Broken brute-force protection, IP block
>**Summary:** Bypassed a failed-attempt lockout by interleaving Carlos's password guesses with periodic successful logins as a known user, exploiting the app's logic of resetting the counter on *any* successful login rather than per-account - using a Pitchfork attack in Burp Intruder to keep both payloads aligned row by row. Carlos's password recovered and account takeover confirmed.

**Platform:** PortSwigger Web Security Academy

**Topic:** Authentication — **Vulnerability class:** Broken brute-force protection (failed-attempt counter reset via valid login / password brute force)

**Tools:** Burp Suite (Proxy, Intruder)

## Goal

Brute-force Carlos's password and log into his account. The app blocks brute force by counting failed attempts per IP/user, so the password list alone won't cut it this time.

## How I found it

I captured the login POST and ran a quick Sniper attack with the password list. On the third attempt the app responded with "You have made too many incorrect login attempts. Please try again in 1 minute(s)." So the protection is a failed-attempt counter, and it trips fast. Unlike the previous timing lab, no `X-Forwarded-For` trickery was needed here, so I dropped that header.

I had read that a counter like this can often be reset by a successful login from the same IP, so the plan was: interleave my attacks on Carlos with successful logins as wiener (from my own real IP), keeping the counter from ever filling up. In practice that means a payload where every third row is wiener's credentials and the rows between them are Carlos's password candidates.

Since username and password both change per request, this is a Pitchfork attack with two payloads of equal length, aligned row by row:

- Payload 1 (username): the candidate usernames, with `wiener` inserted every third row.
- Payload 2 (password): the candidate passwords, with `peter` inserted every third row, at the same position.

That way every third request is a guaranteed successful login as wiener, which resets the failed-attempt counter, and the requests in between keep guessing Carlos's password.

The first run still got blocked. Looking at the request I'd captured, the first row wasn't from my payloads at all, it was the original credentials already in the request when I captured it. So the alignment was shifted by one: every "wiener:peter" reset landed one position off from where it needed to be. I removed the first entry from both payloads to re-align them, re-ran the attack, and it went through cleanly.

The scan produced one 302 among the responses, which was Carlos's real password. Logged in as `carlos`.

## What the developer assumed

They assumed a failed-attempt counter is a working defense, and that the counter and the account are tied together in a simple way. But they reset the counter on *any* successful login, including a completely different user's, from the same session. So the attacker can keep the counter forever near zero by logging into their own account periodically, which is exactly what the payloads are built to do.

## Root cause

The brute-force protection resets the failed-attempt counter on successful login, without distinguishing *whose* login succeeded. The counter meant for Carlos gets cleared by wiener's successful logins.

## Fix

- Track failed attempts per account (and per session), and only reset or unlock based on that account's own state, e.g. time-based decay or an explicit unlock flow, never as a side effect of an unrelated successful login.
- Keep additional layers on top: throttling, IP reputation, alerting on many-attempts-one-account patterns (even if spread over time), and generic error messages.

## What I learned

- Defenses leak information. That "too many attempts" message was the app telling me exactly which protection was in place and how strict it was. I used it to design the bypass.
- Pitchfork with aligned payloads is the key technique here: username row N must pair with password row N. I generated the interleaved lists so that every third row is a known-good credential pair.
- Watch out for the request you captured: the values already in it count as the first request, and they'll shift your payload alignment by one. This cost me a blocked run before I spotted it.
- This lab and the timing lab are the same theme from different angles: brute-force protection that can be defeated without touching its code, just by understanding its logic.

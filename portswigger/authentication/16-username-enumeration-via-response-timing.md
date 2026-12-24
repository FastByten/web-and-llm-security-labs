# Lab: Username enumeration via response timing
>**Summary:** Enumerated a valid username via a response-timing side channel (padding the password to amplify the hashing delay) while bypassing IP-based rate limiting with a spoofed, incrementing `X-Forwarded-For` header per request. Reused the same IP-rotation setup to brute-force the password directly, confirming account takeover.

**Platform:** PortSwigger Web Security Academy

**Topic:** Authentication — **Vulnerability class:** Username enumeration via response timing (side channel) + IP-based brute-force protection bypass via spoofed header

**Tools:** Burp Suite (Proxy, Intruder)

## Goal

Enumerate a valid username, brute-force that user's password, and log in. The app's responses are identical and the same length for every username, so the only clue is *how long* the server takes to answer. On top of that, the lab has IP-based brute-force protection that has to be bypassed first.

## How I found it

I captured the login POST and ran a Sniper attack over the username list. The response times were all close together, nothing conclusive, and after a while some responses started complaining about too many login attempts. That told me two things: the timing signal was getting drowned out, and there was an IP-based rate limiter in the way.

The timing difference between a valid and invalid username only exists because the server checks the password when the username exists. With a short password that check is nearly instant, so I made the password in my request very long. Now a valid username forces the server to spend real time hashing it, and an invalid username skips that entirely. The gap between the two cases becomes big enough to measure.

Since the rate limiter keys on the client IP, I added an `X-Forwarded-For` header to the request and set up a **Pitchfork** attack:

- Payload position 1: the username list.
- Payload position 2: payload type **Numbers**, from 0 to 100, step 1, with a payload processing rule that prefixes `1.1.1.` so each request gets a fresh IP like `1.1.1.0`, `1.1.1.1`, `1.1.1.2`, ...

Pitchfork pairs them up: request N uses username N and IP N, so every request comes from a "different" IP and the rate limiter never trips.

With the long password and fresh IPs, one username came back with a response time of ~168 ms while the next closest was around 30 ms lower. That outlier was the valid username: the server was hashing my long password for it.

"Fixed the username, kept the same Pitchfork + rotating `X-Forwarded-For` setup (still needed to dodge the rate limiter), but swapped the payload list to the candidate passwords. No timing analysis needed this time, the correct password just returned a 302 instead of the usual failure response."

## What the developer assumed

They assumed the rate limiter makes brute force impossible, so they didn't bother hiding the timing side channel. And they assumed the client IP can be trusted as the rate-limiting key, without realizing that in many reverse-proxy setups the client IP is read from a header (`X-Forwarded-For`) that the client fully controls.

They also didn't consider that an attacker can *amplify* the side channel: a long password doesn't break anything, it just makes the timing difference big enough to see.

## Root cause

Two stacked issues:

1. Timing side channel: the login handler does slow password hashing only for usernames that exist, so response time leaks which usernames are valid. The identical error messages don't matter if the clock disagrees.
2. Trusted client-controlled IP: the brute-force protection identifies the client by `X-Forwarded-For` (or similar), which the attacker can set to a fresh value per request.

## Fix

- Same work on every path: hash a (dummy or real) password regardless of whether the username exists, so timing is uniform. Careful: even "hash a dummy" can be detected if the dummy is faster; ideally do the real hash.
- Don't rate-limit on client-supplied headers. Determine the client IP from the actual TCP connection at the proxy, and have the app trust only the proxy's own header set.
- Generic error messages, request throttling, and monitoring for distributed attacks (many IPs, single target account) on top.

## What I learned

- Timing is a side channel even when everything else is identical. When content and length give nothing, look at the clock.
- Amplification trick: padding the password to a few hundred characters turns a 10 ms timing difference into 100+ ms, easy to spot in Intruder's response time column.
- Pitchfork is the right attack type when two payloads must advance together (username N with IP N). The Numbers payload type + a payload processing prefix rule is a clean way to generate a fresh spoofed IP per request.
- Headers like `X-Forwarded-For` are attacker-controlled input, not identity. Anywhere an app treats them as "who is talking to me", it's a rate-limit bypass waiting to happen.

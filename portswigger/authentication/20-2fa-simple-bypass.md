# Lab: 2FA simple bypass
> **Summary:** Bypassed 2FA by taking the `session` cookie issued right after password verification on `/login2` and sending it directly to `GET /my-account?id=carlos` in Burp Repeater. The app only enforced the 2FA screen in the UI, granting full account access before the second factor was ever verified.

**Platform:** PortSwigger Web Security Academy

**Topic:** Authentication — **Vulnerability class:** Broken 2FA enforcement (session authenticated before second factor is verified)

**Tools:** Burp Suite (Proxy, Repeater)

## Goal

I already have Carlos's username and password, but not his 2FA verification code. Solve the lab by getting into his account page anyway.

## How I found it

Logged in as `carlos` with his real credentials. The app accepted them and redirected me to a 2FA code entry page (`/login2`), asking for a 4-digit verification code I don't have.

I grabbed that `GET /login2` request in Burp and looked at what it was actually carrying: a `session` cookie. That cookie was set the moment I submitted the correct username and password, *before* I ever touched the 2FA step. That told me something important: as far as the server's session store is concerned, I'm already "logged in" at this point, the 2FA page is just a screen the app is choosing to show me, not necessarily something the backend re-checks before serving other pages.

To test that, I took that exact session cookie and built a new request by hand in Repeater:

```
GET /my-account?id=carlos HTTP/2
Host: 0af40025031bf34c81ce1bdb00ac00bb.web-security-academy.net
Cookie: session=rFfPhkRaHYH3xyPGhyYncgrKLn1M4fk
```

No code, no completed 2FA step, just the session cookie from the pending login. Sent it, and got Carlos's account page back.

## What the developer assumed

That showing the user a 2FA prompt was the same thing as enforcing it. The login flow visually gates you at `/login2`, but the actual authorization check for protected pages like `/my-account` never verifies whether that gate was actually passed, it just checks whether a valid session cookie exists at all.

## Root cause

**The session is marked authenticated as soon as the password is correct, not after the second factor is verified.** Two-factor authentication is only meaningful if "authenticated" means "passed *both* factors." Here, the first factor alone was enough to mint a session that every other endpoint treats as fully trusted. The 2FA code is real, it gets generated and would need to be entered through the normal UI flow, but it's never actually load-bearing for anything the backend enforces.

## Fix

- Track 2FA status as part of the session state itself (e.g. `authenticated: true, mfa_verified: false`), and have every protected endpoint check both flags, not just whether a session exists.
- Don't issue a session cookie with full privileges until both factors are confirmed; if an intermediate state is needed for the 2FA step itself, give it its own narrowly-scoped token that can only be used to submit a code, nothing else.
- Treat the 2FA page as a real access-control boundary, not just a UI step the user can click past if they don't resend the right request.

## What I learned

- A password being correct and a login being *complete* are two different things, and it's worth asking explicitly, at the exact moment a session cookie gets issued, what that cookie is supposed to authorize versus what it actually does authorize.
- This is the same family of bug as the earlier access-control labs (a check that exists but doesn't cover every path to the protected resource), just one layer earlier in the flow: here the "path around the check" is simply not finishing the login process at all.
- Before concluding a lab is solved "the right way," it's worth testing whether the result actually matches what the lab's own description claims is true. I initially found a working solve through an unrelated shortcut (the lab's built-in email viewer), which got me into the account but didn't demonstrate the vulnerability the lab describes, going back and solving it without relying on ever seeing the real code is what actually confirmed the real bug.

# Lab: 2FA broken logic

**Platform:** PortSwigger Web Security Academy
**Topic:** Authentication — **Vulnerability class:** Broken 2FA enforcement (client-controlled identity in the verification step)
**Tools:** Burp Suite (Proxy, Repeater, Intruder), Turbo Intruder

## Goal

Get into Carlos's account page. I have my own working credentials (`wiener:peter`) and access to my own email to receive my own 2FA code, but nothing belonging to Carlos.

## How I found it

Logged in as myself and captured the `/login2` request, the one that submits the 2FA verification code. Looking at its body, it wasn't just sending the code, it also included a `verify` field holding my own username (`wiener`).

That stood out immediately: why would the server need to be *told* which user I'm verifying, if it already knows who I am from my session? I changed that field from `wiener` to `carlos` and resent the request. It went through, a `302` (or possibly `200`, I honestly lost track in the moment, but it wasn't an error), confirming Carlos is a real account. Trying a random made-up username in that same field returned a `500` instead, so the field is clearly being checked against something server-side, it's not ignored.

That told me the server lets me *claim* I'm verifying as any username I want, independently of whose login flow I'm actually sitting in. My session was still mine (tied to my own pending 2FA step), but the `verify` field let me redirect who that verification would apply to.

From there it became a brute-force problem: find the correct 4-digit code, with the `verify` field locked to `carlos`. Started with Burp's own Intruder, but Community Edition's throttling made a full 4-digit keyspace attack impractically slow. Switched to **Turbo Intruder** instead (an extension built specifically to avoid that throttling), set up the same attack there, and it finished in a couple of minutes. Found the one request that returned a `302` instead of the usual failure response, loaded that exact request in the browser, and landed on Carlos's account page. Lab solved.

## What the developer assumed

That the identity being verified in the 2FA step would always match whoever's session initiated the login, since that's the only "normal" way to reach that page. They didn't anticipate that the username could be resubmitted as part of the verification request itself, and didn't check it against the session's actual pending login.

## Root cause

**The 2FA verification step trusts a client-supplied username instead of relying on the identity already tied to the session.** My session genuinely only ever completed the first factor (password) for my own account, but the server let the second request's `verify` field decide *whose* account that code check applies to. That turns a two-factor check for "is this really wiener" into a brute-forceable check for "is this 4-digit code valid for whoever this field says it's for", with the attacker choosing the "whoever."

This is a sharper version of the previous 2FA lab's bug. That one let you skip the second factor outright because the session was already privileged. This one still enforces that *a* code must be entered, but doesn't enforce *whose* code it has to be, same family of bug (session identity and verification identity not properly bound together), one step more subtle.

## Fix

- Never let a client-supplied field determine which account a server-side check applies to. The username being verified should come from the server's own session state, not be resent and trusted from the request body.
- Treat the 2FA step as a continuation of the exact same login attempt, cryptographically or server-side tied to the specific session that started it, not a generic "verify this code for this username" endpoint.
- Rate-limit and lock out repeated failed verification attempts on the 2FA step itself, a 4-digit code is only meaningfully secure if it can't be brute-forced in a few minutes.

## What I learned

- Any field that looks redundant (the server "should" already know this) is worth testing by changing it anyway. "Why does this request need to tell the server something it should already know" is a good instinct for finding this exact class of bug.
- Different error codes for a real vs. fake username in that field (`302`/`200` vs `500`) ended up being its own small information leak, confirming Carlos existed before I'd even gotten to the real exploit.
- Burp Community Edition's Intruder throttling is a real practical limit once you need to brute-force a full keyspace (10,000 combinations for a 4-digit code), not just a minor inconvenience. Turbo Intruder solved that cleanly, worth knowing it exists before assuming an attack like this "isn't feasible" just because Community Edition is slow at it.
- Same lesson as the previous lab, two-factor auth is only as strong as the binding between the two factors. If either factor can be satisfied independently, for a different identity than the other factor was checked against, it's not really two-factor anymore.

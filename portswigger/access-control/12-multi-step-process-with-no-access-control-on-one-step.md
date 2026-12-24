# Lab: Multi-step process with no access control on one step
>**Summary:** Self-promoted to admin by sending the final confirmation step of a multi-step role-upgrade flow directly from a low-privilege session - the server enforced access control only on the initial step, so a non-admin could replay the confirmation request with their own session and target username with no further check.

**Platform:** PortSwigger Web Security Academy

**Topic:** Access control — **Vulnerability class:** Broken access control (missing function-level access control / vertical privilege escalation)

**Tools:** Burp Suite (Proxy, Repeater)

## Goal

Promote myself (wiener) to an administrator, even though I only have a normal user account. The lab gives me admin credentials to explore the panel with, but the actual attack has to come from the low-privilege account.

## How I found it

First I played around as the admin to see what "promote a user" actually looks like on the wire. The role change happens in two steps: a first request, then a confirmation request with `confirmed=true` in it. Once I saw that, I sent the confirmation request to Repeater.

Then I logged in as wiener in a separate incognito window, grabbed wiener's session cookie, and pasted it into that confirmation request in Repeater. I also changed the target username from `carlos` to `wiener`, so the request was basically saying "I confirm the upgrade, for me, and here is my (non-admin) session." Sent it, got a 302, lab solved.

Before I found the intended way, I had actually solved it differently: I hand-built the request myself while logged in as wiener, copying the shape of the admin's requests and just fixing the Referer header. It worked, but it assumed I already knew what the admin request looked like. The cookie-swap way is the more honest proof, because it shows someone who was never an admin could pull it off too.

## What the developer assumed

They assumed that if the flow *looks* like an admin flow (admin panel page, Referer header from the admin page, multi-step confirmation), then the person sending it must be an admin. In other words, they trusted the "vibe" of the process instead of checking the actual user's role on the final step.

The Referer header was basically their security check, and that's a big mistake: the Referer is something the *client* sends, so anyone with a proxy like Burp can set it to whatever they want.

## Root cause

The server checked access control at the start of the process (viewing the admin panel) but forgot to re-check it on the confirmation step. That confirmation endpoint happily accepted the role change from any valid session, as long as the request looked right. One unprotected step in a multi-step process is enough, because an attacker can just send that step directly.

## Fix

Check authorization on every step, server-side. On each request, the server should verify from the session that the user actually is an admin, not trust the Referer, the flow, or anything else the client controls. Ideally the check happens in one shared place (middleware) so no endpoint can accidentally skip it.

## What I learned

* Multi-step processes are only as strong as their weakest step. Testing each step in isolation (with Repeater) is a habit now.
* Never trust anything the client sends: headers, Referer, hidden fields. The session cookie is the only thing that tells the server who is asking.
* My first method worked but assumed prior admin knowledge; the official method (swap the session cookie into the real admin request) is the stronger proof of impact, and that's what a real report would want.
* Incognito isn't magic, it's just session hygiene: one account per browser window so my requests provably come from the low-priv user.

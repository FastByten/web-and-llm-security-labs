# Lab: Referer-based access control
>**Summary:** Self-promoted to admin by replaying the role-upgrade request with a low-privilege session cookie while leaving the `Referer: /admin` header intact - the endpoint relied on that client-controlled header as proof of origin instead of verifying the requester's actual session role.

**Platform:** PortSwigger Web Security Academy

**Topic:** Access control — **Vulnerability class:** Broken access control (untrusted Referer header / vertical privilege escalation)

**Tools:** Burp Suite (Proxy, Repeater)

## Goal

Promote myself (wiener) to an administrator while logged in as a normal user. The admin panel is supposed to be off-limits to me, but the lab says access to it is controlled by the Referer header.

## How I found it

I logged in as the admin and promoted `carlos` through the panel, just to see what the request looks like. Unlike the previous lab, there was no confirmation step here, just one request: `GET /admin-roles?username=carlos&action=upgrade`. I noted the request line and, importantly, the Referer header it carried (`/admin`), since the lab name already hinted the Referer matters. I sent that exact request to Repeater.

After that, I logged in as wiener in an incognito window (so my wiener session doesn't overwrite the admin session in the same browser, and my proxy history stays a clean low-priv story). From wiener's session I copied the session cookie, pasted it into the Repeater request in place of the admin's cookie, and changed the target username from `carlos` to `wiener`. The Referer and everything else stayed untouched, it was the genuine admin request, just wearing my session. Sent the request, got a 302, and wiener was an admin. Lab solved.


## What the developer assumed

They assumed the Referer header proves *where* the request came from, and that only the admin panel ever sends requests to the role-change endpoint. So "Referer says /admin" became their entire access check.

The flaw in that assumption: the Referer is set by the client, not the server. Anyone with a proxy can put any Referer value they want on any request. 

## Root cause

The server authorized the action based on a client-controlled header instead of the user's session. The request `GET /admin-roles?username=wiener&action=upgrade` with `Referer: /admin` was accepted even though the session belonged to a regular user.

## Fix

Authorize based on the authenticated session (who the user is), never on headers the client sends. The role-change endpoint should verify server-side that the requester is an admin. The Referer header is fine for analytics or logging, but it must never be a security control.

## What I learned

- This lab and the previous one are the same lesson from two angles: a multi-step process where one step skips the check, and a check that trusts a client-controlled header. Both are "broken access control", both solved by replaying one request with Burp.
- First method (hand-crafting the request) worked because I had admin access to learn the format; the official method (cookie swap into the real admin request) is the stronger proof because it assumes zero admin knowledge.

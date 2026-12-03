# Lab: Referer-based access control

**Platform:** PortSwigger Web Security Academy

**Topic:** Access control — **Vulnerability class:** Broken access control (untrusted Referer header → vertical privilege escalation)

**Tools:** Burp Suite (Proxy, Repeater)

## Goal

Promote myself (wiener) to an administrator while logged in as a normal user. The admin panel is supposed to be off-limits to me, but the lab says access to it is controlled by the Referer header.

## How I found it

First I logged in as the admin and promoted `carlos` to see what the request looks like. Unlike the previous lab, there was **no confirmation step** here, just one request: `GET /admin-roles?username=carlos&action=upgrade`. I noted the request line and, importantly, the Referer header it carried (`/admin`), since the lab name already hinted the Referer matters.

Then I logged in as wiener in an incognito window, sent my own `GET /my-account?id=wiener` request to Repeater, and swapped in the admin-style request line: changed the path to `/admin-roles?username=wiener&action=upgrade` and set the Referer to `/admin`. Sent it, got a 302, lab solved.

That was my first method. The official solution is cleaner: capture the **genuine** admin upgrade request in Repeater, then only replace the admin's session cookie with wiener's. That way nothing is hand-built and the proof shows a real non-admin session succeeding. I redid it that way and it worked too.

Small note to self: the incognito window isn't part of the exploit. It's just so my wiener session doesn't overwrite the admin session in the same browser, and so my proxy history proves every step came from the low-priv account.

## What the developer assumed

They assumed the Referer header proves *where* the request came from, and that only the admin panel ever sends requests to the role-change endpoint. So "Referer says /admin" became their entire access check.

The flaw in that assumption: the Referer is set by the client, not the server. Anyone with a proxy can put any Referer value they want on any request. Trusting it for authorization is like a bouncer only checking what's written on your T-shirt.

## Root cause

The server authorized the action based on a client-controlled header instead of the user's session. The request `GET /admin-roles?username=wiener&action=upgrade` with `Referer: /admin` was accepted even though the session belonged to a regular user.

## Fix

Authorize based on the authenticated session (who the user is), never on headers the client sends. The role-change endpoint should verify server-side that the requester is an admin. The Referer header is fine for analytics or logging, but it must never be a security control.

## What I learned

- This lab and the previous one are the same lesson from two angles: a multi-step process where one step skips the check, and a check that trusts a client-controlled header. Both are "broken access control", both solved by replaying one request with Burp.
- First method (hand-crafting the request) worked because I had admin access to learn the format; the official method (cookie swap into the real admin request) is the stronger proof because it assumes zero admin knowledge.
- Interesting detail: this lab's request is a GET with the parameters in the URL, which is a bad design of its own — state-changing actions should be POST, and GETs like this can leak into logs and browser history.
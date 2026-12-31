# Lab: Method-based access control can be circumvented
>**Summary:** Self-promoted to admin by switching the role-upgrade request from `POST` to `GET` - the authorization check was only enforced on the POST path, so the equivalent GET request reached the same underlying function with no role verification at all.

**Platform:** PortSwigger Web Security Academy

**Topic:** Access control — **Vulnerability class:** Broken access control (authorization check missing on an alternate HTTP method) — **CWE:** CWE-650

**Tools:** Burp Suite (Proxy, Repeater)

## Goal

Log in as `wiener:peter` and find a way to promote myself to admin, even though I'm not one.

## How I found it

First I logged in as the actual admin (`administrator:admin`) just to see how the real "upgrade a user" feature works. In Burp I saw it sends:

```
POST /admin-roles
username=wiener&action=upgrade
```

That's normal, admins are allowed to do that. Then I logged out, logged back in as `wiener` (not an admin), and tried sending that exact same request. Got rejected, as expected.

The lab's name was basically giving away the hint: "method-based." So instead of changing the request itself, I tried changing it from `POST` to `GET`, moving the two values into the URL instead of the body:

```
GET /admin-roles?username=wiener&action=upgrade
```

My first attempt gave a 404, but that was just me messing up the request, I had the path typed twice by accident, and left some leftover headers in there from when it was still a POST (stuff like Content-Length that didn't make sense anymore since there was no body). Cleaned that up and sent it again, still logged in as `wiener`, and it worked. My account got upgraded and the lab solved.

## What the developer assumed

The developers assumed that the only way a user could change admin roles was by going through one specific page in the web interface, which sends a POST /admin-roles request. Because of that, they only checked if the user was actually an admin on that one UI flow.

## Root cause

The authorization check was bound to one specific route (`POST /admin-roles`) instead of to the underlying role-change function itself. The back end still accepted the identical action over `GET`, and that path had no equivalent check, so the request reached the same privileged operation with no verification at all.

The application had one feature with two ways to reach it, and the access control was enforced on only one of those paths.

## Fix

- Enforce the authorization check inside the role-change function itself, so it runs regardless of which HTTP method or route was used to reach it.
- Treat all methods capable of reaching a privileged action (`GET`, `POST`, or any other the framework accepts) as equally sensitive; restrict the accepted methods explicitly rather than assuming only one will be used.
- Don't assume client behavior (e.g. "the UI only ever sends POST") reflects what the server will actually accept.

## What I learned

* A 404 doesn't always mean "wrong idea," sometimes it just means I typo'd the request. Worth double checking the basics (headers, duplicated path) before assuming the whole approach is wrong.
* Looking at how the admin account does something legit first, then trying to do the same thing as a normal user, is a good pattern I want to keep using.

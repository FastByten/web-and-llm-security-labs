# Lab: Method-based access control can be circumvented
>**Summary:** Self-promoted to admin by switching the role-upgrade request from `POST` to `GET` - the authorization check was only enforced on the POST path, so the equivalent GET request reached the same underlying function with no role verification at all.

**Platform:** PortSwigger Web Security Academy

**Topic:** Access control — **Vulnerability class:** Broken access control (authorization check missing on an alternate HTTP method)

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

Best I can explain it: the server has one feature, "change someone's role," and there's only supposed to be one door into it, the POST request the UI uses. Somewhere in the code, there's probably a check like "only let this happen if the request is a POST and the person is an admin." But that site also happens to accept the same action as a GET request, and whoever wrote the check only put it on the POST path. So GET skips the check completely and goes straight to doing the thing.

Basically: there were two ways in, and only one of them had a guard on it.

## Fix

If I were the developer, I'd put the check inside the actual "change role" function itself, so it runs no matter how that function got called, instead of putting the check only in front of one specific route.

## What I learned

* A 404 doesn't always mean "wrong idea," sometimes it just means I typo'd the request. Worth double checking the basics (headers, duplicated path) before assuming the whole approach is wrong.
* Looking at how the admin account does something legit first, then trying to do the same thing as a normal user, is a good pattern I want to keep using.

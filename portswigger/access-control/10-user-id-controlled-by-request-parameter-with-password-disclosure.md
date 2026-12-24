# Lab: User ID controlled by request parameter with password disclosure
>**Summary:** Escalated from a low-privilege account to full admin by swapping the `id` parameter on `/my-account` to `administrator` - the endpoint rendered the requested user's password into the HTML response regardless of session ownership, exposing admin credentials and enabling deletion of the target user.

**Platform:** PortSwigger Web Security Academy

**Topic:** Access control — **Vulnerability class:** Broken access control (Horizontal/Vertical privilege escalation via IDOR & password disclosure)

**Tools:** Burp Suite (Proxy, Repeater)

## Goal

Log in as `wiener:peter`, retrieve the `administrator`'s password from the account page response, log in as `administrator`, and delete the user `carlos` to solve the lab.

## How I found it

First, I logged into my own account (`wiener:peter`) and looked at the request for my account page (`GET /my-account?id=wiener`). In the response, I noticed a password field/section that already had my password (`peter`) prefilled in a masked input in the HTML.

Next, I sent the `GET /my-account?id=wiener` request to Burp Repeater and changed the `id` parameter from `wiener` to `administrator`:

```
GET /my-account?id=administrator HTTP/2

```

The server responded with `200 OK` and returned the `administrator`'s account page, including their password in the response HTML. I copied the password, logged in as `administrator`, navigated to the admin panel, and deleted `carlos`.

## What the developer assumed

The developers probably assumed that masking the password input in the browser (`type="password"`) and only exposing the `id` parameter on `/my-account` was harmless, assuming users would only ever request their own `id` or wouldn't look closely at the response source.

## Root cause

Best I can explain it: the `/my-account` endpoint uses the `id` query parameter to look up which user's profile to load without checking whether the logged-in session actually belongs to that user. On top of that, the page renders the user's password into the HTML response (even if visually masked in the UI), so changing `id=administrator` leaks the administrator's password straight to my session.

## Fix

If I were the developer, I would enforce authorization checks on `/my-account` so a user can only access their own account data based on their authenticated session rather than a client-supplied `id` parameter. I would also avoid prefilling or returning raw user passwords in account page responses altogether.

## What I learned

* A masked password input in the browser only hides characters visually on screen—if the value is in the HTTP response, you can still see it in Burp or the page source.

* Accessing another user's ID via IDOR/broken access control can quickly escalate from viewing profile details to taking over a higher-privileged account like `administrator`.

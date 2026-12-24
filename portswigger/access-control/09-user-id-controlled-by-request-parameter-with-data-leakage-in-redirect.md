# Lab: User ID controlled by request parameter with data leakage in redirect
>**Summary:** Requested another user's `/my-account` page and received a `302` redirect meant to block access - but the server failed to halt execution before the redirect, so the target's full profile and API key were still rendered in the response body, visible by inspecting the raw HTTP response in Burp rather than letting the browser silently follow the redirect.

**Platform:** PortSwigger Web Security Academy

**Topic:** Access control — **Vulnerability class:** Broken access control (Data leakage in HTTP redirect response)

**Tools:** Burp Suite (Proxy, Repeater)

## Goal

Log in as `wiener:peter`, obtain `carlos`'s API key from the response, and submit it to solve the lab.

## How I found it

First, I logged into my own account (`wiener:peter`) and looked at the request for my account page in Burp, which uses an `id` parameter (`GET /my-account?id=wiener`).

Just like I did in the earlier lab (#6), I sent that request to Burp Repeater and tried changing the `id` parameter from `wiener` to `carlos`:

```
GET /my-account?id=carlos HTTP/2
```

At first glance, it felt almost identical to earlier lab (#07). I checked the response in Repeater, saw `carlos`'s API key right there in the body, copied it, and submitted it to solve the lab.

However, looking closer at the response status code, it wasn't a normal `200 OK` page load - it was actually a `302 Found` redirect trying to kick me back to `/login`. Even though the browser would normally follow that redirect automatically and hide the body from view, Burp Repeater showed me the raw HTTP response, where `carlos`'s full account page (including his API key) was still rendered inside the body of the redirect.

## What the developer assumed

The developers assumed that triggering a `302` redirect to the login page whenever someone accesses another user's ID is enough to stop unauthorized users from seeing private data - not realizing that a redirect response can still carry an HTML body if the server doesn't immediately stop running the rest of the page logic.

## Root cause

Best I can explain it: when the server checks if `id=carlos` matches my session (`wiener`), it sees that I'm not allowed and sets a `302 Found` redirect header to send me to `/login`. The mistake is that the code doesn't `return` or `exit` right after setting the redirect. Instead, it keeps executing the rest of the script, fetches `carlos`'s profile and API key from the database, and attaches that HTML to the redirect response. A normal browser ignores that body and just follows the redirect, but intercepting the traffic in Burp shows everything leaked inside it.

## Fix

If I were the developer, I would make sure the server immediately stops executing any further code (using an early `return` or `exit`) right after issuing the redirect response, before it ever queries the database for user profile details.

## What I learned

* Even if an app redirects you (`302 Found`), always check the response body in Burp Repeater—sometimes the server accidentally loads the sensitive page anyway before sending you away.
* What looks like the exact same exploit on the surface can actually be a completely different bug under the hood when you look at the HTTP status codes and response structure.

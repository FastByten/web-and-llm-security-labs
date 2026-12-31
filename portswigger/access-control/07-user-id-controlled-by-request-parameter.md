# Lab: User ID controlled by request parameter
>**Summary:** Accessed another user's account page by editing the `id` parameter in the account URL from `wiener` to `carlos` - the server used that client-supplied value to look up account data without verifying it matched the authenticated session, exposing Carlos's API key directly in the response.

**Platform:** PortSwigger Web Security Academy

**Topic:** Access control — **Vulnerability class:** Broken access control / IDOR (horizontal privilege escalation) — **CWE:** CWE-639

**Tools:** Burp Suite (Proxy, Repeater)

## Goal

Obtain the API key for the user `carlos` and submit it as the solution.

## How I found it

First, I logged into my own account using the provided credentials (`wiener:peter`) just to see how the account page loads normally. Looking at the traffic in Burp Suite, I noticed the request to load the account page uses a URL parameter to specify which user's page to display:

```http
GET /my-account?id=wiener HTTP/2
```

Since the parameter was just the username in plain text, I sent that request over to Repeater to see what would happen if I changed it. I swapped `wiener` out for `carlos`:

```http
GET /my-account?id=carlos HTTP/2
```

Honestly, I expected it to block me or redirect me back to the login page, especially since the lab only took me about five minutes to get through. Instead, it went straight through and loaded Carlos's account page in the response, with his API key sitting right there in the HTML (`2rBz7PDekE0CvdvdYWfBlhrxP8bh0EY5`). I copied the key and submitted it.

*(Note: When logging in initially, the login POST request threw a `302` redirect to `/my-account?id=wiener`, which is how I caught the parameter in the first place).*

## What the developer assumed

The developer assumed that users would only ever visit their own `/my-account` page by clicking the normal links in the web interface, and that no one would manually edit the `id` parameter in the URL or intercept the request to put someone else's username in there. 

## Root cause

The backend used the `id` parameter from the URL directly to look up and return user account data, without checking that it matched the identity tied to the active session.

The session cookie authenticated me as `wiener`, so the server knew who I was, it just never compared that identity against the `id=carlos` value I was requesting. Authentication and authorization were handled as two unrelated steps instead of one check depending on the other.

## Fix

- Derive the target user's identity from the server-side session, not from a client-supplied URL parameter.
- If an `id` parameter must exist at all, verify server-side that it matches the authenticated session's user before returning any data.
- Treat authentication (who is this request from) and authorization (what is that identity allowed to see) as a single dependent check, not two independent ones.

## What I learned

* Always pay attention to URL parameters right after logging in (like during a `302` redirect) - sometimes the biggest clues are sitting right in the first GET request.
* Even though this was an Apprentice-level lab and felt super straightforward, it's a good reminder of how easily IDOR (Insecure Direct Object Reference) vulnerabilities happen when authentication (proving who you are) isn't paired with authorization (checking what you're allowed to see).

# Lab: User ID controlled by request parameter

**Platform:** PortSwigger Web Security Academy
**Topic:** Access control

## Goal

Get `carlos`'s API key and submit it as the answer.

## What I did

Logged in as `wiener:peter`, went to my account page, and looked at the request in Burp:

```
GET /my-account?id=wiener
```

Just changed `wiener` to `carlos` in the URL and sent it. Got a `302` back (no complaints), and the account page loaded showing `carlos`'s username and his API key right there in the HTML. Copied it, submitted it, lab solved.

Took maybe 5 minutes, genuinely the easiest one so far after the last two.

## Why this works

The page is basically saying "show me the account for whatever ID is in the URL" and never checks if that ID actually belongs to the person who's logged in. My session cookie proves I'm `wiener`, but nothing stops me from asking for someone else's `id` in the same request. Classic IDOR, exactly the thing from the very first labs, just with a URL parameter instead of a path.

## How it compares to the others

This one didn't need any Burp trickery (no Repeater editing, no header stuff, no method swapping), just change one value in the address bar basically. Feels like the "textbook" version of broken access control that the later labs (method-based, X-Original-URL) were more disguised versions of.

## Fix

Server should check: is the `id` in the request the same as the logged-in user's own ID? If not, reject it. Don't just trust whatever ID shows up in the request.

## Notes to self

- Nice to have an easy one after the last two. Good reminder that not every lab needs a deep bypass, sometimes the obvious thing is literally the answer.
- Still worth double-checking the response body even when it "looks fine," the API key was just sitting in plain HTML, no digging required.

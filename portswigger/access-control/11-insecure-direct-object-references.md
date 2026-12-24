# Lab: Insecure direct object references
>**Summary:** Noticed sequential chat-transcript filenames (`2.txt`, `3.txt`) and requested neighboring numbers directly via the download endpoint - no ownership check tied a transcript to its session, exposing another user's chat log and the password inside it, which was used to log into their account.

**Platform:** PortSwigger Web Security Academy

**Topic:** Access control — **Vulnerability class:** Broken access control (Insecure Direct Object Reference / IDOR)

**Tools:** Burp Suite (Proxy, Repeater)

## Goal

Find `carlos`'s password from user chat logs stored on the server file system and log into his account using direct/static URLs.

## How I found it

I opened the lab and saw a "live chat" option. When I downloaded a chat transcript, the file was named `2.txt`, and when I downloaded another one right after, it was named `3.txt`. Seeing sequential numbers like that made me curious about what `1.txt` or other numbered files might contain.

In Burp, I checked the `/chat` request first, but nothing there stood out as useful. Then I looked at the `GET` request for downloading transcripts (`/download-transcript/...`), thinking there might be something interesting in how files are fetched.

Since I had downloaded transcripts and saw filenames increment (`2.txt` and `3.txt`), I sent a transcript download request to Repeater and changed the target filename in the request line:

```
GET /download-transcript/1.txt HTTP/2
```

(I also tested `2.txt` and other numbered transcript files in Repeater.) The response returned chat log contents, which had `carlos`'s password. I used that password to log into `carlos`'s account.

## What the developer assumed

The developer likely assumed that chat transcripts wouldn't be accessed outside the normal live chat download flow, or that sequential filenames (`1.txt`, `2.txt`, `3.txt`) wouldn't be guessed and requested directly by another user.

## Root cause

Best I can explain it: the application lets users download chat transcript files directly by specifying a predictable filename in the URL path without checking whether the current user is authorized to view that specific transcript. Because the filenames follow a simple sequential pattern and there is no access control check tying a file to its owner or session, requesting another number exposes someone else's chat log.

## Fix

If I were the developer, I would add an authorization check on the transcript download endpoint to verify that the logged-in user is allowed to access the requested file, and avoid predictable sequential filenames (or store/serve transcripts through a controlled access layer rather than exposing direct object references without permission checks).

## What I learned

* Sequential filenames like `2.txt` and `3.txt` are a big clue to test earlier or neighboring numbers when checking for IDOR.

* Even if one endpoint (like `/chat`) doesn't look helpful, checking related endpoints like file downloads can reveal exposed data.

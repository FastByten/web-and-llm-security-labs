# Lab: Brute-forcing a stay-logged-in cookie
> **Summary:** Reversed a predictable `stay-logged-in` cookie (`base64(username:md5(password))`) and stripped the active `session` cookie in Burp Intruder to force fallback authentication. Brute-forced Carlos's token using chained payload rules (`MD5` -> `carlos:` prefix -> `Base64`) to bypass `/login` rate limits and achieve account takeover.

**Platform:** PortSwigger Web Security Academy  

**Topic:** Authentication — **Vulnerability class:** Insecure Session Management / Weak Remember-Me Cookie  

**Tools:** Burp Suite (Proxy, Repeater, Intruder), Browser DevTools, Python  


## Goal
Analyze how the persistent "stay-logged-in" cookie is structured, reverse its encoding and hashing format, and brute-force Carlos's cookie using the provided candidate passwords list to gain unauthorized access to his account.


## How I found it
I started by authenticating as the provided user (`wiener:peter`) with the "Stay logged in" option enabled.

Inspecting the response in Burp Suite's HTTP History, the server issued both a transient session cookie and a persistent cookie:

```http
Set-Cookie: stay-logged-in=d2llbmVyOjUxZGMzMGRkYzQ3M2Q0M2E2MDExZTllMjE2ZjM2NGI0; Max-Age=...
```

I decoded the Base64 value:

```text
wiener:51dc30ddc473d43a6011e9e216f364b4
```

The payload structure matched `username:<hash>`. The 32-character hexadecimal string suggested an MD5 hash. Testing this against Wiener's password (`peter`) confirmed the pattern:

```bash
echo -n "peter" | md5sum
# 51dc30ddc473d43a6011e9e216f364b4
```

The construction formula is:
```text
base64(username:md5(password))
```

To access Carlos's account, I needed to craft tokens matching `base64(carlos:md5(candidate_password))` and submit them to `/my-account`.

I sent the `GET /my-account` request to Burp Intruder. Initially, tests failed because an active `session` cookie took priority in the application's authentication flow. Once I removed the `session` cookie entirely, the backend evaluated the `stay-logged-in` token directly.

In Burp Intruder:
1. Placed the payload marker around the `stay-logged-in` cookie value.
2. Loaded the candidate passwords as a **Simple list**.
3. Configured three sequential **Payload Processing** rules:
   * **Hash:** MD5
   * **Add prefix:** `carlos:`
   * **Base64-encode**
4. Unchecked URL-encoding to ensure Base64 padding (`=`) remained untouched.

Upon launching the attack, invalid passwords resulted in a `302 Found` redirect to `/login`. The correct password returned a `200 OK` response with a unique response length and a new `Set-Cookie: session=...` header. Loading that session into the browser opened Carlos's account page.


## What the developer assumed
The developer assumed that obfuscating credentials using MD5 hashing and Base64 encoding inside a client-side cookie provided sufficient cryptographic security. They also assumed that password-guessing attacks would only occur through the rate-limited `/login` endpoint, leaving the persistent cookie validation flow unprotected against high-speed offline dictionary attacks.


## Root cause
The persistent cookie is derived deterministically from user credentials (`username:hash(password)`). Because MD5 is an unsalted, legacy, and computationally cheap hashing algorithm, an attacker can generate millions of candidate hashes per second offline. Furthermore, because the server accepts this hash directly as proof of identity, the hash functions as a static password-equivalent without requiring the attacker to know the plaintext password or maintain an active server-side session.


## Fix
1. **Decouple tokens from credentials:** Never derive session identifiers or persistent authentication tokens from usernames, passwords, or their hashes.
2. **Use cryptographically random tokens:** Implement the standard persistent token pattern by generating high-entropy random values (at least 128 to 256 bits from a CSPRNG) upon login.
3. **Store token hashes server-side:** Store only a salted hash (such as SHA-256) of the random token in a database table mapped to the user ID.
4. **Enforce token rotation:** Invalidate and reissue the persistent token on each use (one-time token pairing) to detect token reuse and mitigate session hijacking.

## What I learned
* **Session Token Precedence:** Applications typically validate primary `session` tokens before falling back to persistent "remember-me" cookies. Testing persistent token flows requires stripping out active session cookies to trigger the fallback logic.
* **Burp Intruder Payload Processing:** Chaining native processing rules (MD5 &rarr; Prefix &rarr; Base64) is faster and avoids syntax and whitespace errors (like trailing `\r\n` characters) common with manual scripting.
* **Hashes as Password Equivalents:** Storing hashes in client-facing tokens treats the hash itself as an alternate password, bypassing any security benefits of hashing in the first place.

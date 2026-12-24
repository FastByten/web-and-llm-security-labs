# Lab: User ID controlled by request parameter, with unpredictable user IDs
>**Summary:** Located a target user's "unguessable" GUID leaked in a public blog post's author link, then substituted it into the `/my-account` request to access their account page - demonstrating that an unpredictable identifier alone doesn't prevent IDOR when the ID itself is exposed elsewhere on the site.

**Platform:** PortSwigger Web Security Academy

**Topic:** Access control — **Vulnerability class:** Broken access control (Horizontal privilege escalation / IDOR via leaked GUID)

**Tools:** Browser DevTools, Burp Suite (Proxy, Repeater)

## Goal

Log in as `wiener:peter`, find the unpredictable user ID (GUID) for `carlos`, access his account page to retrieve his API key, and submit it to solve the lab.

## How I found it

First, I logged into my own account (`wiener:peter`) to see how the user account page works and noticed it uses an `id` parameter in the URL containing a GUID instead of a simple sequential number.

Since GUIDs can't be easily guessed or brute-forced, I remembered from the PortSwigger Web Security Academy articles that user GUIDs are often leaked elsewhere on the site—such as in messages, comments, or blog posts. I went back to the main blog page and started checking the posts/reviews until I found one authored by `carlos`.

Inspecting the page source around the blog author header, I found `carlos`'s GUID embedded directly inside the link to his posts:

```html
</h1>
<p>
  <span id="blog-author">
    <a href='/blogs?userId=d68d556d-4671-4603-b2f8-aa42e541643f'>
      carlos
    </a>
```

I copied his GUID (`d68d556d-4671-4603-b2f8-aa42e541643f`), went over to Burp Repeater with my `/my-account` request, and swapped my own ID for `carlos`'s:

```http
GET /my-account?id=d68d556d-4671-4603-b2f8-aa42e541643f HTTP/2
```

Sending that request loaded `carlos`'s account page without any authorization issues. I grabbed his API key from the response and submitted it.

## What the developer assumed

The developers assumed that because GUIDs are random and practically impossible to guess, simply hiding behind an unpredictable identifier was enough to protect a user's account page—forgetting that those same IDs were being publicly exposed in blog author links.

## Root cause

Best I can explain it: the backend endpoint `/my-account` trusts whatever `id` value is passed in the query string without checking if that ID actually belongs to the currently logged-in session. Using a GUID instead of an integer just adds "security through obscurity," and since the application leaks user GUIDs in public HTML links (`<a href='/blogs?userId=...'>`), anyone can look up another user's ID and view their private profile.

## Fix

If I were the developer, I would enforce server-side session validation on `/my-account` so the backend fetches the profile data directly from the active user's session token rather than trusting a user-controlled URL parameter. Additionally, public-facing features like blog author links should use a separate public identifier or username slug rather than exposing internal account GUIDs.

## What I learned

* Unpredictable IDs (like GUIDs/UUIDs) do not fix an Insecure Direct Object Reference (IDOR) vulnerability; they only make it harder to guess if the ID isn't leaked anywhere.
* Always check public pages (like blog posts, comments, or user profiles) in the HTML source code—applications frequently leak internal identifiers in `href` attributes or API responses.

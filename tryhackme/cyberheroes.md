# CyberHeroes

*TryHackMe · Web application security · Solved*

CyberHeroes presents a members-only login. The room’s central question is where the app decides whether someone can get in. This retrospective reconstructs the challenge behavior from public research. [TryHackMe room](https://tryhackme.com/room/cyberheroes)

## 1. Watch what happens when a login fails

An incorrect login displayed a warning. The browser’s **Network** panel showed no request when the warning appeared. That established where this attempt stopped. The browser had evaluated the input locally, so there was no server response to investigate for that attempt.

## 2. Trace the login button to the check

The login button called a JavaScript handler embedded in the page. The handler read both fields and compared them against values supplied in the page source. It stored the username directly and used a reversible text transformation to disguise the password.

Those comparisons explain the Network panel result. The failure branch displayed the warning locally. The success branch made a separate request and displayed the response in the page.

## 3. Identify the trust boundary

The challenge was solved when the success branch returned the flag. By that point, the browser had already received the credential material and the logic for deciding whether the inputs matched. The request that followed fetched the result after the client-side check. The app needed a server-side authentication decision and an independent access check before returning protected content. [MITRE CWE-603 · Use of Client-Side Authentication](https://cwe.mitre.org/data/definitions/603.html)

## 4. Model the access check locally

This Python example models a protected route that consults trusted server-side session state. The first request has no verified session. The second does.

```bash
python -c "print([200 if verified else 401 for verified in (False, True)])"
```

The output is `[401, 200]`. A direct request without a verified session is denied, and a verified session can receive the resource.

## What I learned

Use the Network panel to see whether a login attempt reaches the server, then read the handler to explain what the browser did. When reviewing the design, check what the browser receives before login and what the server requires before returning protected content. A regression test should request that content directly with no session and confirm that the response includes no protected data.

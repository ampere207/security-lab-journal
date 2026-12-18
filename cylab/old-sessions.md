# Old Sessions

*CyLab Security Academy · picoCTF 2026 · Web Exploitation · Solved*

This retrospective summarizes the challenge behavior from research.

## From login to session state

The lab presents a site with registration and login. Signing in creates a server-side session and gives the browser an identifier for that session. Subsequent requests rely on that identifier to carry the identity established at login.

## What exposed the administrator account

A diagnostic view exposed stored session data, including an old administrator session. The server still accepted the administrator’s session after its identifier was exposed. Two controls had failed independently. The application disclosed credential material, and its session lifecycle allowed the old credential to remain usable.

## What to verify in a real application

Keep session identifiers out of diagnostic output. Enforce idle and absolute timeouts on the server, and invalidate the session on logout. Test that an expired or revoked session is rejected even if a client still has its old cookie. [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

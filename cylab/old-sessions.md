# Old Sessions

*CyLab Security Academy · picoCTF 2026 · Web Exploitation · Solved*

This retrospective summarizes the challenge behavior from research.

## 1. Establish what an ordinary session looks like

The lab presents a site with registration and login. Signing in creates a server-side session and gives the browser an identifier for that session. Subsequent requests rely on that identifier to carry the identity established at login.

## 2. Compare the diagnostic view with the normal login flow

A diagnostic view exposed stored session data, including an old administrator session. The server still accepted the administrator’s session after its identifier was exposed. Two controls had failed independently. The application disclosed credential material, and its session lifecycle allowed the old credential to remain usable.

## 3. Check the session lifetime with sample data

In the lab, the diagnostic view showed that an administrator session still existed. Its continued acceptance established the expiration problem. The presence of an old record alone would only show that cleanup was incomplete.

This local Python example models the distinction between a stored record and an active session. The numbers are sample timestamps.

```bash
python -c "expires_at = 100; print(90 < expires_at, 100 < expires_at)"
```

The output is `True False`. The same session record can still exist when the second check runs, but the server should reject it at the expiration boundary.

## What to verify in a real application

Keep session identifiers out of diagnostic output. Enforce idle and absolute timeouts on the server, and invalidate the session on logout. Test that an expired or revoked session is rejected even if a client still has its old cookie. [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

# No FA

*CyLab Security Academy · picoCTF 2026 · Web Exploitation · Solved*

No FA paired a Flask login with two supplied artifacts, the application source and a leaked SQLite user database. This retrospective reconstructs the challenge behavior from public research.

## 1. Read the database and the login code together

The database showed which accounts had two-factor authentication enabled and held the password hashes. The source code established how those hashes were produced. The login handler compared a plain SHA-256 digest of the submitted password with the stored digest. That confirmed the lack of a per-user salt or an intentionally expensive password-hashing function.

The challenge demonstrated that the leaked verifier was enough to recover the administrator’s password through offline guessing. That first result established control of the password factor. The application then displayed a one-time password (OTP) prompt, so there was still a second check to account for.

## 2. Follow the OTP through the pending login

After the first factor succeeded, the server generated a code, recorded it in the Flask session, and redirected the browser to the verification screen. Flask’s default session stores its contents in a signed cookie. The signature protects integrity. The browser still receives the underlying contents. [Flask documentation on sessions](https://flask.palletsprojects.com/en/stable/quickstart/#sessions)

The challenge disclosed the expected OTP to the same browser it was asking to prove possession of a second factor. The server subsequently accepted the exposed code and returned the protected result. That explains why a functioning comparison and an expiration window were insufficient. The first-factor session already carried the answer to the second check.

## 3. Check the intended behavior locally

This example uses Python’s standard library and mock state to check the authorization rule independently of the HTTP interface.

```bash
python -c "sessions = [{'password_verified': True, 'otp_verified': False}, {'password_verified': True, 'otp_verified': True}]; print([s['password_verified'] and s['otp_verified'] for s in sessions])"
```

The output is `[False, True]`. The first session stays pending even after the password is accepted. Only the second can access the protected resource. In a real system, those verification results come from trusted server-side state.

## What I learned

- **A database leak and a weak verifier compound each other.** Use a dedicated password-hashing function such as Argon2id with a unique salt per password. [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- **Trace where the expected code goes.** For a server-issued OTP, keep the expected value or its verifier on the server, bind it to the pending login, and expire it promptly. Deliver the code through the intended second factor and consume it on successful verification. [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)
- **Verify both the response and the protected route.** Check that the pending-login response keeps OTP material server-side, and confirm that protected routes deny a session until both factors have succeeded.

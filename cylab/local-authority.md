# Local Authority

*CyLab Security Academy · picoCTF 2022 · Web Exploitation · Solved*

This retrospective reconstructs the challenge behavior from research.

## 1. Trace the failed login response

The site presented a username and password form. An unsuccessful submission led to a failure page that loaded a browser script. Inspecting the script was more informative than trying more passwords because it showed how the app chose between success and failure.

## 2. Find where the decision was made

The browser script contained both the comparison logic and embedded credential material. The successful outcome was tied to a check the application had delivered to the client. That located the trust boundary failure in the login design rather than in password strength.

## 3. Reproduce the concept locally

```bash
python -c "print('Authenticated' if {'verified': False}['verified'] else 'Denied')"
```

The sample prints `Denied` for a session whose verification state is false. In an application, a trusted server component sets and checks that state.

## What to verify in a real application

Verify credentials on the server and keep password verifiers out of browser assets. Test that the protected response is denied even when a client skips the login UI or claims success. [OWASP · Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

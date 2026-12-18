# IntroToBurp

*CyLab Security Academy · picoCTF 2024 · Web Exploitation · Solved*

This retrospective reconstructs the challenge behavior from research.

## 1. Establish the normal verification flow

Registration led to a page asking for a one-time password. Submitting an invalid code returned an error. That was a useful baseline because it showed the app could reject at least one form of invalid input.

## 2. Compare verification outcomes

Burp Suite made the underlying verification request visible. The lab accepted a malformed verification request and exposed the protected result without a valid code. The difference between that response and the normal rejection showed that validation depended on the shape of the request. The server also needed to enforce the second-factor state before granting access.

## 3. Reproduce the concept locally

```bash
python -c "print([primary and second for primary, second in [(True, False), (True, True)]])"
```

The sample prints `[False, True]`. A successful first factor still leaves access denied until the second factor has also succeeded.

## What to verify in a real application

Keep the session in a pending state until server-side verification succeeds. Add regression cases for incomplete and invalid input, and assert that every protected route still denies access in the pending state. [OWASP · Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)

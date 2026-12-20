# Credential Stuffing

*CyLab Security Academy · picoCTF 2026 · Solved*

This retrospective reconstructs the challenge behavior from public research.

The lab supplied a list of previously exposed username and password pairs and a separate login service. The question was whether an account had reused its credentials across services.

## 1. Identify what the input represents

Each record paired a username with a password. The pairing matters. Credential stuffing relies on credentials already associated with an account elsewhere. It differs from trying many guessed passwords against one account or trying one common password across many accounts.

## 2. Interpret the login results

The lab rejected unsuccessful sign-ins and accepted a reused pair. That result demonstrated that a password could still be valid on a second service after being exposed elsewhere. The issue was credential reuse. The lab did not need a flaw in how the login form parses its input.

## 3. Model the second-factor requirement

This local example compares correct and incorrect passwords with completed and incomplete second-factor checks. The booleans represent trusted server decisions.

```bash
python -c "print([password and mfa for password, mfa in [(False, True), (True, False), (True, True)]])"
```

The output is `[False, False, True]`. Even a correct reused password cannot finish the sign-in when the second factor is pending.

## What I learned

Enforce MFA, encourage unique passwords, and monitor failures across accounts and sources. Rate limits help contain repeated attempts, while MFA addresses the case where a leaked pair is correct on its first use. [OWASP Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html)

# Hashgate

*CyLab Security Academy · picoCTF 2026 · Web Exploitation · Solved*

Hashgate starts with an organization’s login portal and ends with a question about profile ownership. This retrospective reconstructs the challenge behavior from public research. [CyLab challenge page](https://learn.cylabacademy.org/library/750)

## 1. Establish what the guest account can see

The login page’s HTML contained a comment with guest credentials. Signing in opened the guest profile, which displayed a numeric user ID and indicated that the guest lacked access to classified data. That gave the investigation a baseline. The application recognized the session as an ordinary account and could state the access restriction in the interface.

## 2. Compare the profile ID with the URL

The profile URL ended in a 32-character hexadecimal string. That format suggested MD5, but the length alone was only a clue. Comparing it with the MD5 digest of the guest’s displayed ID, represented as decimal text, produced a match. That established a relationship between the visible profile ID and its URL.

## 3. Check whether the server enforces profile ownership

The lab returned the administrator’s profile and protected content to a guest session. The account remained a guest. The server had selected a different record without enforcing who was allowed to view it. That is an **insecure direct object reference (IDOR)**. In this case, the URL used a hash to refer to the user record.

## 4. Model the access check locally

This example uses fictional profile IDs and a policy that allows a user to view their own profile. It checks ownership after the profile has been resolved.

```bash
python -c "viewer = 'demo-guest'; owners = ['demo-guest', 'demo-admin']; print([viewer == owner for owner in owners])"
```

The output is `[True, False]`. The guest can read their own profile. The same guest is denied the administrator’s profile even when the application already knows which record was requested.

## What I learned

Hashing a predictable identifier changes its appearance. The application still needs an authorization check on every profile request, including direct requests for a profile the interface never links to. I’d cover both sides in a regression test. An ordinary account should receive its own profile, and a request from the same session for another account should return no protected data. [OWASP IDOR Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)

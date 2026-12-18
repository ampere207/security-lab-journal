# Crack the Gate 1

*CyLab Security Academy · picoMini by CMU-Africa · Web Exploitation · Solved*

This retrospective summarizes the challenge behavior from research.

## 1. Compare the login form with its HTML source

The challenge starts with a known account and an unknown password. A developer comment shipped in the page source and used ROT13 to obscure its text. The decoded comment described a temporary developer shortcut. HTML comments are delivered to the browser, and ROT13 simply substitutes letters.

## 2. Understand what ROT13 does

The developer note was readable after reversing the character substitution. That clarified the clue without proving the shortcut was active. The login result was the evidence that the server still honored it.

This command decodes a sample unrelated to the login request.

```bash
python -c "import codecs; print(codecs.decode('uryyb', 'rot_13'))"
```

It prints `hello`. ROT13 changes how the text looks while leaving the original recoverable by anyone who reads the page source.

## 3. Identify the server-side trust decision

The server treated a client-controlled request header as permission to skip the ordinary password check. The comment explained why the shortcut existed. The server’s decision to trust data supplied by the requester made the shortcut a backdoor.

## What to verify in a real application

Remove debug authentication branches from production builds. Add a regression test that sends an invalid login with developer or diagnostic headers and verifies that authentication still fails. Include shipped HTML and production configuration in the review. [MITRE CWE-489 · Active Debug Code](https://cwe.mitre.org/data/definitions/489.html)

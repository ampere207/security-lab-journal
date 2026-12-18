# Crack the Gate 1

*CyLab Security Academy · picoMini by CMU-Africa · Web Exploitation · Solved*

This retrospective summarizes the challenge behavior from research.

## The clue in the login page

The challenge starts with a known account and an unknown password. A developer comment shipped in the page source and used ROT13 to obscure its text. The decoded comment described a temporary developer shortcut. HTML comments are delivered to the browser, and ROT13 simply substitutes letters.

## Why the login check failed

The server treated a client-controlled request header as permission to skip the ordinary password check. The comment explained why the shortcut existed. The server’s decision to trust data supplied by the requester made the shortcut a backdoor.

## What to verify in a real application

Remove debug authentication branches from production builds. Add a regression test that sends an invalid login with developer or diagnostic headers and verifies that authentication still fails. Include shipped HTML and production configuration in the review. [MITRE CWE-489 · Active Debug Code](https://cwe.mitre.org/data/definitions/489.html)

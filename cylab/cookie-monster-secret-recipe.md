# Cookie Monster Secret Recipe

*CyLab Security Academy · picoCTF 2025 · Web Exploitation · Solved*

This retrospective summarizes the challenge behavior from research.

## Read beyond the login error

The login page reports access denied, yet the response still sets a cookie in the browser. The visible page describes the result of authentication. The response metadata reveals what the server actually sent along with that result.

## Why the cookie exposed the recipe

The cookie held a Base64 representation of the secret. Some of the Base64 padding also appeared in percent-encoded form. Both layers are reversible ways of representing bytes, so the application had already sent the underlying information to the browser. [RFC 4648 · Base-N Encodings](https://www.rfc-editor.org/rfc/rfc4648#section-12)

## What to verify in a real application

Keep protected values on the server and use an opaque identifier when a browser needs to refer to session state. Review response headers and stored cookies on failed requests as well as successful ones. A denial page can coexist with an unintended disclosure elsewhere in the response.

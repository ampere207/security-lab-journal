# Cookie Monster Secret Recipe

*CyLab Security Academy · picoCTF 2025 · Web Exploitation · Solved*

This retrospective summarizes the challenge behavior from research.

## 1. Compare the page with the response metadata

The login page reports access denied, yet the response still sets a cookie in the browser. The visible page describes the result of authentication. The response metadata reveals what the server actually sent along with that result.

## 2. Identify the two encoding layers

The cookie held a Base64 representation of the secret. Some of the Base64 padding also appeared in percent-encoded form. Both layers are reversible ways of representing bytes, so the application had already sent the underlying information to the browser. [RFC 4648 · Base-N Encodings](https://www.rfc-editor.org/rfc/rfc4648#section-12)

## 3. Decode a sample value locally

The percent escapes represented Base64 padding, so the order of operations mattered. This sample shows the intermediate value as well as the final text.

```bash
python -c "from urllib.parse import unquote; from base64 import b64decode; value = unquote('aGk%3D'); print(value); print(b64decode(value).decode())"
```

The first line, `aGk=`, shows that percent decoding restored the padding. The second line, `hi`, shows that Base64 decoding recovered the original text. In the challenge, the same distinction explained how sensitive data could be readable despite looking opaque in storage.

## What to verify in a real application

Keep protected values on the server and use an opaque identifier when a browser needs to refer to session state. Review response headers and stored cookies on failed requests as well as successful ones. A denial page can coexist with an unintended disclosure elsewhere in the response.

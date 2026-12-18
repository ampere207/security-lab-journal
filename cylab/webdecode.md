# WebDecode

*CyLab Security Academy · picoCTF 2024 · Web Exploitation · Solved*

This retrospective reconstructs the challenge behavior from research.

## 1. Inspect the page behind the clue

The challenge site had several pages. The About page explicitly pointed toward inspection. In the markup, a section carried an unusual attribute with a long encoded value that was absent from the visible text.

## 2. Identify the encoding

The value decoded as Base64. The decoded text contained the challenge answer, which established that the server had already delivered it in HTML. The attribute was a storage location in the document, and Base64 only changed the representation.

## 3. Reproduce the concept locally

```bash
python -c "import base64; print(base64.b64decode('aGVsbG8=').decode())"
```

The sample decodes to `hello`. Base64 is useful for transporting bytes as text. Anyone who has the encoded value can recover the original bytes.

## What to verify in a real application

Review HTML attributes, inline scripts, and serialized page state for secrets before shipping. Only send protected values after completing authorization on the server. [RFC 4648 · Base64](https://www.rfc-editor.org/rfc/rfc4648#section-4)

# Inspect HTML

*CyLab Security Academy · picoCTF 2022 · Web Exploitation · Solved*

This retrospective reconstructs the challenge behavior from research.

## 1. Compare the page with its source

The rendered page offered little to investigate. Opening its HTML source exposed material the browser had received outside the visible page content.

## 2. Recognize the disclosure in a comment

The challenge answer sat in an HTML comment. Reading the source was sufficient to find it. The browser suppresses comments in the rendered view, but the original bytes are still available to the recipient.

## 3. Reproduce the concept locally

```bash
python -c "import re; print(re.search(r'<!--(.*?)-->', '<p>Hello</p><!-- editorial note -->').group(1).strip())"
```

The sample prints `editorial note`, demonstrating that the comment remains in the source string even though a browser would only display `Hello`.

## What to verify in a real application

Check the final HTML response for comments and other client-visible data during release review. Keep internal notes and sensitive values in source files or systems that are never delivered to users. [HTML Standard · Comments](https://html.spec.whatwg.org/multipage/syntax.html#comments)

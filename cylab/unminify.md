# Unminify

*CyLab Security Academy · picoCTF 2024 · Web Exploitation · Solved*

This retrospective reconstructs the challenge behavior from research.

## 1. Switch from the rendered page to the markup

The page described its source as compressed. Viewing the HTML showed that markup that would normally span many lines had been packed together. The browser still parsed it into ordinary elements.

## 2. Use structure to read compact source

The inspector presented the element tree with separate nodes, making it easier to read the attributes. The challenge answer was present in the delivered markup in plain text. Formatting changed how easy it was to spot, while the browser received the same data.

## 3. Reproduce the concept locally

```bash
python -c "from xml.dom.minidom import parseString; print(parseString('<main><p>Example</p></main>').toprettyxml())"
```

This well-formed sample prints an indented tree with `main` and `p` on separate lines. The text `Example` survives the formatting change.

## What to verify in a real application

Review the built page as well as the template that produced it. Minification reduces the size of shipped assets. It leaves information in any fields the build preserves. [HTML Standard · Parsing HTML documents](https://html.spec.whatwg.org/multipage/parsing.html)

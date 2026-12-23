# SSTI2

*CyLab Security Academy · Web Exploitation · Solved*

SSTI2 showed how a text field can expose server-side functionality when an application renders the submitted value as template source. My submission caused the renderer to return the flag.

## 1. Identify what the renderer interpreted

The application evaluated the input as a Jinja expression. That explains why the response contained the result of evaluation rather than the submitted text. The room also tried to restrict template syntax through input filtering. A filter that checks the raw string can miss meaning the renderer assigns to it later.

## 2. Confirm the impact

The expression reached functionality outside the intended rendering task and returned data from the host. Seeing the flag in the response confirmed that the template had access to server-side data beyond the announcement it was supposed to display.

## 3. Check the intended behavior locally

This standard-library example uses a fixed template and supplies template-like text as a value.

```bash
python -c "from string import Template; print(Template('Announcement: ' + chr(36) + 'text').substitute(text='{{ sample }}'))"
```

The expected output is `Announcement: {{ sample }}`. The submitted text remains literal. This example illustrates the rendering boundary with a simpler template engine. A regression test for the real application should exercise its Jinja rendering path.

## What I learned

Load a fixed template, pass input as data, and expose only the objects needed to render the page. Test that template-like input is rendered literally and that the response contains only data the page is authorized to display. These checks address the evaluation boundary directly.

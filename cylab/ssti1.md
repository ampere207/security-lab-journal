# SSTI1

*CyLab Security Academy · picoCTF 2025 · Web Exploitation · Solved*

This retrospective summarizes the challenge behavior from research.

## 1. Establish how normal text is rendered

The lab takes an announcement and displays it on a page. The relevant observation is that the server evaluates template expressions supplied as announcement text. That reveals where interpretation happens and distinguishes the behavior from ordinary text reflection.

## 2. Separate expression evaluation from its impact

In server-side template injection, user-controlled text becomes part of the template program. The lab’s template context exposed enough capability to reach data on the host. The expression result demonstrated evaluation. The access to host data demonstrated the impact of that evaluation in this particular application.

## 3. Check how a fixed template treats input

The announcement field reaches a server-side renderer. A safe renderer should keep the fixed template and the submitted value separate. This local example uses Python’s standard-library template class and passes a string that looks like a placeholder as data.

```bash
python -c 'from string import Template; print(Template("Announcement: ${value}").substitute(value="${example}"))'
```

It prints `Announcement: ${example}`. The fixed template substituted the announcement once and preserved the submitted text literally. A regression test can assert the same property for the application’s own rendering engine.

## What to verify in a real application

Render a fixed template and pass user input through its data parameters. Test that input resembling template syntax renders as literal text. Review call sites that build templates dynamically, especially when rendering code has access to application objects or host resources. [PortSwigger · Server-side template injection](https://portswigger.net/kb/issues/00101080_server-side-template-injection)

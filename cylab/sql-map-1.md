# SQL Map 1

*CyLab Security Academy · picoCTF 2026 · Solved*

This retrospective reconstructs the challenge behavior from public research.

SQL Map 1 combined an injection flaw in an authenticated search feature with weak password storage. The login page was the entry point to the application, while the search feature exposed the database weakness.

## 1. Establish what normal search returns

A regular account could sign in and use the search box. Its visible results included decoys. That gave the investigation a baseline and helped distinguish the intended search output from unrelated data the application should never have returned.

## 2. Separate the injection from the authentication impact

The lab used sqlmap findings to identify SQL injection in the search and show that credentials data was reachable from that feature. The exposed password verifiers used MD5. The challenge ultimately returned the real flag after a login with credentials recovered from the exposed data. These were two distinct failures. Search exposed data outside its purpose, and the password storage design made the exposed verifier easier to misuse.

## 3. Keep search input separate from SQL

This in-memory fixture treats a search term containing an apostrophe as literal data.

```bash
python -c "import sqlite3; db = sqlite3.connect(':memory:'); db.execute('CREATE TABLE catalog (title TEXT)'); title = 'Reader' + chr(39) + 's Guide'; db.execute('INSERT INTO catalog VALUES (?)', (title,)); print(db.execute('SELECT title FROM catalog WHERE title = ?', (title,)).fetchone()[0])"
```

It prints `Reader's Guide`. The bound value changes which catalog row matches while the query structure remains fixed.

## What I learned

Bind search values and give the search component access only to its intended data. Store password verifiers using a dedicated, salted password-hashing function. In a regression test, verify that an ordinary session can search the catalog while receiving only catalog data. [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

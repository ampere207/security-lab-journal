# Secret Box

*CyLab Security Academy · picoCTF 2026 · Solved*

This retrospective reconstructs the challenge behavior from public research.

Secret Box presented a vault that showed each signed-in user their own entries. The supplied application source made it possible to compare what the interface promised with what the database calls actually enforced.

## 1. Follow a normal secret through the application

An ordinary account could create a secret and see it in its own vault. That established the expected behavior and identified two paths to review in the source: the write that stores the secret and the read that displays it.

## 2. Compare how the database calls handle input

The important flaw was in the create-secret operation. It embedded the submitted content into an SQL statement instead of binding it as a value. Even if the read path filters by owner, the vulnerable write can still make the database access data outside that owner's records. The lab demonstrated that an ordinary user could obtain protected data through this boundary.

## 3. Bind the content in a local example

This in-memory SQLite fixture inserts a note containing an apostrophe through a bound parameter.

```bash
python -c "import sqlite3; db = sqlite3.connect(':memory:'); db.execute('CREATE TABLE notes (body TEXT)'); db.execute('INSERT INTO notes (body) VALUES (?)', (chr(79) + chr(39) + 'Reilly',)); print(db.execute('SELECT body FROM notes').fetchone()[0])"
```

It prints `O'Reilly`. The apostrophe survives as part of the stored text because the database driver handles the value separately from the SQL statement.

## What I learned

Review writes alongside reads. Bind every untrusted data value and restrict the application database role to the operations it needs. A regression test should confirm that free-form content is stored literally and that a user's vault never contains another user's protected data. [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

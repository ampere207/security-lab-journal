# Corridor

*TryHackMe · Web application security · Solved*

Corridor opened on a picture of a hallway with clickable doors. Each door led to a different URL. The puzzle was to work out what the URLs represented and whether the doors shown on the landing page were the only ones the server would serve.

## 1. Compare the door URLs

I started with the first six visible doors and compared the last segment of each URL. The values looked like hashes. With several door numbers and their corresponding URLs to compare, I had enough examples to test whether the numbers and slugs were related.

## 2. Recognize the pattern

The slugs matched the MD5 digests of the door numbers written as text. The same pattern held through door 14. Seeing it repeat across the doors gave me confidence that the slugs were derived from the numbers.

The important distinction was that I could recognize the inputs because the candidate set was small and predictable. Hashing likely inputs and comparing the results is enough to identify a match. MD5 is a one-way hash function.

## 3. Check what the server would serve

Once I understood how the visible doors were labeled, I wondered whether the server would also serve an unlisted door. The server returned that page, and it contained the flag I submitted to complete the room.

## What I learned

Corridor illustrates an **insecure direct object reference (IDOR)**. The URL referred to a door resource, and the server returned the resource without enforcing whether the requester should be able to access it. The landing page controlled which doors users could see. The server needed its own access check for each door request.

Even a stronger hash would leave predictable door numbers easy to guess. The fix is to enforce access on the server for every requested object, then test that a request for an unauthorized object is rejected regardless of how its identifier is formatted.

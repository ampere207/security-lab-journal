# North-South

*CyLab Security Academy · picoCTF 2026 · Web Exploitation · Solved*

North-South was a challenge about IP-based routing. I solved it from Kali Linux using Tor. The important change was where the request appeared to come from.

## 1. Understand the routing clue

The lab’s Nginx configuration explains the two backends in the challenge name. The reverse proxy used a GeoIP lookup on the incoming connection. It sent requests classified as coming from Iceland to the south backend and used the north backend by default. Both paths started at the same public URL, so the proxy’s routing decision determined which response the browser received.

## 2. Change the network path from Kali

I used Tor in Kali to give the lab request an Icelandic exit. The destination saw the exit relay’s IP address. That was the address the lab could use for its country lookup. [Tor Project · Shared exit relay IP addresses](https://support.torproject.org/tor-browser/encountering-issues/captchas/)

## 3. Confirm the result

The response through the Icelandic exit contained the flag, which I submitted to complete the challenge. The result matched the routing rule. The country attached to the connection controlled which backend served the request.

## What I learned

IP geolocation can help select a regional backend. It identifies the apparent network origin, which can be a relay or proxy. If a regional backend serves sensitive data, it should check the requester’s identity and permissions before returning it. A defensive regression test would verify that a request without permission receives no protected data from either backend, even when the proxy routes it to the expected region.

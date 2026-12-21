# Crack the Gate 2

*CyLab Security Academy · Web Exploitation · Solved*

The lab gave me a known account and a password list. The login’s rate limiter was supposed to slow repeated attempts. The question was how the server decided that two requests came from the same client.

## 1. Inspect the login request

I opened the instance, downloaded the supplied list, and captured the login request in Burp Suite. Looking at the request let me distinguish the submitted credentials from the HTTP metadata the server could use when counting failed attempts.

## 2. Trace the rate limiter’s trust decision

The decisive field was `X-Forwarded-For`. Reverse proxies can use it to communicate the client address they observed. In the lab, the application accepted the field from the requester and used its value as the rate-limit key. The request still came from the same client, but the server counted attempts separately when the claimed address changed.

## 3. Confirm the successful response

I compared the responses in Burp and looked for one that differed from the routine login failures. Status and body length were useful for triage. The response content was the confirmation: it contained the flag.

A `429 Too Many Requests` means a limiter rejected that request. It does not establish which key the server used. Likewise, a `200 OK` or a redirect can be part of a failed login flow. The content and destination distinguish a real success from a different presentation of the same failure.

## 4. Check a safer rate-limit key locally

This Python example models requests arriving directly from the same peer outside the trusted proxy path. The application counts all three under the peer address observed by the transport.

```bash
python -c "from collections import Counter; peers = ['192.0.2.10'] * 3; print(dict(Counter(peers)))"
```

It prints `{'192.0.2.10': 3}`. The three requests count toward the same limit. In a proxied deployment, configure the edge to sanitize forwarding headers and accept the resulting identity only from explicitly trusted proxies.

## What I learned

A rate limiter depends on the integrity of its key. I would test both the direct and proxied paths, confirm that client-supplied metadata cannot reset attempt counts, and apply account-based limits alongside source-based controls.

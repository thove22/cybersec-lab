# <Machine name> — <platform>

| Field | Value |
|-------|-------|
| Platform | Hack The Box / TryHackMe / VulnHub / other |
| Difficulty | Easy / Medium / Hard |
| OS | Linux / Windows |
| Target IP | 10.10.10.x |
| Date | YYYY-MM-DD |

## Summary

One or two sentences: what the box was about and the key steps (for example,
"anonymous FTP leaked credentials, reused for SSH, then a sudo misconfiguration
gave root").

## 1. Reconnaissance

Scope, connection, and the first scans.

```bash
nmap -sS -sV -p- <ip>
```

## 2. Enumeration

Services, versions, and what each one exposed.

## 3. Foothold

How initial access was gained, and the first flag.

## 4. Privilege escalation

The path from the initial user to root/administrator, and the final flag.

## 5. Lessons

- What the intended path was.
- What slowed you down, and what you would check first next time.
- Which weaknesses would have been caught by hardening or monitoring (tie back
  to the `docs/` topics where relevant).

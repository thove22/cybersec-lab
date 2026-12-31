# <Machine name> — <platform>

<!--
Authoring conventions for every walkthrough (read before writing):

1. Structure the write-up by the penetration-testing phases in
   docs/pentesting/penetration-testing.md (PTES): reconnaissance, enumeration,
   vulnerability assessment, exploitation, post-exploitation. Raw notes are
   allowed to be messy; the final walkthrough is not. If a step was really a
   loop back to an earlier phase (new creds send you back to enumeration), say
   so, but keep the headings in order.

2. Teach the first time, link after that. The first time a new topic, tool or
   technique shows up (steganography, WordPress theme/plugin shells, lateral
   movement, a specific Nmap scan), add a short plain-language explanation of
   what it is and why it fits here, so a reader meeting it for the first time
   can follow. When the topic already has a docs/ page (Nmap, Metasploit,
   privilege escalation), link to it instead of repeating it in full.

3. Open questions are allowed. A section can pose a reflective question framed
   in its context and leave it unanswered on purpose, to make the reader think
   (for example, "the upload worked, but why did the first callback never
   arrive?"). Use these sparingly.

4. First person, honest outcomes. Keep the human voice, show the dead ends and
   the fixes, and never dress up a failed step as a clean one.

5. Tags (table row below) name the attacks, techniques and notable tools used
   on this box, so the write-ups are searchable by method. Comma separated,
   Title Case, e.g. Steganography, WordPress, Reverse shell, Lateral movement,
   Privilege escalation, Dirty COW.
-->

| Field | Value |
|-------|-------|
| Platform | Hack The Box / TryHackMe / VulnHub / other |
| Difficulty | Easy / Medium / Hard |
| OS | Linux / Windows |
| Target IP | 10.10.10.x |
| Date | YYYY-MM-DD |
| Tags | attacks and techniques used, e.g. Steganography, WordPress, Reverse shell, Lateral movement, Privilege escalation |

## Summary

Two or three sentences: what the box was, the key chain from first access to
root, and the one or two techniques that mattered most (for example, "a
credential hidden in an image with steganography opened the WordPress admin,
a malicious theme gave a web shell, and a writable cron job escalated to
root").

## Setup

Optional, only when it matters for reproducing the box: the network, NIC model,
disk bus, and the stated objective. Skip it for a straightforward target.

## 1. Reconnaissance

PTES phase 1, information gathering. Scope, how you connected, host discovery,
and the first scans. Explain a scan the first time its flags matter, and link
to the Nmap section in docs/pentesting/penetration-testing.md rather than
re-teaching the tool.

```bash
nmap -sS -sV -p- <ip>
```

## 2. Enumeration

PTES phase 2. Services, exact versions, and what each one exposed: web
directories, shares, CMS fingerprints, hidden files. This is where a new
technique (steganography on a downloaded asset, a CMS login panel) usually
first appears, so introduce it here.

## 3. Vulnerability assessment

PTES phase 3. The weaknesses the enumeration pointed to, and which one you
chose as the way in. Name the CVE or exploit, and say why it was the best
first attempt (unauthenticated, maintained module, matches the version).

## 4. Exploitation

PTES phase 4. How initial access was actually gained, and the first flag.
Show the real attempts, including the ones that failed and what you changed.
If the foothold is a web shell (WordPress theme or plugin, an upload form),
explain how the shell gets executed, not just how it gets uploaded.

## 5. Post-exploitation

PTES phase 5. Everything after the first foothold: local enumeration, lateral
movement to other users or hosts, and privilege escalation to root or
administrator, ending with the final flag. Keep lateral movement and privilege
escalation distinct: moving sideways to another account is not the same as
moving up. Link to the privilege-escalation section in
docs/pentesting/penetration-testing.md for the general techniques.

## 6. Lessons

Real takeaways, not a hardening checklist. Focus on:

- Something that went wrong or cost time, and the specific habit or check to
  carry into the next box (for example, "I uploaded the shell before finding
  where it was served, so now I map the upload path first").
- A rabbit hole you went down, and the signal that would have let you drop it
  sooner.
- An insight about when and why to reach for a technique, so it is reusable
  (for example, "a password-protected zip in the web root is almost always
  meant to be cracked, not bypassed").
- Optional, only if it is a genuine insight: how hardening or monitoring would
  have caught this, tied back to the relevant docs/ topic.

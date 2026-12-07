# ctf/

Writeups of individual machines and challenges: Hack The Box, TryHackMe,
VulnHub, and standalone CTF boxes. These are personal notes made while learning,
not official solutions.

Where the `labs/` directory teaches a topic end to end, this directory is a log
of practice: one folder or file per machine, documenting the path from first
scan to final flag.

## How it is organized

Create one folder per machine (or a single markdown file for a short box):

```
ctf/
├── TEMPLATE.md              # copy this to start a new writeup
├── htb-<machine-name>/
│   ├── writeup.md
│   └── images/
└── thm-<room-name>/
    └── writeup.md
```

Start a new writeup by copying [`TEMPLATE.md`](TEMPLATE.md).

## A note on fairness and legality

- Only attack machines you are authorized to attack: your own lab, or a platform
  that explicitly invites it (HTB, TryHackMe, VulnHub, and similar).
- Respect platform rules. Many ask you not to publish flags or full walkthroughs
  for active/ranked machines. Keep those private until they retire.

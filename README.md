# cybersec-lab

A personal, growing collection of cybersecurity notes, hands-on labs, and
practice writeups. It started as a place to document what I was learning and has
become a space to keep learning, testing and practising across the field, from
how a packet crosses a network to how an attack looks inside a SIEM.

This is **not** a formal course or an authoritative guide. It is a set of
resources a curious reader can explore to broaden their understanding, and, where
there are labs, follow along and build the setups themselves. If something here
is useful to you, great; if something is wrong, it is mine to fix.

## How it is organized

Each topic is split in two: **theory** lives in `docs/`, **hands-on labs** live in
`labs/`. Keeping them separate means each stands on its own (its own context and
conclusion), and more labs can be added to a topic over time without bloating the
notes.

```
cybersec-lab/
├── docs/            # theory and notes, one folder per topic
├── labs/            # hands-on labs, one folder per topic (+ images)
├── ctf/             # writeups of individual machines/challenges
├── scripts/         # standalone scripts that support the labs
├── resources/       # curated links and reference material
└── README.md
```

## Topics

| Topic | Notes (`docs/`) | Lab (`labs/`) |
|-------|-----------------|---------------|
| Networking | [network-fundamentals](docs/networking/network-fundamentals.md) | [Building and capturing a routed network](labs/networking/routed-network-lab.md) |
| Operating systems | [servers-and-operating-systems](docs/operating-systems/servers-and-operating-systems.md) | [Building and hardening a Debian server](labs/operating-systems/debian-server-lab.md) |
| Vulnerability management | [vulnerability-management](docs/vulnerability-management/vulnerability-management.md) | *(planned)* |
| Penetration testing | [penetration-testing](docs/pentesting/penetration-testing.md) | [CTF walkthrough — recon to root](labs/pentesting/ctf-walkthrough-lab.md) |
| Defensive security | [defensive-security](docs/defensive/defensive-security.md) | [Detecting an attack with Wazuh](labs/defensive/wazuh-detection-lab.md) |

The topics build on each other: networking carries the traffic, servers host the
services, vulnerability management names and ranks their weaknesses, penetration
testing exploits them, and defensive security detects and responds. You can also
read any one on its own.

## How to use it

- **To learn a topic**, start with its notes in `docs/`, then do the matching lab in `labs/`.
- **To build a lab**, each lab lists what you need (usually a hypervisor and a VM or two) and walks through it step by step with screenshots.
- **To practise**, work a machine on a platform like Hack The Box or TryHackMe and keep your writeup in `ctf/` (there is a template to start from).

## A word on ethics and safety

Everything offensive here is meant for **isolated lab networks and machines you
own or are explicitly authorized to test**. Scanning, brute forcing or exploiting
systems you do not control is illegal in most places. Read any script before you
run it, and keep your practice where it belongs.

---

*Shared in the spirit of learning together. Corrections and ideas are welcome.*

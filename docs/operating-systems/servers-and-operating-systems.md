# Servers and Operating Systems

## Overview

Every service on a network is delivered by a server, and every server is only as safe as the operating system and configuration underneath it. These notes cover why organizations depend on servers, what threatens them, how Linux and its distributions are put together, and what hardening means.

This is the theory half of the operating-systems topic. The hands-on companion, where a minimal Debian server is built in a virtual machine, administered over SSH, given a web service, and then hardened, is the **Debian server lab** in `labs/operating-systems/`.

By the end you should be able to:

- Explain how a business depends on IT infrastructure and where servers and operating systems fit in.
- Describe the main types of malware and the phases of a cyberattack, and say where a defender can interrupt them.
- Justify the choice of Debian for a server using clear criteria, and explain what open source software means in practice.
- Explain attack surface, least privilege, services and listening ports, and remote administration with SSH.
- Explain what hardening is and how the CIS Benchmarks structure it.

---

## 1. Why servers and operating systems matter in cybersecurity

The networking topic followed a web request across the network until it reached a web server. We treated that server as a box that simply answers. Here we open the box. A server is a computer running an operating system, with services listening on ports, administered by people, and holding data the organization cannot afford to lose. Each one of those elements is a place where something can go wrong.

From an attacker's point of view, servers are high-value targets. One server often serves hundreds of clients, so compromising it is worth far more than compromising a single laptop. And the operating system is the layer that decides who can read a file, start a process or open a port. In practice, attackers rarely need a sophisticated exploit: a weak password, an outdated package or a service nobody remembers installing is usually enough.

The question behind this lab is: how do you build a server that does its job and still resists attack? To answer it we need to understand what the server is for, what threatens it, what we build it with, and how we reduce what can be attacked.

---

## 2. Concepts and technologies

### 2.1 From business to infrastructure

An organization exists to deliver value: sell a product, treat a patient, move money. Those are business processes, and today almost all of them run on information technology. When IT stops, the business stops.

What keeps it running is the information systems infrastructure: hardware, software, networks and data, plus the people and procedures that operate them. Infrastructure is built in layers, and each layer depends on the one below it.

| Layer | What it is | Examples |
|-------|-----------|----------|
| Users and procedures | The people and the rules they follow | Staff, administrators, backup routines |
| Applications and services | Software that delivers something useful | Website, database, mail service |
| Operating system | Software that manages the machine | Debian, Windows Server |
| Hardware | The physical machine | CPU, RAM, disks, power |
| Network | The links between machines | Switches, routers, cables |

When a layer fails, everything above it fails too. That is why troubleshooting and security analysis are done layer by layer, the same way the TCP/IP model did in the networking topic.

### 2.2 Client-server architecture

Client-server is the model behind almost everything on a network. A client sends a request, and a server processes it and returns a response. One server attends many clients at the same time.

"Client" and "server" describe roles, not hardware. The same machine can be a client in one conversation and a server in another. What makes a machine a server in practice is that it runs a service that waits for requests and is expected to be available all the time.

Because one server serves many clients, a single compromise multiplies. That concentration of risk is the reason servers deserve more protection than ordinary workstations.

### 2.3 The operating system

The operating system (OS) sits between the hardware and the applications. Its core jobs are managing processes and CPU time, memory, storage, devices and network, and users and permissions.

The part of the OS that talks directly to the hardware is the kernel. Around it sits everything else the user touches: the shell, the system utilities and the services. This distinction matters in section 2.5, because "Linux" and "Debian" are not the same thing.

A desktop OS optimizes for interaction: graphical interface, ease of use, multimedia. A server OS optimizes for staying up for months without supervision, being administered remotely, and running only what it needs. The security angle is direct: the OS is where access control is enforced. If an attacker takes control of the OS, particularly an administrator account, every protection built on top of it stops meaning anything.

### 2.4 Open source software

Open source software is software whose source code is publicly available, and which anyone may use, study, modify and redistribute under the terms of its license.

| | Proprietary | Open source |
|---|-------------|-------------|
| Source code | Closed | Open and auditable |
| License cost | Usually paid | Usually free |
| Vendor dependence | High | Low |
| Who fixes bugs | The vendor | The community and anyone who contributes |

Open source does not mean "automatically secure." Open code can be reviewed by many people, but only if someone actually does it. The Heartbleed bug sat unnoticed in OpenSSL for about two years. The real advantage is that anyone can inspect the code, and fixes tend to arrive quickly once a flaw is found. Applying those fixes is still the administrator's job.

### 2.5 Linux, Debian and choosing a distribution

Linux is a kernel, created by Linus Torvalds in 1991. By itself, a kernel is not something you can install and use. A distribution (distro) packages the Linux kernel with system utilities, a package manager, a default configuration and a set of software, producing a complete operating system.

Debian is one of the oldest distributions, maintained by a community project since 1993. It has a reputation for stability and for a careful release process, which is why it is widely used on servers. Debian publishes three branches:

| Branch | Purpose |
|--------|---------|
| Stable | The released version. Packages are older but thoroughly tested. This is what servers should run. |
| Testing | Packages being prepared for the next stable release. |
| Unstable (sid) | Where new versions arrive first. Expect breakage. |

With hundreds of distributions to choose from, the decision should follow criteria, not fashion. DistroWatch (distrowatch.com) is a site that lists and tracks distributions and their versions. Useful criteria are the intended purpose, the release and support lifecycle, the size of the community, and the resources the machine has available.

### 2.6 Malware

Malware is software designed to harm, spy on or take control of a system without the owner's consent.

| Type | What it does | How it typically spreads |
|------|-------------|--------------------------|
| Virus | Attaches itself to legitimate files and runs when they run | Infected files, removable media |
| Worm | Copies itself across the network without user action | Unpatched network services |
| Trojan | Pretends to be something useful while doing something else | Fake installers, cracked software |
| Ransomware | Encrypts data and demands payment for the key | Phishing email, exposed services |
| Spyware | Quietly collects information (credentials, activity) | Bundled software, malicious downloads |

On a workstation, malware usually arrives through a user's click. On a server, nobody is browsing the web or opening attachments, so it mostly arrives through exposed services, outdated software and stolen or guessed passwords. That is why server security depends so heavily on what is installed, what is listening, and how current it is.

### 2.7 Anatomy of a cyberattack

An attack follows phases, and that is good news for defenders: if you know the phases, you can put a defense in each of them.

| Phase | What the attacker does | Defender's question |
|-------|-----------------------|---------------------|
| Reconnaissance | Collects information: IP ranges, open ports, software versions | What does the outside world see of us? |
| Intrusion | Gets a first foothold: stolen password, phishing, exposed service | Which doors are open, and who guards them? |
| Exploitation | Abuses a vulnerability or misconfiguration to gain control | Is everything patched and correctly configured? |
| Persistence | Stays in, creates accounts, moves to other machines | Would we notice a new account or unusual traffic? |
| Impact | Steals, encrypts or destroys data | Can we recover? |

Frameworks such as the Lockheed Martin Cyber Kill Chain and MITRE ATT&CK break this down into finer steps, but the logic is the same: an attack stopped early costs far less than one that reaches the last phase.

### 2.8 Cybersecurity as a continuous process

Security is not a product you buy and install. It is a continuous process involving people, procedures and technology. There is no total security, only risk management.

| Activity | Goal | How it shows up in this lab |
|----------|------|-----------------------------|
| Prevent | Make attacks harder | Minimal installation, updates, secure configuration |
| Detect | Notice when something is wrong | Checking which ports are listening, reading logs |
| Respond | Contain and fix an incident | Response plans (discussed, not practiced here) |
| Recover | Return to normal operation | Backups, and snapshots of the virtual machine |

Three principles run through everything that follows:

- CIA triad: confidentiality (only authorized people read the data), integrity (data is not altered without authorization) and availability (the service works when needed).
- Least privilege: every user and process gets only the access it needs, nothing more.
- Defense in depth: several independent layers of protection, so that one failure does not mean total compromise.

### 2.9 Virtualization

Virtualization lets one physical computer run several virtual machines (VMs), each behaving like a separate computer with its own operating system. The physical machine is the host, the VMs are guests, and the software that creates and manages them is the hypervisor.

Hypervisors come in two types. Type 1 (bare-metal) hypervisors run directly on the hardware and are what data centers use (VMware ESXi, Microsoft Hyper-V, KVM). Type 2 (hosted) hypervisors run as an application on top of a normal OS (VirtualBox). KVM, the one used in this lab, is technically a Type 1 hypervisor built into the Linux kernel, managed through libvirt and tools such as virt-manager.

For learning, the benefits are practical: guests are isolated from the host, so a mistake does not damage the real computer. If you break a VM, you delete it and create another, or return to a snapshot (a saved state of the VM).

The virtual network adapter of a VM can work in different modes:

| Mode | VM reaches the outside | Other devices reach the VM | Typical use |
|------|-----------------------|---------------------------|-------------|
| NAT | Yes | No (unless ports are forwarded) | Browsing and updates from an isolated VM |
| Bridged | Yes | Yes | Server that other devices must reach |
| Host-only | No | Only the host | Private tests between host and VM |

In a NAT network such as the default libvirt network (`192.168.122.0/24`), the VM can reach the outside through the host, and other VMs on the same network can reach it. That is what we use in this lab.

### 2.10 Attack surface and minimal installation

The attack surface is the sum of all the points where an attacker could try to get in: installed software, running services, open ports, user accounts. Every package you install is code that may contain a vulnerability and code you have to keep updated. The simplest and most effective way to protect a server is to reduce this surface from the start.

This is why a server is installed without a graphical environment. Nobody needs a desktop to serve a web page, and a desktop brings hundreds of extra packages. A server without one is lighter, faster, and has fewer components to attack. The price is that all administration happens through the command line.

### 2.11 Users, root and least privilege

Linux separates users sharply. At the top is root, the superuser, with unrestricted access to the whole system. Root can read any file, stop any process and delete anything, including the system itself. There is no recycle bin and no confirmation.

That is why the principle of least privilege matters here:

- Use a normal account for daily work, where mistakes are contained.
- Elevate to root only for a specific task that requires it, and leave as soon as it is done.
- Never expose root directly to the network.

The shell prompt tells you which one you are using: `$` for a normal user, `#` for root. Treat the `#` as a warning sign.

There are two common ways to elevate privileges: `su -` opens a full session as root (and asks for root's password), while `sudo` runs a single command with elevated rights (and asks for your own password). The hyphen in `su -` matters because it loads root's own environment. On Debian, `sudo` is only configured by default if you leave the root password empty during installation; if you set one, you start with `su -`.

### 2.12 Remote administration with SSH

A server in a data center, or in a VM without a screen, is administered remotely. SSH (Secure Shell) is the standard tool for this. An SSH server (`sshd`) listens on port 22/TCP, and an SSH client connects to it and gets a remote command line.

All traffic inside an SSH session is encrypted. This is the opposite of Telnet, the older tool SSH replaced, which sent everything (passwords included) in plaintext over port 23.

SSH is the most frequent target of automated attacks. Any server with port 22 exposed to the internet will see constant login attempts within minutes. Strong passwords, no direct root login, and key-based authentication are the first defenses.

### 2.13 Packages and repositories

On Linux, software is installed through a package manager. On Debian and its derivatives this is APT, which works on top of `dpkg`. APT downloads packages from repositories defined in `/etc/apt/sources.list`.

Official repositories sign their packages cryptographically, and APT verifies the signature before installing. Installing software only from official sources is a first line of defense. Adding unknown repositories hands control of your server to someone you have no reason to trust. This is a supply chain risk.

Two operations are often confused:

- `apt update` refreshes the list of available packages. It installs nothing.
- `apt upgrade` installs the newer versions of the packages already on the system.

Regular updates matter because most successful attacks exploit vulnerabilities that are already known and already fixed. Public vulnerabilities receive a CVE identifier (Common Vulnerabilities and Exposures), and the Debian security team publishes fixes for supported releases.

### 2.14 Services, ports and listening sockets

A service is a program that runs in the background waiting for requests, usually called a daemon on Linux. For a client to reach it, it listens on a port. On modern Debian, daemons are managed by `systemd`.

Every listening port is a possible entry point. An administrator regularly lists which ports are open and which process owns each one. If a port appears that nobody recognizes, that is a reason to investigate. The classic tool for this is `netstat` (from the `net-tools` package); its modern replacement is `ss`.

The server in this lab runs two services:

| Service | Daemon | Protocol and port | Role |
|---------|--------|-------------------|------|
| SSH | `sshd` | TCP 22 | Remote administration |
| Web (Apache) | `apache2` | TCP 80 | Delivers web pages over HTTP |

Apache is one of the oldest and most widely used web servers. On Debian it is installed from the `apache2` package, starts automatically, and serves a default page from `/var/www/html`. Every service added is a new entry on the attack surface. It should be there because the server's role requires it, and it should be kept up to date.

### 2.15 Hardening and the CIS Benchmarks

Hardening is the process of reducing a system's attack surface and tightening its configuration beyond the defaults. Default installations favor convenience and compatibility. Hardening shifts the balance toward security.

The CIS Benchmarks, published by the Center for Internet Security, are configuration guides developed by a community of experts for a wide range of operating systems and software, including Debian. They define two profiles: Level 1, practical measures with little impact on functionality, and Level 2, for environments that need stronger security and can accept some loss of functionality.

| Area | Example measure | Why it matters |
|------|----------------|----------------|
| Software | Remove packages and services nobody needs | Fewer vulnerabilities to exploit |
| Access | No root login over SSH, strong passwords | Stops the easiest intrusions |
| Network | Firewall allowing only required ports | Closes doors that are not needed |
| Updates | Regular patching from official repositories | Fixes known vulnerabilities |
| Monitoring | Review of logs and listening ports | Detects what prevention missed |

Hardening is not a one-time task. New software, new vulnerabilities and new requirements keep changing the picture, so hardening is a routine, not an event.

---

## Wrapping up

A server is not just hardware: it is an operating system managing users and permissions, a set of services listening on ports, and data the organization depends on, all administered by people. Each of those is a place something can go wrong, and most real compromises come not from exotic exploits but from a weak password, an unpatched package, or a service nobody remembered was running.

The defensive ideas run in one direction: understand what the server is for, install only what that role needs (minimal attack surface), work with least privilege, keep software patched from trusted repositories, administer it safely over SSH, and then harden what the defaults left loose, using the CIS Benchmarks as a guide. Security here is a continuous process (prevent, detect, respond, recover), not a product you install once.

The **Debian server lab** (`labs/operating-systems/`) puts this to work: it builds a minimal Debian server in a VM, reaches it over SSH, serves a page with Apache, scans it to see what it leaks, and then hardens it step by step, verifying each change. The weaknesses this topic teaches you to close are the same ones the penetration-testing topic later teaches you to find.


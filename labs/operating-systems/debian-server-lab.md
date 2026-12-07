# Lab: Building and Hardening a Debian Server

## Overview

This lab builds a minimal Debian server in a virtual machine, administers it remotely over SSH, runs a web service on it, scans it to see what it exposes, and then hardens it, verifying each change. It is the hands-on companion to the servers-and-operating-systems notes in `docs/operating-systems/`.

*Section numbers in parentheses (for example, "section 2.10") refer to that companion notes file in `docs/operating-systems/`.*

By the end you will have a working, hardened Debian server and a clear before/after view of its attack surface.

---

## 1. Lab environment

### 1.1 What we are building

The lab builds a single server: a Debian virtual machine named `srv`, installed without a graphical interface, connected to the virtual network in NAT mode, and administered remotely from another VM. Later phases turn it into a working server (remote access, packages, web service) and then harden it.

| Parameter | Value |
|-----------|-------|
| Machine name | `srv` |
| Domain | `example.local` |
| FQDN | `srv.example.local` |
| Operating system | Debian stable, 64-bit |
| Memory | 1024 MB |
| CPU | 1 (2 if the host can spare them) |
| Disk | 10 GB, dynamically allocated |
| Network adapter | NAT (default libvirt network) |
| Graphical interface | None |
| Software selection | SSH server and standard system utilities |
| Accounts | `root` and one normal user (`sysadmin`) |
| IP address | `192.168.122.131` |

### 1.2 What the host needs

- A hypervisor installed (virt-manager/KVM, VirtualBox or VMware Workstation).
- The Debian netinst ISO from the official site, `debian.org`. This small image downloads the rest of the system during installation, so the host needs internet access.
- About 2 GB of free RAM and 10 GB of free disk space.
- Hardware virtualization (Intel VT-x or AMD-V) enabled in the BIOS/UEFI. If the VM refuses to start with a 64-bit system, this is almost always the cause.

---

## 2. Lab walkthrough

### Phase 1: Installing the Debian server

The Debian installer is a guided process. This section records the decisions that matter for a server and the reason behind each one.

#### 1.1 Creating the virtual machine

In your hypervisor (virt-manager, VirtualBox, or similar), create a new VM with the following settings:

| Setting | Value | Why |
|---------|-------|-----|
| Name | `srv` | A clear, short name for the machine. |
| ISO image | The Debian netinst ISO | This is the installation medium. |
| Type | Linux / Debian (64-bit) | Enables the right defaults. |
| Memory | 1024 MB | Enough for a server without a graphical interface. |
| Processors | 1 (or 2) | A text-only server needs very little CPU. |
| Disk | 10 GB, dynamically allocated | The file grows only as data is written. |

#### 1.2 Network configuration

The VM's network adapter should be connected to a network that allows communication with other VMs. In this lab we use the default libvirt NAT network (`192.168.122.0/24`), which lets VMs reach the internet and communicate with each other.

#### 1.3 Installer decisions

| Installer prompt | What to choose | Why |
|------------------|----------------|-----|
| Language | English | Error messages and documentation are easiest to search in English. |
| Location | Your country | Sets the time zone and the nearest package mirror. |
| Keyboard layout | The layout you are actually using | The installer uses it to read your passwords. Wrong layout means a different password than you think. |
| Hostname | `srv` | The machine's own name. |
| Domain name | `example.local` | Together with the hostname forms the FQDN `srv.example.local`. |
| Root password | A strong password | Enables the root account. |
| New user | Full name, username `sysadmin`, strong password | The normal account for daily use. |
| Partitioning | Guided, entire disk, all files in one partition | Fine for a lab. Production servers usually separate some directories. |
| Package mirror | Your country, `deb.debian.org` | The official repository (section 2.13). |
| Software selection | Only SSH server and standard system utilities | Minimal installation (section 2.10). |
| GRUB boot loader | Yes, on the VM's disk | Without it the system will not boot. |

On the software selection screen, leave every desktop environment unchecked. Leave "web server" unchecked as well, because we install Apache by hand in a later phase. Keep only SSH server and standard system utilities. This gives us a smaller attack surface, lower resource usage, and a realistic server environment managed entirely through the command line.

When the installer finishes, it asks to reboot. If the VM returns to the installer menu instead of starting Debian, remove the ISO from the VM's storage settings and restart.

#### 1.4 First boot and verification

At the login prompt, log in with the normal user (`sysadmin`), not root. The prompt should end in `$`, and the screen is text only. Confirm the FQDN:

```
sysadmin@srv:~$ hostname -f
srv.example.local
sysadmin@srv:~$ whoami
sysadmin
```

![Verifying hostname and user after first boot](images/srv-verification.png)

### Phase 2: Remote access over SSH

From this point on, we stop using the hypervisor console and work from another machine. This is how real servers are administered: you never sit at the machine itself.

In this lab, the SSH client is a CentOS VM on the same virtual network. From it, connect to the Debian server:

```
ssh sysadmin@192.168.122.131
```

The first time you connect, SSH shows the server's key fingerprint and asks you to confirm:

```
The authenticity of host '192.168.122.131 (192.168.122.131)' can't be established.
ED25519 key fingerprint is SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Type `yes`. SSH saves the fingerprint in `~/.ssh/known_hosts`. If the fingerprint ever changes without explanation (you did not reinstall the server, for example), SSH will refuse to connect and warn you. That warning means either the server was reinstalled or someone is intercepting the connection. Do not ignore it.

Once connected, you should see the `sysadmin@srv:~$` prompt. Everything between your terminal and the server is now encrypted inside the SSH tunnel.

![SSH connection from a CentOS VM to the Debian server](images/ssh-connection.png)

### Phase 3: Privileges and package sources

#### 3.1 Elevating to root

The normal account cannot install software or edit system files. We need root for the next steps.

```
sysadmin@srv:~$ su - root
Password:
root@srv:~#
```

The prompt changes from `$` to `#`. The hyphen in `su -` loads root's full environment (PATH, home directory). Without it you get root privileges but keep the normal user's environment, which can cause confusing errors.

#### 3.2 Configuring package repositories

Check what repositories the installer set up:

```
root@srv:~# cat /etc/apt/sources.list
```

For a server that needs all available packages, the line should include `contrib`, `non-free` and `non-free-firmware`. If any are missing, edit the file:

```
root@srv:~# nano /etc/apt/sources.list
```

A complete entry for Debian stable (trixie at the time of writing) looks like:

```
deb https://deb.debian.org/debian/ trixie main contrib non-free non-free-firmware
deb https://deb.debian.org/debian-security/ trixie-security main contrib non-free non-free-firmware
deb https://deb.debian.org/debian/ trixie-updates main contrib non-free non-free-firmware
```

Save and update the package index:

```
root@srv:~# apt update
```

#### 3.3 Installing sudo

Installing `sudo` is standard practice. It lets the normal user run individual commands as root without opening a full root session, and it logs every elevated command, which matters for auditing.

```
root@srv:~# apt install sudo
root@srv:~# adduser sysadmin sudo
```

Log out of the root session and out of SSH, then reconnect:

```
root@srv:~# exit
sysadmin@srv:~$ exit
```

```
ssh sysadmin@192.168.122.131
```

After reconnecting, verify that sudo works:

```
sysadmin@srv:~$ sudo whoami
root
```

The group change only takes effect in new sessions, which is why we logged out and back in. From here on, we use `sudo` because it is more granular: one command at a time, with a log of what was run.

#### 3.4 Applying pending updates

Before installing anything new, bring the base system up to date:

```
sysadmin@srv:~$ sudo apt update
sysadmin@srv:~$ sudo apt upgrade
```

This pulls in security fixes published since the installation ISO was built. On a server, these updates should be routine.

### Phase 4: Baseline check

Before installing any services, record what the server already exposes. This is your baseline. Anything that appears later and is not something you installed should raise a question.

```
sysadmin@srv:~$ sudo ss -ltnup
```

`ss` replaces the older `netstat` (which needs the `net-tools` package). The flags: `-l` listening, `-t` TCP, `-n` numeric, `-u` UDP, `-p` show process.

On a minimal Debian with only SSH, you should see `sshd` on port 22 and possibly `systemd-resolve` on port 53 (loopback only, for local DNS stub resolution). Nothing else. That is the minimal attack surface from section 2.10.

### Phase 5: Apache web server

#### 5.1 Installation

```
sysadmin@srv:~$ sudo apt install apache2
```

APT installs the package and its dependencies, creates the configuration under `/etc/apache2/`, drops a default page in `/var/www/html/`, and starts the service automatically.

Verify it is running:

```
sysadmin@srv:~$ sudo systemctl status apache2
```

Look for `active (running)`. Check that port 80 appeared:

```
sysadmin@srv:~$ sudo ss -ltnp | grep :80
```

You should see `apache2` listening on `0.0.0.0:80`, which means it accepts connections from any interface. Compare this with the baseline from Phase 4: port 80 is new, and you know exactly why.

#### 5.2 Replacing the default page

The default page is fine for testing, but let us replace it with something we recognize.

```
sysadmin@srv:~$ cd /var/www/html/
sysadmin@srv:/var/www/html$ sudo cp index.html index.html.bak
sysadmin@srv:/var/www/html$ sudo nano index.html
```

Replace the contents with:

```html
<html>
<body>
    <h1> Hello World </h1>
    <h3> srv - sysadmin! </h3>
    <p> Apache is running on Debian </p>
</body>
</html>
```

![Editing the custom index.html in nano](images/apache-custom-page-nano.png)

Save the file. No need to restart Apache; it reads the file on each request.

#### 5.3 Testing from the network

From the CentOS VM, test with curl:

```
curl http://192.168.122.131
```

You should see the HTML you just wrote. This confirms that the network adapter, Apache, and the custom page are all working.

![Testing the custom page with curl from the CentOS VM](images/apache-curl-test.png)

### Phase 6: Nikto scanning and information disclosure

Nikto is an open source web server scanner. It checks for common misconfigurations, outdated software versions, default files that should have been removed, and known issues. It is not an exploit tool; it tells you what an attacker would notice about your server from the outside.

Run Nikto only against servers you own or have explicit permission to test. Scanning someone else's server without authorization is illegal in most jurisdictions.

#### 6.1 Installation and first scan

```
sysadmin@srv:~$ sudo apt install nikto
```

Scan the local web server:

```
sysadmin@srv:~$ nikto -h http://localhost
```

On a fresh Apache install, expect findings like:

- The `Server` header revealing the Apache version and the OS ("Apache/2.4.68 (Debian)").
- Missing security headers (X-Frame-Options, X-Content-Type-Options).
- The ETag header leaking inode information (OSVDB-561).

These are not critical vulnerabilities, but they are information an attacker can use. The version number, for instance, tells an attacker exactly which CVEs to try.

![First Nikto scan showing Apache version disclosure and missing headers](images/nikto-first-scan.png)

#### 6.2 Reducing information disclosure

The most immediate fix is to stop Apache from advertising its version. Edit the security configuration:

```
sysadmin@srv:~$ sudo nano /etc/apache2/conf-enabled/security.conf
```

Find and set these two directives:

```
ServerTokens Prod
ServerSignature Off
```

`ServerTokens Prod` changes the `Server` header from `Apache/2.4.68 (Debian)` to just `Apache`. `ServerSignature Off` removes the version line from error pages.

Restart Apache and verify:

```
sysadmin@srv:~$ sudo systemctl restart apache2
sysadmin@srv:~$ curl -sI http://localhost | grep Server
Server: Apache
```

![Verifying the Server header after hardening](images/server-header-check.png)

The header now shows only the product name, no version. Run Nikto again and compare the output:

```
sysadmin@srv:~$ nikto -h http://localhost
```

The version disclosure finding should be gone. The server now reports `Server: Apache` instead of the full version string.

![Second Nikto scan after ServerTokens hardening](images/nikto-after-hardening.png)

### Phase 7: Hardening

The server is functional. It has SSH and Apache running, both reachable from the network. Now we go back through it and tighten what the defaults left loose. This follows section 2.15 and the CIS Benchmarks methodology: each change has a reason, and we verify it after applying it.

#### 7.1 Take a snapshot first

Before making changes, take a snapshot of the VM in your hypervisor. Name it something like "before-hardening." If anything in this phase breaks the server, you can restore to this point in seconds. This is the "recover" step from the security cycle in section 2.8.

#### 7.2 SSH hardening

SSH is the front door. Every server with port 22 exposed sees automated login attempts within minutes. We lock it down.

Edit the SSH daemon configuration:

```
sysadmin@srv:~$ sudo nano /etc/ssh/sshd_config
```

Find and set these directives:

```
PermitRootLogin no
MaxAuthTries 3
LoginGraceTime 60
PasswordAuthentication yes
```

- `PermitRootLogin no` blocks direct root login over SSH. An attacker who guesses the root password gets full access immediately. With this set, they need to know both a regular username and its password, then still need to elevate.
- `MaxAuthTries 3` disconnects after three failed password attempts per session.
- `LoginGraceTime 60` gives 60 seconds to complete authentication before the server drops the connection.

Restart SSH and test from a second terminal before closing the current one:

```
sysadmin@srv:~$ sudo systemctl restart sshd
```

Open a new terminal on the CentOS VM and connect again. If it works, the configuration is correct.

#### 7.3 SSH key-based authentication (optional)

Passwords can be guessed. SSH keys cannot be brute-forced in any practical sense.

On the client machine (CentOS VM), generate a key pair:

```
ssh-keygen -t ed25519 -C "sysadmin@lab"
```

Accept the default path. Set a passphrase for the key (this protects the private key if the client machine is compromised).

Copy the public key to the server:

```
ssh-copy-id sysadmin@192.168.122.131
```

Test by connecting again. SSH should log you in without asking for the server password (it may ask for the key passphrase if you set one).

Once keys work, you can optionally disable password authentication entirely by setting `PasswordAuthentication no` in `/etc/ssh/sshd_config` and restarting `sshd`. This is the single most effective measure against SSH brute-force attacks. Do not do this until you have confirmed that key login works, or you will lock yourself out.

#### 7.4 Firewall with ufw

A firewall controls which ports accept connections from the network. Even if a service is listening, the firewall can block access to it from outside.

`ufw` (Uncomplicated Firewall) is a frontend for `iptables`/`nftables` that makes basic rules simple:

```
sysadmin@srv:~$ sudo apt install ufw
```

Define the rules before enabling. The order matters: if you enable the firewall before allowing SSH, you lose your connection.

```
sysadmin@srv:~$ sudo ufw default deny incoming
sysadmin@srv:~$ sudo ufw default allow outgoing
sysadmin@srv:~$ sudo ufw allow 22/tcp comment 'SSH'
sysadmin@srv:~$ sudo ufw allow 80/tcp comment 'DNS'
```

Enable the firewall:

```
sysadmin@srv:~$ sudo ufw enable
```

Check the status:

```
sysadmin@srv:~$ sudo ufw status verbose
```

The default policy is now: block everything incoming except SSH (22/tcp) and HTTP (80/tcp). Outgoing traffic is allowed so the server can fetch updates and reach the internet.

![ufw status showing allowed ports](images/ufw-status.png)

If you add more services later, you need to open their ports. If you remove a service, close the port. The firewall should match what the server actually runs, nothing more.

#### 7.5 Automatic security updates

Keeping the system updated is the most effective defense against known vulnerabilities (section 2.13). `unattended-upgrades` automates this for security patches:

```
sysadmin@srv:~$ sudo apt install unattended-upgrades
sysadmin@srv:~$ sudo dpkg-reconfigure -plow unattended-upgrades
```

Select "Yes" when asked. The system will now download and install security updates daily without intervention.

Verify the configuration:

```
sysadmin@srv:~$ cat /etc/apt/apt.conf.d/20auto-upgrades
```

You should see:

```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

This does not cover major version upgrades or non-security updates, which still need manual attention. But it closes the most common gap: a server sitting for months with a known, patched vulnerability because nobody ran `apt upgrade`.

#### 7.6 Verifying the hardened state

After all the changes, verify the server's current posture:

```
sysadmin@srv:~$ sudo ss -ltnup
```

Compare with the baseline from Phase 4. You should see SSH (22) and Apache (80).

```
sysadmin@srv:~$ sudo ufw status
```

The firewall should allow only those ports.

```
sysadmin@srv:~$ sudo sshd -T | grep -E 'permitrootlogin|maxauthtries|passwordauthentication'
```

This dumps the active SSH configuration. Confirm the values match what you set.

Run Nikto one more time:

```
sysadmin@srv:~$ nikto -h http://localhost
```

Compare with the Phase 6 scan. The version disclosure findings should be resolved.

---

## 3. Troubleshooting checklist

If something fails, work through these checks in order. A failure at a lower level breaks everything above it.

| Check | Command | What it confirms |
|-------|---------|------------------|
| Network connectivity | `ping 8.8.8.8` | The server can reach the internet |
| DNS resolution | `nslookup google.com` | The server can resolve names |
| SSH service | `sudo systemctl status sshd` | SSH is running |
| SSH from client | `ssh sysadmin@192.168.122.131` | SSH is reachable from the network |
| Apache service | `sudo systemctl status apache2` | Apache is running |
| Apache from client | `curl http://192.168.122.131` | Apache is reachable from the network |
| Firewall | `sudo ufw status` | Only expected ports are open |
| Listening ports | `sudo ss -ltnup` | Only expected services are listening |
| Config syntax | `sudo apache2ctl configtest` | Configuration files are valid |

---

## Conclusion

Starting from a minimal Debian install, this lab produced a real server: reachable over SSH, serving a custom page with Apache, with a recorded baseline of exactly which ports it exposes. Then it went back through and tightened what the defaults left loose, blocking root login over SSH, optionally moving to key-based authentication, closing every port except the two the server actually needs with a firewall, automating security updates, and cutting the information Apache leaks about itself, with a before/after Nikto scan to prove the change.

The throughline is attack surface: every package, service, port and account is something an attacker can try, so the safest server is the one running the least it can while still doing its job, kept patched and verified. That is the defender's half of the story.

The **penetration-testing topic** is the attacker's half: it takes a server much like this one and shows how an exposed service, a reused password, or a misconfiguration becomes a full compromise, which is exactly what the hardening here is meant to prevent. To extend this lab, try adding `fail2ban` to block repeated SSH failures, enabling an audit daemon to log privileged actions, or running a CIS Benchmark assessment tool and working through its findings.

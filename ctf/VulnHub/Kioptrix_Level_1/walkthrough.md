# Kioptrix Level 1 — VulnHub

| Field | Value |
|-------|-------|
| Platform | VulnHub |
| Difficulty | Easy |
| OS | Linux (Red Hat) |
| Target IP | 192.168.56.173 |
| Date | 2026-12-11 |
| Tags | Samba, Buffer overflow, Metasploit, Bind shell, Password cracking |

## Summary

Kioptrix Level 1 is an old Red Hat box running badly outdated services: OpenSSH 2.9p2, Apache 1.3.20 with mod_ssl 2.8.4, and Samba 2.2.x. After mapping the host and enumerating those services, the way in was the Samba `trans2open` buffer overflow. The exploit landed on the first try but the staged payloads kept dying, so I switched to a simple inline bind shell, which returned a stable **root** shell directly, with no separate privilege escalation needed. From there I dumped `/etc/shadow`, ran John against the hashes, and, since I already had root, reset a user's password and logged in as that user to confirm the access.

This was a graybox exercise: I already knew the network the target sat on, so recon started from host discovery rather than OSINT.

## Setup

First I downloaded the machine and imported it into the virtualizer. The one configuration note that matters: set the disk bus to IDE, or the VM will not boot far enough to reach the login prompt. The boot banner states the objective plainly, "Acquire 'root' access to this machine."

![The Kioptrix Level 1 boot banner and login prompt](images/01-kioptrix-login.png)

The first real problem was networking. With KVM's default NAT network and the default NIC model, Kioptrix never pulled a DHCP address, and with no access to the box yet there was no way to diagnose it from inside. The fix was to build a dedicated isolated virtual network (named `ctf-lab`), put both the Kali attacker and the Kioptrix target on it, and switch the target to the older `rtl8139` NIC model, which this old kernel is happy with. After some hours of fighting it, the target finally came up on the network and I could start.

![The target's virtual NIC set to rtl8139 on the isolated ctf-lab network](images/02-nic-config-rtl8139.png)

## 1. Reconnaissance

I knew the network but not the target's address yet, so the first step was host discovery with Nmap.

```bash
nmap -sn 192.168.56.0/24
```

The `-sn` flag runs a ping sweep only: no port scan, no name resolution, just "which hosts are alive." Three hosts answered: the gateway (`.1`), my Kali box (`.10`), and the target at **192.168.56.173**.

![Ping sweep showing three live hosts, the target at .173](images/03-nmap-ping-sweep.png)

A quick ping confirmed it was up and responding (TTL 255, a Linux/Unix hint).

![The target replies to ping](images/04-ping-target.png)

With the address confirmed, I ran a fast TCP scan of the common ports and saved the output.

```bash
nmap -F 192.168.56.173 -oN portscan.txt
```

Six ports came back open: 22 (ssh), 80 (http), 111 (rpcbind), 139 (netbios-ssn), 443 (https) and 32768.

![Fast TCP scan: 22, 80, 111, 139, 443 and 32768 open](images/05-nmap-fast-tcp.png)

UDP is easy to ignore and often the way in, so I scanned it too.

```bash
nmap -F -sU 192.168.56.173 -oN udp_portscan.txt
```

![UDP scan: 111, 137, 138 and 32768](images/06-nmap-udp.png)

## 2. Enumeration

With the host mapped, enumeration digs for detail: the full port list, the operating system, and the exact service versions. I ran a full TCP scan across all ports with OS and version detection.

```bash
nmap -T3 -p- -A 192.168.56.173 -oN full_scan.txt
```

`-T3` keeps the timing moderate, which is fine on a small directly-connected network. `-p-` scans all 65,535 TCP ports, and `-A` turns on OS, version detection, default scripts and traceroute. This is where the box opened up: **OpenSSH 2.9p2 (protocol 1.99**, with SSHv1 still supported), **Apache httpd 1.3.20 (Unix) (Red-Hat/Linux) mod_ssl/2.8.4 OpenSSL/0.9.6b**, a page titled "Test Page for the Apache Web Server on Red Hat Linux", `rpcbind` on 111, and **Samba smbd on 139 (workgroup MYGROUP)**.

![Full TCP scan with service and OS detection](images/07-nmap-full-tcp.png)

As an alternative to Nmap I also used Metasploit for scanning. Starting the console (v6.4.135):

```bash
msfconsole
```

![msfconsole starting up](images/08-msfconsole.png)

Metasploit is built around modules: exploits, auxiliary, payloads, post, encoders and evasion. The `auxiliary` modules are for scanning and enumeration, not for gaining access. I used the TCP port scanner, set the target, raised the thread count, and limited the range for speed.

```
use auxiliary/scanner/portscan/tcp
set RHOSTS 192.168.56.173
set THREADS 100
set PORTS 22-1000
run
```

![Setting the auxiliary port scanner options](images/09-msf-portscan-options.png)

![The scanner confirms 22, 80, 111, 139 and 443 open](images/10-msf-portscan-run.png)

Of the open services, Samba on 139 looked the most promising, so I listed the shares.

```bash
smbclient -L //192.168.56.173/
```

Anonymous login succeeded, exposing two shares, `IPC$` and `ADMIN$` (both IPC type), on server **KIOPTRIX** in workgroup **MYGROUP**.

![smbclient lists the IPC$ and ADMIN$ shares after an anonymous login](images/11-smbclient-shares.png)

Anonymous login is enough to list shares, but not to open the administrative ones. Trying to connect to `ADMIN$` failed with `NT_STATUS_WRONG_PASSWORD`, since it needs real credentials.

```bash
smbclient //192.168.56.173/ADMIN$
```

![Connecting to ADMIN$ fails with NT_STATUS_WRONG_PASSWORD](images/12-smb-admin-denied.png)

The bigger problem was that nothing so far named the exact Samba version, so I went back to Metasploit for a more precise check.

```
use auxiliary/scanner/smb/smb_version
set RHOSTS 192.168.56.173
run
```

![The smb_version module configured](images/13-msf-smb-version-options.png)

It confirmed the host is Unix and that SMB signing is not required, but left the version blank.

![smb_version: Unix, signing not required, no exact version](images/14-msf-smb-version-run.png)

Nmap with `-sV` focused on the SMB ports did not pin the version either (445 came back closed).

```bash
nmap -sV -p 139,445 192.168.56.173
```

![Nmap -sV on the SMB ports, still no exact version](images/15-nmap-sv-smb.png)

The exact Samba version would not reveal itself, but NetBIOS/SMB1 on port 139 points to a very old build, somewhere around Samba 2.2.x, which is enough to start searching for version-specific exploits.

Next I looked at the web ports, 80 and 443. The first thing to do is simply open the page in a browser.

![The default Apache test page, served over plain HTTP](images/16-apache-test-page.png)

This is already a finding: the default Apache "Test Page" was never removed. It confirms the server is Red Hat Linux and even leaks internal paths (`/etc/httpd/conf/httpd.conf`, `/home/httpd`, `/var/www`). I enumerated the stack with whatweb.

```bash
whatweb -v http://192.168.56.173
```

![whatweb confirms Apache 1.3.20, mod_ssl 2.8.4, OpenSSL 0.9.6b](images/17-whatweb.png)

Then nikto, for a deeper look.

```bash
nikto -h http://192.168.56.173
```

Nikto (v2.6.0) flagged the outdated OpenSSL, Apache and mod_ssl, an ETag inode leak (CVE-2003-1418), the risky `TRACE` method (open to Cross-Site Tracing), and, importantly, that **mod_ssl 2.8.4 and lower are vulnerable to a remote buffer overflow that may allow a remote shell**. It also pointed at `/usage/` (Webalizer).

![nikto findings, including the mod_ssl remote buffer overflow](images/18-nikto.png)

Finally I brute forced for directories with wfuzz.

```bash
wfuzz -u http://192.168.56.173/FUZZ -w /usr/share/wordlists/wfuzz/general/common.txt --hc 404
```

Three directories returned 301: `/manual`, `/mrtg` and `/usage`.

![wfuzz finds /manual, /mrtg and /usage](images/19-wfuzz-dirs.png)

Opening `/usage/` showed a Webalizer report, "Usage Statistics for kioptrix.level1", which also leaks the host's internal name.

![The Webalizer usage page, leaking the hostname kioptrix.level1](images/20-usage-webalizer.png)

## 3. Vulnerability assessment

With the services and rough versions in hand, I researched known exploits for each, mostly on Exploit-DB.

Searching for the SSH service turned up the OpenSSH 2.x/3.x Kerberos 4 TGT/AFS token buffer overflow (EDB-ID 21402, CVE-2002-0575). The description notes it needs valid credentials on 2.9.9 and later, but not on versions before that.

![Exploit-DB entry for the OpenSSH buffer overflow](images/21-edb-openssh.png)

For the web server, the Apache mod_ssl `OpenFuck.c` remote buffer overflow stood out (EDB-ID 21671, CVE-2002-0082), which matches the mod_ssl 2.8.4 nikto flagged.

![Exploit-DB entry for the Apache mod_ssl OpenFuck overflow](images/22-edb-apache-modssl-openfuck.png)

Samba 2.2.x was the richest target. The strongest lead was `trans2open`, which has a ready Metasploit module, alongside other Samba 2.2.x overflows.

![The trans2open Metasploit module on Exploit-DB](images/23-edb-samba-trans2open-module.png)

![Samba 2.2.x CIFS/9000 packet-assembling overflow (CVE-2003-0085)](images/24-edb-samba-cifs9000.png)

![Samba 2.2.x call_trans2open unauthenticated overflow (CVE-2003-0201)](images/25-edb-samba-call-trans2open.png)

The `trans2open` overflow is unauthenticated and has a maintained module, so it was the obvious first attempt.

## 4. Exploitation

I searched for the module in Metasploit.

```
search trans2open
```

There were builds for several operating systems. The target is Linux, so I took index 1, the Linux x86 version.

![search trans2open, with the Linux module at index 1](images/26-msf-search-trans2open.png)

```
use 1
set RHOSTS 192.168.56.173
show options
```

The module defaulted to a `linux/x86/meterpreter/reverse_tcp` payload, with `RPORT` already 139 and a single target (`0 Samba 2.2.x - Bruteforce`).

![The trans2open module options, with a meterpreter reverse payload](images/27-msf-trans2open-options.png)

Running it showed the exact "exploit vs payload" split from the pentesting notes. The exploit itself worked: it brute forced return addresses and sent the stage each time. But the staged meterpreter payload died as soon as it landed, session after session ("Meterpreter session closed. Reason: Died").

![The exploit lands but the staged meterpreter payload keeps dying](images/28-meterpreter-staged-dies.png)

So the exploit was fine and the payload was the problem. I listed the compatible payloads and moved to a simpler one.

```
show payloads
```

![Compatible payloads for the module](images/29-msf-show-payloads.png)

I first tried the staged command shell, `linux/x86/shell/reverse_tcp`, then switched to the inline bind shell, `linux/x86/shell_bind_tcp`. The inline payload is a single self-contained blob with no second stage to fetch, which on this fragile old target turned out to be the stable choice.

![Setting the staged reverse command shell](images/30-set-shell-reverse-staged.png)

![Setting the inline bind shell payload](images/31-set-shell-bind-inline.png)

```
set payload linux/x86/shell_bind_tcp
exploit
```

This time the handler connected to the bound port and a command shell opened. `whoami` returned **root**. Because `trans2open` runs in the context of the Samba service, which is root here, the shell came back as root directly, with no separate privilege escalation step.

![The inline bind shell returns a root session](images/32-root-shell-bind.png)

The lesson is the one from the payload notes: the staged payloads (meterpreter, then the staged shell) failed where the simple inline payload worked. When an exploit "succeeds" but the session dies, the payload is the thing to change.

## 5. Post-exploitation

The shell was a bare `/bin//sh`, so much so that `ifconfig` and `ip` were not even present, but `id` confirmed `uid=0(root)`. I read the account list from `/etc/passwd`.

```bash
id
cat /etc/passwd
```

![id shows uid=0 root, and /etc/passwd lists the accounts](images/33-id-and-passwd.png)

Then `/etc/shadow`, which only root can read. The root entry carries an MD5crypt (`$1$`) hash.

```bash
cat /etc/shadow
```

![/etc/shadow with the root MD5crypt hash](images/34-etc-shadow.png)

I copied the `passwd` and `shadow` lines back to Kali (as `users.txt` and `passhashes.txt`), then merged them with `unshadow` into a format John can read.

```bash
unshadow users.txt passhashes.txt > hashes.txt
```

![unshadow combining passwd and shadow into hashes.txt](images/35-unshadow.png)

Then John the Ripper against rockyou. It loaded 3 MD5crypt hashes and started working through them.

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt
```

![John the Ripper cracking the MD5crypt hashes with rockyou](images/36-john-cracking.png)

Cracking the hashes was slow, and since I already had root there was a faster way to reach a user account: just reset the password. From the root shell I set a new password for the user `john`.

```bash
passwd john
```

![Resetting the john account's password as root](images/37-passwd-reset-john.png)

Then I logged in as `john` with the new password, confirming the account and the box's hostname.

```
login: john
```

![Logging in as john (uid=500) on kioptrix.level1](images/38-login-as-john.png)

Root was already in hand from the Samba exploit, so both the cracking and the password reset were just ways to demonstrate access to the individual user accounts.

## 6. Lessons

- **The intended path** was the outdated Samba service. A single unauthenticated overflow (`trans2open`) in a service running as root owned the box directly, with no privilege escalation required.
- **The exploit worked before the payload did.** The staged meterpreter and staged shell both died on landing; the inline `shell_bind_tcp` gave a stable root session. When an exploit "succeeds" but you get no usable session, change the payload, and remember that a simpler inline payload can beat a staged one on a fragile target.
- **Enumeration could not always name the version**, and that was fine. "SMB1 on 139, so Samba 2.2.x" was a good enough lead to find the right exploit. The web stack, by contrast, named itself exactly through the default test page, whatweb and nikto.
- **With root, cracking was optional.** John was slow on the MD5crypt hashes, but as root I could simply reset a user's password and log in. The hashes still matter for a report, because reused passwords could open other systems.
- **What slowed me down** was the NIC and network issue at the start, not the attack. Next time I would put the VM on an `rtl8139` NIC on an isolated network from the beginning.
- **What hardening would have caught this:** every service here was years out of date, so patching Samba, Apache/mod_ssl and OpenSSH removes the whole attack. The default Apache test page and the Webalizer stats page leaked the OS, paths and hostname that made exploit research trivial, and should have been removed. On the monitoring side, the Samba overflow, the bound shell port and the root command shell are exactly the activity the defensive-security topic watches for. These tie back to the hardening in the operating-systems topic and the detection work in defensive-security.

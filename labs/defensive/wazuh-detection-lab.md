# Lab: Detecting an Attack with Wazuh

## Overview

The defensive-security notes (`docs/defensive/`) built the theory: what logs are, how a SIEM turns them into alerts, how a SOC works, and what the detection chain looks like. This is where it becomes hands-on. You stand up a working SIEM, then attack the machine it monitors and watch what the SIEM does and does not see.

The exercise is deliberately two-sided. You play both roles: first the defender who builds and tunes the monitoring, then the attacker who runs a sequence of techniques against the monitored host. The point is not the attacks themselves (offensive technique is covered in the penetration-testing topic) but what each one leaves behind in the logs: which rule fires, at what level, and what an analyst should do about it.

The platform is Wazuh, installed all-in-one: indexer, server and dashboard on a single machine. The attacker commands used here are also collected as a runnable script in `scripts/wazuh-lab/`.

*Section numbers in parentheses (for example, "section 11") refer to the companion notes in `docs/defensive/`.*

## 1. The lab environment

### 1.1 The environment

Two virtual machines on an isolated KVM/libvirt network (the virt-manager default, `virbr0`). They reach each other and nothing else; no internet access is needed once the software is installed.

| Machine | Role | Operating system | IP address |
|---------|------|------------------|------------|
| Base | Monitored server and SIEM | Ubuntu Server 24.04 LTS | 192.168.122.25 |
| Attacker | Offensive toolkit | Kali Linux | 192.168.122.213 |

The base runs the SIEM and is also the machine being monitored. Wazuh watches the host it runs on as agent `000` (the manager's own local agent), so no separate agent install is needed to monitor the base itself. Everything the attacker does against 192.168.122.25 should, in principle, leave a trace that the local agent reads and the server evaluates.

A note on the version. This lab uses Wazuh 4.14. A few defaults changed from older guides; where that matters, the troubleshooting notes below record what broke and how it was fixed.

### 1.2 What we build

- A Wazuh all-in-one install (indexer, server, dashboard).
- A deliberately weak bait account (`estagiario`) with a guessable password, to give the brute-force attack something to find.
- Apache, with its access log fed into Wazuh so web attacks become events.
- File Integrity Monitoring (FIM) over `/etc` in real time, so changes to system files alert immediately instead of on the default 12-hour cycle.

Once that is in place, the attacker runs six missions against the base, and the rest of the lab reads the results.

---

## 2. Building the SIEM

### 2.1 Installing Wazuh all-in-one

The base VM was created in virt-manager with enough resources for the indexer and dashboard to run comfortably (80 GB disk, 8 GB RAM, 6 vCPU). Wazuh's official installation assistant puts all three components on one machine in a single run:

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

The `-a` flag means "all-in-one." When it finishes, the assistant prints the dashboard URL and the generated `admin` password. Save that password; it is shown once.

![Wazuh installation finished: the assistant confirms completion and prints the dashboard address and admin credentials](images/wazuh-install-finished.png)

The dashboard is now reachable at `https://<base-ip>:443`.

### 2.2 Creating the bait account

A brute-force attack needs a target account that exists and has a weak password. Create one:

```bash
sudo adduser estagiario
```

Give it a weak, guessable password on purpose; this account exists only to be attacked in the lab. In a real environment this is exactly the kind of account that gets compromised: a low-privilege user with a password that appears in common wordlists.

![Creating the bait account estagiario](images/bait-account-estagiario.png)

Note that `estagiario` is a normal user with no `sudo` rights. That detail matters in mission 6.

### 2.3 Feeding Apache logs into Wazuh

Install Apache so there is a web service to attack, and confirm it is running:

```bash
sudo apt install apache2
sudo systemctl status apache2
```

![Apache is active and running on the base](images/apache-service-active.png)

By default Wazuh does not read Apache's access log. Tell it to, by adding a `localfile` block to the configuration in `/var/ossec/etc/ossec.conf`:

```xml
<localfile>
  <log_format>apache</log_format>
  <location>/var/log/apache2/access.log</location>
</localfile>
```

![The localfile block pointing Wazuh at the Apache access log](images/ossec-localfile-apache.png)

This is what turns a line in `access.log` into an event the server can match against its web rules. Without it, the gobuster and curl traffic in missions 4 and 5 would hit Apache but never reach the SIEM.

(This exact `log_format` value caused a problem on Wazuh 4.14, resolved in the troubleshooting notes below.)

### 2.4 File Integrity Monitoring in real time

FIM (section 11.3) watches files for changes. By default it checks every 12 hours, which is far too slow to catch an attacker editing a config file during an intrusion. In the `<syscheck>` block of `ossec.conf`, add `realtime="yes"` to the directories line that covers `/etc`:

```xml
<directories realtime="yes" check_all="yes">/etc,/usr/bin,/usr/sbin</directories>
```

![The syscheck block with real-time monitoring enabled on /etc](images/ossec-syscheck-realtime.png)

Now any change under `/etc` (a new cron entry, an edited `hosts` file, a modified password file) raises an alert within seconds instead of hours.

### 2.5 Two problems and how they were fixed

Real setups rarely go cleanly the first time. Two issues came up, and both are worth recording because they are the kind of thing that stops a SIEM from starting at all.

**The disk filled during installation.** Ubuntu Server with LVM assigns, by default, only about half the disk to the `ubuntu-lv` logical volume. On a small disk that leaves too little room, and the Wazuh install fails partway through the Filebeat step with `dpkg-deb: error: paste subprocess was killed by signal (Broken pipe)`, a generic "out of space" symptom. The fix was to give the VM a larger disk (80 GB) and, during the Ubuntu install, expand `ubuntu-lv` to use the whole volume instead of accepting the default. Wazuh then installed without errors.

**The `apache` log format was rejected.** With the `localfile` block from the previous step in place, the manager refused to start:

```
wazuh-logcollector: ERROR: (1235): Invalid value for element 'log_format': apache
```

![The manager fails to start: 'Invalid value for element log_format: apache'](images/wazuh-manager-logformat-error.png)

In Wazuh 4.14 the `apache` value for `log_format` is no longer accepted. To find what is valid, grep the config for the formats already in use:

```bash
sudo grep -n "log_format" /var/ossec/etc/ossec.conf
```

![Valid log_format values in the shipped configuration, including syslog](images/ossec-logformat-valid-values.png)

`syslog` reads Apache's combined log format without complaint, so the `localfile` block becomes:

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/apache2/access.log</location>
</localfile>
```

![The corrected localfile block using the syslog log_format](images/ossec-localfile-syslog.png)

The lesson here is a defensive one in miniature: a monitoring pipeline that will not start is worse than none, because you think you are covered and you are not. Always confirm the service is running after a config change.

### 2.6 Confirming the manager is healthy

After fixing the config, restart the manager and check it:

```bash
sudo systemctl restart wazuh-manager
sudo systemctl status wazuh-manager
```

![The wazuh-manager service active and running, with all modules loaded and no errors](images/wazuh-manager-active.png)

Look for `active (running)` and `status=0/SUCCESS`, and for the full set of processes started: `wazuh-authd`, `wazuh-db`, `wazuh-analysisd`, `wazuh-syscheckd`, `wazuh-remoted`, `wazuh-logcollector`, `wazuh-monitord`, `wazuh-modulesd`. If any of those are missing, a rule or config block is wrong and some detection is silently off.

### 2.7 The dashboard

Log in to the dashboard at `https://192.168.122.25` with the `admin` credentials from the install. The overview shows the alert summary for the base, bucketed by severity: the same 0-to-15 scale from section 11.2, grouped into critical (15), high (12 to 14), medium (7 to 11) and low (0 to 6).

![The Wazuh dashboard overview with the base's alert summary by severity](images/wazuh-dashboard-overview.png)

This is the analyst's window (section 11.1): the agent sees, the server thinks, the indexer remembers, and this is where it is shown. From here on, every mission is judged by what appears here.

### 2.8 Preparing the attacker

From the Kali machine, confirm the base is reachable before starting. `nc` (netcat) is enough to check that the SSH port is open:

```bash
nc -zv 192.168.122.25 22
```

![netcat confirms port 22 (SSH) on the base is open](images/attacker-nc-port22.png)

With the port open and the SIEM watching, the attack can begin.

---

## 3. The six missions

The attacker runs six missions against the base, in order, each exercising a different technique and a different part of the detection surface. They are named in the CTF style of the penetration-testing lab, but here the goal is the opposite: not to see how far the attack gets, but to see what the defender catches.

| Mission | Technique | What it tests |
|---------|-----------|---------------|
| 1. Eyes on target | Port and service scan | Whether a host-based SIEM sees network reconnaissance |
| 2. Knock on every door | SSH brute force, generic user list | Detection of failed authentication at volume |
| 3. The right key | SSH brute force, targeted at the bait account | The jump from alert to incident |
| 4. Treasure map | Web directory enumeration | Turning Apache logs into events |
| 5. Poison in the URL | SQLi, XSS and path traversal attempts | Web attack signatures |
| 6. Stay for dinner | Persistence via a new account and host-file edit | Privilege boundaries and FIM |

### 3.1 Mission 1 — Eyes on target (reconnaissance)

The attacker maps the base with a full Nmap scan: SYN scan, version detection, all ports.

```bash
sudo nmap -sS -sV -p- 192.168.122.25
```

![Nmap discovers the base's open ports and service versions](images/mission1-nmap-scan.png)

The scan finds:

| Port | Service | Version |
|------|---------|---------|
| 22 | SSH | OpenSSH 9.6p1 (Ubuntu) |
| 80 | HTTP | Apache httpd 2.4.58 (Ubuntu) |
| 443 | HTTPS | Wazuh dashboard |
| 1514, 1515 | Wazuh agent | Event and registration ports (section 11.1) |
| 55000 | Wazuh API | — |

This is useful intelligence for the attacker: two services to go after (SSH and HTTP) and clear evidence that the host runs Wazuh.

And here is the first lesson of the lab: **the scan generated no alert.** Nothing appeared in the dashboard. This is covered in full in the analyst-response section, but the short version is that Wazuh is a host-based system. It reads the machine's own logs, and a port scan that never completes a connection writes nothing to those logs. That section names the tool that would have caught it.

### 3.2 Mission 2 — Knock on every door (untargeted brute force)

The attacker tries to brute-force SSH using a generic list of usernames with a single password, the kind of spray a bot would run against any exposed SSH port:

```bash
hydra -L /usr/share/wordlists/metasploit/unix_users.txt -p teste123 ssh://192.168.122.25 -t 4
```

![Hydra sprays SSH with a generic user list; no attempt succeeds](images/mission2-hydra-userlist.png)

175 attempts, zero successes. None of those usernames paired with that password exists on the base. But this time the SIEM does react: the repeated failures from a single source IP trip Wazuh's brute-force correlation rule.

| Detection | Value |
|-----------|-------|
| Alert | Yes |
| Rule (level) | 5551 (10) |
| MITRE ATT&CK | T1110.001 (Password Guessing) |
| Recommended action | Block the source IP with fail2ban and rate-limit SSH |

This is the detection chain working as designed (section 8): many individual failed-login events, correlated by source, become one alert. The attack failed on its own, but even if it had not, the defender would have had a signal.

### 3.3 Mission 3 — The right key (targeted brute force)

Now the attacker targets the bait account specifically, with a short list of likely passwords:

```bash
printf 'admin\n123456\npassword\nqwerty\nVerao2026\n' > senhas.txt
hydra -l estagiario -P senhas.txt ssh://192.168.122.25 -t 4 -V
```

![Hydra finds the real password for the bait account](images/mission3-hydra-success.png)

The fifth password works. Hydra reports `login: estagiario  password: Verao2026`. The attacker now has valid credentials and logs in over SSH.

Once inside, they do what an intruder does first — orient themselves:

```bash
whoami
uname -a
cat /etc/passwd
```

![Inside the system as estagiario: whoami, uname and reading /etc/passwd](images/mission3-post-exploitation.png)

| Detection | Value |
|-----------|-------|
| Alert | Yes |
| Rule (level) | 5715 (6) |
| MITRE ATT&CK | T1110.001 (Password Guessing), T1078 (Valid Accounts) |
| Recommended action | Disable the account, force a password reset, review what it accessed |

Mission 2 and mission 3 use the same technique. The difference is the outcome, and that difference is the whole point of the first question in the analyst-response section.

### 3.4 Mission 4 — Treasure map (web enumeration)

With SSH handled, the attacker turns to the web server, enumerating directories with gobuster and scanning with nikto:

```bash
gobuster dir -u http://192.168.122.25 -w /usr/share/wordlists/dirb/common.txt
```

![Gobuster enumerates directories on the web server](images/mission4-gobuster.png)

Gobuster sends 4,613 requests, each one a GET for a candidate path. Most return 404; a few return 403 (`.htaccess`, `.htpasswd`, `server-status`) and `index.html` returns 200. A follow-up nikto scan reports the server version and missing security headers:

![Nikto reports the Apache version and missing security headers](images/mission4-nikto.png)

Because the Apache access log is wired into Wazuh during setup, this flood of requests becomes events:

| Detection | Value |
|-----------|-------|
| Alert | Yes |
| Rule (level) | 31101 (5) |
| MITRE ATT&CK | T1595.003 (Active Scanning: Wordlist Scanning) |
| Recommended action | Deploy a WAF and rate-limit requests in Apache |

### 3.5 Mission 5 — Poison in the URL (injection attempts)

The attacker tries three classic web-input attacks against the URL, using curl so the exact payload is visible. SQL injection:

```bash
curl "http://192.168.122.25/index.html?id=1' OR '1'='1"
```

![SQL injection attempt in the URL, sent with curl](images/mission5-sqli-curl.png)

Cross-site scripting:

```bash
curl "http://192.168.122.25/index.html?q=<script>alert(1)</script>"
```

![XSS attempt in the URL](images/mission5-xss-curl.png)

Path traversal:

```bash
curl "http://192.168.122.25/../../../../etc/passwd"
```

![Path traversal attempt](images/mission5-path-traversal.png)

None of them works. The base serves a static page, so the SQLi and XSS payloads just come back inside the default page (HTTP 200) and the traversal returns 404. The attacks fail, but they are still recorded, because the payloads appear verbatim in the access log and Wazuh's web rules match the suspicious patterns:

| Detection | Value |
|-----------|-------|
| Alert | Yes |
| Rule (level) | 31103 (6) |
| MITRE ATT&CK | T1190 (Exploit Public-Facing Application) |
| Recommended action | Validate input, use a WAF, and parameterize database queries |

A failed attack that is detected is still valuable: it tells the defender the application is being probed, and by whom.

### 3.6 Mission 6 — Stay for dinner (persistence attempt)

The final mission tries to establish persistence: create a backdoor account and point a hostname at an attacker-controlled address. From the `estagiario` session:

```bash
sudo useradd -m suporte_ti
echo "10.10.10.10 actualizacoes" | sudo tee -a /etc/hosts
```

![Both persistence commands are refused: estagiario is not in the sudoers file](images/mission6-sudo-denied.png)

Both commands are refused: `estagiario is not in the sudoers file`. The bait account is an ordinary user with no administrative rights (the bait account from setup), so it cannot create accounts or edit `/etc/hosts`. The backdoor was never created and the host file was never changed.

But the attempt is not invisible. Every `sudo` call by a user who is not authorized is logged, and that log line is detectable:

| Detection | Value |
|-----------|-------|
| Alert | Yes (the attempt; the action was denied) |
| Rule (level) | sudo (5) |
| MITRE ATT&CK | T1548 (Abuse Elevation Control Mechanism) |
| Recommended action | Watch sudo attempts and account creation; keep FIM running |

This is least privilege doing its job: the technique failed not because it was detected and blocked in flight, but because the account never had the rights to begin with. Defense in depth (section 6) means the attacker has to beat more than one control.

---

## 4. Reading the detections

### 4.1 The detection summary

Six missions, five visible alerts. One attack succeeded (mission 3), two failed but were detected anyway (missions 2 and 5), one was enumeration that was detected (mission 4), one was blocked by privileges (mission 6), and one left no trace at all (mission 1).

| Mission | Time | Alert | Rule (level) | MITRE | Recommended action |
|---------|------|-------|--------------|-------|--------------------|
| 1. Eyes on target | 20:35 | No | — | T1046 | Deploy a network IDS (Suricata/Snort) |
| 2. Knock on every door | 20:40 | Yes | 5551 (10) | T1110.001 | fail2ban; rate-limit SSH |
| 3. The right key | 20:53 | Yes | 5715 (6) | T1110.001, T1078 | Disable account; reset password; review access |
| 4. Treasure map | 21:05 | Yes | 31101 (5) | T1595.003 | WAF; rate-limit Apache |
| 5. Poison in the URL | 21:14 | Yes | 31103 (6) | T1190 | Input validation; WAF; parameterized queries |
| 6. Stay for dinner | 21:25 | Yes (denied) | sudo (5) | T1548 | Watch sudo and account creation; keep FIM |

Rule IDs and levels are the Wazuh 4.14 defaults.

### 4.2 The threat-hunting view

The Threat Hunting panel, filtered to the base (`agent.id: 000`), aggregates the whole attack window:

![Threat Hunting panel: 11,831 events, 4 alerts at level 12 or above, 653 authentication failures, 18 successes, and the most frequent MITRE techniques](images/threat-hunting-overview.png)

The numbers tell the funnel from section 3 at a glance:

- **11,831 events** total in the window: the raw material, almost all of it noise.
- **653 authentication failures** against **18 successes**: the brute-force missions stand out in that ratio.
- **4 alerts at level 12 or above**: the handful that actually demand attention.

The Top MITRE ATT&CK chart maps those events back to technique names — Vulnerability Scanning, Password Guessing, SSH, Exploit Public-Facing Application, Brute Force — turning thousands of log lines into the attacker's behaviour described in a common language (section 9.3).

### 4.3 The attack timeline

Laid out in order, the six missions form a single narrative, the kind of correlated story (section 9.1) that no individual event tells on its own:

```
20:35  Reconnaissance (nmap): open ports 22/SSH, 80/HTTP, 443/HTTPS
20:40  SSH brute force, generic list: 175 attempts, 0 successes
20:53  SSH brute force, targeted at estagiario: success on the 5th attempt
20:55  Post-exploitation: whoami, id, uname -a, cat /etc/passwd
21:05  Web scanning: gobuster (4,613 requests) and nikto
21:14  URL attacks: SQL injection, XSS, path traversal
21:25  Persistence attempt: account creation and /etc/hosts edit (denied)
```

---

## 5. Analyst response

A SIEM produces alerts; an analyst produces answers. These are the questions a Tier 1 analyst (section 10) would have to answer about this attack, with the evidence that supports each one.

**If the technique is the same, why is mission 3 more serious than mission 2?**

Both are brute force (T1110). The difference is the result. In mission 2 every attempt failed and the attacker got nothing. In mission 3 one attempt succeeded and the attacker logged in as `estagiario`. A failed login is noise; a *successful* brute force is a confirmed compromise that demands immediate response. Mission 2 is an alert. Mission 3 is an incident (section 3).

**What evidence proves the attacker actually got in?**

Three things, corroborating each other:

- `/var/log/auth.log` contains `Accepted password for estagiario from 192.168.122.213`.
- In Wazuh, rule 5715 (authentication success after repeated failures) fired for that account.
- The session shows reconnaissance commands run as the user: `whoami`, `uname -a`, reading `/etc/passwd`.

Any one of these alone is suggestive. Together they are proof.

**What went undetected, and what tool would have caught it?**

Mission 1, the Nmap port scan, generated no alert. Wazuh is a host-based intrusion detection system (HIDS): it analyses the machine's own logs, not network traffic. A port scan that never completes a connection leaves no entry in the SSH or Apache logs, so there is nothing for Wazuh to read. Detecting reconnaissance like this needs a network-based IDS (NIDS) such as Suricata or Snort, which inspects the packets themselves. This is a real coverage gap, not a Wazuh failure: it is a false negative (section 8.1) caused by the log source simply not existing, and the fix is another layer (section 6), not a better rule.

**Where did an event become an alert, and where would you call it an incident?**

In mission 2, each failed login is an *event*. When Wazuh correlates many failures from the same source and fires the brute-force rule, those events become an *alert*. In mission 3 the alert becomes an *incident*: the attacker got in, ran commands, and read sensitive information. An incident requires containment, investigation and response (section 12), not just triage.

**Which three controls would have stopped this attack?**

- **SSH key-only authentication.** Setting `PasswordAuthentication no` in `sshd_config` (see the operating-systems lab, SSH hardening) eliminates password brute force entirely: missions 2 and 3 both become impossible.
- **fail2ban.** Automatically blocking an IP after a few failed logins would have ended mission 2 long before its 175th attempt, and denied mission 3 the chance to keep guessing.
- **A web application firewall.** A WAF such as ModSecurity would have blocked the SQLi, XSS and traversal payloads of mission 5 before they reached Apache.

None of these is exotic. Each is a layer from the defense-in-depth model (section 6), and the attack succeeded as far as it did only where a layer was missing.

### 5.1 Source logs

For completeness, these are the raw log lines behind the alerts. Every one has the attacker's address, 192.168.122.213, as its source: the shared attribute that correlation (section 9.1) uses to tie the missions together.

SSH, from `/var/log/auth.log`:

```
sshd: Failed password for invalid user webmaster from 192.168.122.213 port 54318
sshd: Failed password for invalid user whoopsie from 192.168.122.213 port 54330
sshd: Failed password for invalid user www from 192.168.122.213 port 54338
sshd: Failed password for www-data from 192.168.122.213 port 54354
sshd: Failed password for estagiario from 192.168.122.213 port 51084
sshd: Accepted password for estagiario from 192.168.122.213 port 53240
```

![SSH authentication log: failed attempts followed by a successful login for estagiario](images/source-logs-ssh-auth.png)

Apache, from `/var/log/apache2/access.log`:

```
192.168.122.213 "GET /zip HTTP/1.1" 404 "gobuster/3.8.2"
192.168.122.213 "GET /zones HTTP/1.1" 404 "gobuster/3.8.2"
192.168.122.213 "GET /index.html?id=1'%20OR%20'1'='1 HTTP/1.1" 200 "curl/8.20.0"
192.168.122.213 "GET /index.html?q=<script>alert(1)</script> HTTP/1.1" 200 "curl/8.20.0"
192.168.122.213 "GET /etc/passwd HTTP/1.1" 404 "curl/8.20.0"
```

![Apache access log: gobuster enumeration and the curl injection attempts](images/source-logs-apache-access.png)

The user agent gives each attacker tool away: `gobuster/3.8.2` for the enumeration, `curl/8.20.0` for the injection attempts. An analyst reads these the way section 2.3 described: not line by line, but as a pattern — one source, one tool, many requests, in a tight window.

### 5.2 What the lab did and did not show

Five of the six missions produced visible alerts in the dashboard. Mission 1 did not, and that is the expected behaviour of a host-based system, explained above; the absence of an alert is itself a finding worth writing down.

Mission 6 did not reach its objective. The persistence commands were run from the unprivileged `estagiario` session and the system refused them, so no backdoor account was created and `/etc/hosts` was never modified. The attempt still left detectable `sudo` records, so even a blocked action produced evidence.

One extension was left for later: an *active response*, configuring Wazuh to block the attacker's IP automatically when the brute-force rule fires, closing the loop from detection to containment without waiting for an analyst. The rules and evidence to build it are all here; wiring up the automated block is the natural next step.

The whole exercise ran in an isolated KVM/libvirt environment with no route to the outside. The two machines talked only to each other, which is the right way to practise an attack: real techniques, real detections, zero blast radius.

---

## Conclusion

This lab closed the loop on the whole collection. The penetration-testing topic showed these techniques from the attacker's chair; here the same recon, brute force, web probing and privilege-escalation attempt were run against a monitored host, and read back from the defender's chair in a Wazuh SIEM. Five of six missions surfaced as alerts; the one that did not (a bare port scan) is a lesson in itself about the limits of host-based detection and why a network IDS is a separate layer.

The takeaways are the ones a Tier 1 analyst lives by: an event is not an alert and an alert is not an incident; a failed attack still leaves evidence worth keeping; and the controls that would have stopped this (key-only SSH, fail2ban, a WAF) are the same hardening measures from the operating-systems topic. Detection is where all the other topics meet: it is how you find out, in time, that one of them has failed.

To take it further, implement the active-response extension so Wazuh blocks the source IP automatically, add a second monitored agent and watch an attack move between hosts, or write a custom rule (IDs 100000–120000) for a pattern the defaults miss and test it with `wazuh-logtest`.


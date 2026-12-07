# Lab 05: Defensive security

## Overview

Lab 04 put you on the attacker's side: scanning, exploiting, escalating. This lab switches perspective. Defensive security is the set of people, processes and technologies that prevent, detect, respond to and recover from attacks. The attacker needs every step to go right. The defender only needs to see one of those steps to get a chance at stopping it.

The theoretical foundation in this document covers what defenders actually do: how logs work, how they are collected and correlated, how a SIEM turns millions of raw lines into actionable alerts, how a SOC operates, and what incident response looks like when something gets through. The practical exercises, covered in a later section, use Wazuh as the lab platform.

This module was delivered by Jaime Mulhovo, Chief Information Security Officer at Access Bank Mozambique, at ISUTC on 24 October 2026.

By the end you should be able to:

- Define defensive security and explain how it relates to the NIST CSF 2.0 functions.
- Describe what logs are, where they live, and why they are the raw material of defense.
- Read Windows Event IDs and Linux log entries and identify suspicious patterns.
- Explain the difference between an event, an alert and an incident.
- Describe what a SIEM does and why it exists.
- Explain the role of a SOC and how its tiers divide the work.
- Use MITRE ATT&CK technique IDs to describe attacker behaviour.
- Describe defense in depth and explain why no single control is sufficient.
- Walk through the six phases of incident response.
- Explain what Wazuh is, name its four components, and describe how an alert flows from agent to dashboard.

---

## 1. What defensive security is

Offensive security asks "how do I get in?" Defensive security asks "how do I see that someone got in, and what do I do about it?"

Defensive security is the combination of people, processes and technologies that prevents, detects, responds to and recovers from attacks. It does not aim for perfection. No network is impenetrable. The goal is to reduce risk and minimize the time an attacker operates undetected, a metric the industry calls dwell time.

The NIST Cybersecurity Framework 2.0 (covered in Lab 06) organizes cybersecurity into six functions: Govern, Identify, Protect, Detect, Respond and Recover. Defensive security touches all six, but this module focuses on Detect and Respond, the two functions that deal with finding attacks in progress and acting on them.

A key principle runs through everything that follows: almost everything that happens on a system leaves a trace. A failed login, a new user account, a changed file, a network connection to an unfamiliar address. These traces are written to logs. The question is not whether traces exist, but whether anyone is reading them.


## 2. Logs: the raw material of defense

A log is a timestamped text record of something that happened on a system. Every operating system, application, firewall and network device produces logs. On a busy server, this can amount to thousands of entries per hour.

For a defender, logs are evidence. Without logs, there is no detection. Without detection, there is no response.

### 2.1 Linux logs

On Linux, logs are plain text files stored in `/var/log/`. The most relevant ones for security:

- `/var/log/auth.log` (Debian/Ubuntu) or `/var/log/secure` (Red Hat/CentOS): authentication events, including SSH logins, sudo commands and failed password attempts.
- `/var/log/syslog` or `/var/log/messages`: general system messages from the kernel, services and applications.
- `/var/log/kern.log`: kernel messages, including hardware errors and firewall drops.

Linux logs do not use numeric IDs. They are free-form text lines, which makes them flexible but harder to parse consistently across different distributions and applications.

### 2.2 Windows Event Log

Windows organizes logs into five registers, viewed through the Event Viewer (`eventvwr.msc`):

| Register | What it stores | Key Event IDs |
|----------|----------------|---------------|
| Security | Authentication, account management, privilege use. The most important register for defenders | 4624: successful logon. 4625: failed logon. 4720: user account created |
| System | Windows services, drivers, startup and shutdown | 7045: new service installed. 6005: system startup |
| Application | Events from installed applications: errors, warnings and information from databases, antivirus and other software | 1000: application crash. 1001: error report sent |
| Setup | Windows updates and component installation | 2: update installed successfully |
| Forwarded Events | Events received from other computers via Windows Event Forwarding | Same Event IDs as the source machines |

Each Windows event has an Event ID, a numeric code that identifies exactly what happened. Event ID 4625 always means a failed logon attempt. Event ID 4720 always means a new user account was created. This consistency makes Windows events easier to write detection rules for than free-form Linux log lines.

Some events only appear when auditing is explicitly enabled. Event ID 4688 (new process created), for example, requires enabling process creation auditing with `auditpol`. This means log coverage depends on configuration, not just having the operating system installed.

### 2.3 Reading logs like an analyst

Consider this excerpt from `/var/log/auth.log` on a payment server:

```
01:00:01  srv-pag01  CRON: session opened for user backup
01:00:03  srv-pag01  sshd: Accepted publickey for backup from 10.10.5.20
02:11:37  srv-pag01  sshd: Failed password for operador from 203.0.113.45
02:11:39  srv-pag01  sshd: Failed password for invalid user admin from 203.0.113.45
02:11:41  srv-pag01  sshd: Failed password for root from 203.0.113.45
02:14:02  srv-pag01  sshd: Accepted password for operador from 203.0.113.45
09:12:44  srv-pag01  sudo: t.sitoe : COMMAND=/usr/bin/systemctl restart pagamentos
```

No single line says "this is an attack." The story emerges from the combination of signals: the time (02:11, outside business hours), the origin (an external IP, 203.0.113.45), the pattern (multiple failures including a nonexistent user "admin," then a successful login for "operador"), and the contrast with routine events (the backup job at 01:00 using a public key from an internal IP, the sudo command at 09:12 during working hours by an administrator).

This is what analysts do: separate the normal from the abnormal by reading context, not individual lines.


## 3. Events, alerts and incidents

Three terms appear constantly in defensive security and the distinction between them matters:

An **event** is anything that happens on a system and gets recorded. A user logs in. A file is modified. A network packet arrives. The vast majority of events are routine and harmless. A busy server generates millions of events per day.

An **alert** is an event, or a set of events, that a monitoring system flags as potentially suspicious based on predefined rules. Fifty failed login attempts in two minutes from the same IP address triggers an alert. The rule that fires defines the threshold.

An **incident** is a confirmed alert that represents a real threat. Someone actually gained unauthorized access, data was stolen, or a system was compromised. An incident requires investigation and response.

Not every event becomes an alert, and not every alert becomes an incident. The funnel is steep: millions of logs produce thousands of events of security interest, which trigger dozens of alerts, which result in a handful of confirmed incidents. The analyst's job is to make sure the real incidents are among the ones that get investigated, not lost in the noise.

The most dangerous failure mode is the false negative: an attack that generates no alert at all. This can happen because the detection rule does not exist, because the log source is not connected to the SIEM, or because the attacker deliberately avoids patterns the rules look for.


## 4. What we defend

Defensive security protects more than just the network. Five domains require protection, and a single system can touch all of them:

**Identities**: user accounts, passwords, privileges and access tokens. Most modern attacks start here. Compromise a privileged account and the attacker can bypass network controls entirely.

**Endpoints**: laptops, servers, workstations and mobile devices where code runs. Each endpoint is a potential entry point and a source of logs.

**Networks**: internal and external traffic, network segments, VPN connections and remote access. Network controls (firewalls, segmentation) restrict where traffic can flow.

**Applications**: internet banking portals, APIs, payment systems, core banking applications. Vulnerabilities in application code (Lab 03) provide entry points that network controls cannot block.

**Data**: customer records, financial transactions, credentials, intellectual property. Data is the ultimate target. Everything else is infrastructure the attacker traverses to reach it.

A payment server illustrates how the domains overlap: it has administrator accounts (identity), runs on a physical or virtual machine (endpoint), is reachable over the network (network), hosts the payment application (application), and processes transaction data (data). Compromising it touches all five.


## 5. How an attack unfolds

An attack is a sequence of steps, not a single event. Each step is an opportunity for the defender to detect and intervene.

| Step | What the attacker does | Where the defender can intervene |
|------|----------------------|-------------------------------|
| 1. Reconnaissance | Scans for exposed services. Finds SSH open to the internet | Reduce exposure. Monitor for scanning activity |
| 2. Initial access | Guesses or steals credentials | Enforce MFA. Lock accounts after failures. Alert on repeated failures |
| 3. Persistence | Creates new accounts and scheduled tasks to maintain access | File integrity monitoring. Alert on new accounts. EDR |
| 4. Lateral movement | Moves to other systems using stolen credentials | Network segmentation. Internal traffic monitoring |
| 5. Objective | Steals data, commits fraud, or encrypts systems for ransom | Data loss prevention. Backups. Incident response |

The attacker needs all five steps to succeed. The defender only needs to catch one. This asymmetry is the foundation of the defensive advantage, but only if the monitoring is in place and someone is watching.

This is a simplified view. The MITRE ATT&CK framework (section 9) describes 14 tactics with hundreds of techniques in detail. But the five-step model captures the essential idea: attacks have structure, and structure creates opportunities for detection.


## 6. Defense in depth

No single security control is perfect. Every control has blind spots. A firewall blocks unauthorized traffic, but an attacker using a valid account on an authorized port passes right through. An antivirus catches known malware, but a new variant or a fileless attack goes undetected. MFA stops credential theft, but an exhausted user who approves a push notification without checking defeats it.

Defense in depth is the practice of layering multiple controls so that the failure of one is caught by the next. The analogy used in the industry is the Swiss cheese model: each slice of cheese has holes, but the holes are in different places. An attack only succeeds when the holes in every slice line up.

The layers, from outside to inside:

**People and policies**: security awareness training, acceptable use policies, risk management decisions. This is the outermost layer because human error is the most common entry point.

**Perimeter**: firewalls, email filters, VPN gateways, web proxies. These control what enters and leaves the network.

**Internal network**: network segmentation, VLANs, access control lists. These limit where traffic can flow inside the network, preventing an attacker who breaches the perimeter from reaching everything.

**Endpoints**: operating system hardening (Lab 02), antivirus, EDR (Endpoint Detection and Response). These protect individual machines.

**Applications**: vulnerability management (Lab 03), secure coding practices, access controls within applications.

**Data**: encryption at rest and in transit, backup and recovery procedures.

**Monitoring**: log collection, SIEM, SOC operations. This layer cuts across all others because its job is to detect when any of them fail.

Identity (IAM, MFA, privileged access management) sits alongside all layers rather than within one, because a compromised identity can bypass controls at any level.

### 6.1 Nine controls and their blind spots

| Control | Purpose | Where it can fail |
|---------|---------|-------------------|
| Firewall and segmentation | Decides what traffic is allowed to pass between network zones | Lets through anyone using an authorized port or a valid account |
| Antivirus | Recognizes and blocks known malicious software | May miss new threats or fileless attacks |
| EDR | Monitors endpoint behaviour and can isolate compromised machines | Only protects machines where it is installed and active |
| IAM (Identity and Access Management) | Defines who can access what | Forgotten accounts and excessive privileges create gaps |
| MFA (Multi-Factor Authentication) | Requires a second proof beyond the password | Vulnerable to MFA fatigue attacks where a user approves without checking |
| Hardening | Disables unnecessary services and tightens configurations | Drifts over time if nobody audits it |
| Vulnerability management | Finds flaws and organizes their remediation | There is always a window between discovery and patch |
| Backups and recovery | Preserves copies to restore systems and data | Useless if never tested, or if the attacker can reach and delete them |
| Monitoring and logging | Records what happens and generates alerts | Without rules and people to analyse, it produces noise, not signal |

Every control in this table has appeared in previous labs. Hardening was Lab 02. Vulnerability management was Lab 03. Penetration testing in Lab 04 demonstrated how an attacker exploits these gaps. Defensive security ties them together: monitoring is what tells you when the other controls have failed.


## 7. SIEM: Security Information and Event Management

### 7.1 The problem SIEM solves

Logs are scattered across hundreds of systems. Each vendor writes in a different format. There are millions of lines per day, and almost all of them are normal. The attack is hiding in the few that are not.

No human can read millions of log lines manually. No human can correlate an SSH failure on a Linux server with an unusual VPN login on a Windows domain controller and an outbound connection to an unfamiliar IP, all from the same source, within the same ten-minute window. That is what a SIEM does.

### 7.2 What a SIEM does

A SIEM performs five functions:

1. **Collect**: ingest logs from every source, including firewalls, VPN gateways, web proxies, email filters, domain controllers, Linux servers, databases, applications, workstations, antivirus, EDR and cloud services.

2. **Normalize**: convert logs from different formats (syslog, Windows Event Log, JSON, CSV, proprietary) into a common schema. After normalization, a failed login looks the same whether it came from a Linux server or a Windows workstation.

3. **Apply rules**: compare normalized events against predefined and custom detection rules. A rule might trigger when more than eight authentication failures occur within two minutes from the same source IP.

4. **Correlate**: link events from different sources that tell the same story. SSH failures on a server, followed by a successful login, followed by a new account creation, followed by an outbound connection: these are four separate log entries from potentially different systems, but together they describe a single attack.

5. **Alert**: generate a notification that reaches the analyst. Only events that match a rule become alerts, and only alerts that survive triage become incidents.

A SIEM rule does not know whether an event was an attack or an administrator who mistyped a password. It fires on patterns. Determining intent requires a person.

### 7.3 Log sources in a typical organization

In a bank or similar enterprise, log sources fall into three categories:

**Perimeter**: firewalls (allowed and blocked traffic), VPN gateways (who connected from outside), web proxies (sites visited), email filters (suspicious messages and attachments).

**Datacenter**: domain controllers (account activity and logons), Linux servers (auth.log and sudo commands), databases (who queried what data), business applications (banking transactions, payment processing).

**User devices**: Windows Event Logs from workstations, remote laptop connections, antivirus and EDR detections, cloud services (email and file storage).

Each device speaks its own language. The SIEM translates all of them into one. In the lab, Wazuh plays this role.


## 8. The detection chain

The path from a raw log entry to a confirmed incident follows a chain:

| Stage | What it is | Example |
|-------|-----------|---------|
| Log | Raw record of something that happened | `sshd: Failed password for operador` |
| Security event | An occurrence with relevance to security | Failed authentication on the payment server |
| Alert | A rule fired and demands attention | 312 failures in 9 minutes, same origin |
| Investigation | An analyst confirms context and evidence | External origin, early morning, success at 02:14 |
| Confirmed incident | Real or imminent compromise requiring response | Unauthorized access to the payment server |

The volume drops at each stage. Millions of logs, thousands of security events, dozens of alerts, a few incidents. The analyst's job is to make sure the ones that matter are not among the ones that get dismissed.

### 8.1 True and false positives

Every alert falls into one of four categories:

**True positive**: the alert is real. There is an attack and the system detected it.

**False positive**: the alert fired but there is no attack. An administrator mistyped a password six times and triggered the brute force rule. The rule worked correctly; the activity just was not malicious.

**True negative**: there is no attack and the system correctly generated no alert.

**False negative**: there is an attack but the system generated no alert. This is the most dangerous outcome: the attacker is invisible.

False positives waste analyst time. False negatives let attackers succeed. Tuning rules, adding context and enriching alerts with additional data (MITRE ATT&CK mappings, threat intelligence, asset criticality) help reduce both.

Escalating an alert is not a failure. It means passing the case to someone with more context, together with organized evidence. Dismissing an alert without evidence, on the other hand, is the decision that creates false negatives.


## 9. Correlation, indicators of compromise and MITRE ATT&CK

### 9.1 Correlation

A single event whispers. Correlated events speak clearly. Correlation means linking events from different sources by a shared attribute (the same IP, the same user account, the same machine) within a time window. SSH failures, then a successful login, then a new account: each event alone might be routine. The sequence is the signal.

### 9.2 Indicators of compromise (IoCs)

IoCs are technical artifacts left behind by an attacker: IP addresses, domain names, file hashes, newly created accounts, registry keys. They are useful for searching and for sharing threat intelligence between organizations.

IoCs have a limitation: they change quickly. An attacker can switch IP addresses in minutes and recompile malware to change its hash. Detecting IoCs catches known threats but misses new ones.

### 9.3 MITRE ATT&CK

MITRE ATT&CK is a public knowledge base of adversary tactics and techniques observed in real attacks. It gives security teams a common language to describe what they see.

ATT&CK organizes attacker behaviour into 14 tactics (the "why") and hundreds of techniques (the "how"). Each technique has an ID. For the payment server scenario used throughout this module:

| ATT&CK ID | Technique | What it describes |
|-----------|-----------|-------------------|
| T1110 | Brute Force | Guessing passwords through repeated attempts |
| T1078 | Valid Accounts | Using legitimate credentials after compromising them |
| T1136 | Create Account | Creating a new local account for persistence |
| T1053.003 | Scheduled Task/Job: Cron | Modifying cron to maintain access |
| T1071 | Application Layer Protocol | Using standard protocols (HTTPS) for command and control |
| T1621 | Multi-Factor Authentication Request Generation | Bombarding a user with MFA prompts until they approve (MFA fatigue) |
| T1567 | Exfiltration Over Web Service | Sending stolen data to a cloud storage service |

The difference between IoCs and ATT&CK techniques matters for detection strategy. IoCs describe what the attacker left behind (an IP, a hash). Techniques describe how the attacker behaves (brute forcing, creating accounts, modifying cron). Behaviours are harder for the attacker to change than artifacts, which means behaviour-based detections last longer.


## 10. The SOC: Security Operations Center

A SIEM is a technology. A SOC is the team and process that uses it. The SIEM collects, normalizes, correlates and alerts. The SOC investigates, confirms and responds.

SOC teams are typically organized in three tiers:

**Tier 1 (Triage)**: validates incoming alerts, separates noise from signal, opens cases, and escalates with organized evidence. This is where most security careers begin and where analysts learn to read signals.

**Tier 2 (Investigation)**: performs deeper analysis, correlates events across sources, measures the impact of a confirmed incident, and coordinates containment actions.

**Tier 3 (Threat hunting and engineering)**: proactively searches for threats that evaded existing rules, writes new detection rules, performs forensic analysis and reverse-engineers malware.

The distinction matters: a SIEM without analysts is a database of logs that nobody reads. A SOC without a SIEM is a team that has to check each system manually. Both are needed.


## 11. Wazuh: the lab platform

Wazuh is an open-source security monitoring platform that combines SIEM and XDR capabilities. It is free, widely adopted, and serves as the lab tool for this module.

### 11.1 The four components

Wazuh has four components, each with a distinct role in the detection pipeline:

**Wazuh Agent**: the sensor. Installed on each monitored server or workstation, it reads local logs (auth.log on Linux, the Security register on Windows), monitors file integrity, detects vulnerabilities in installed software, and sends everything to the server. Communication uses port 1514/TCP (events) and 1515/TCP (initial registration), encrypted.

**Wazuh Server (Manager)**: the brain. Receives events from all agents, interprets each line and compares it against detection rules. When a rule matches, it creates an alert. The server also coordinates agent configuration and active responses.

**Wazuh Indexer**: the archive. Stores events and alerts in an indexed format so that any search returns results in seconds. Without the indexer, historical investigation would require parsing raw log files.

**Wazuh Dashboard**: the analyst's window. A web interface where analysts search, filter, visualize and investigate the events and alerts that the other three components prepared.

In short: the agent sees, the server thinks, the indexer remembers, and the dashboard shows.

### 11.2 Rules and alert levels

Wazuh ships with thousands of built-in rules in `/var/ossec/ruleset/rules/`. These cover common patterns: failed SSH authentication, new user accounts, file changes, service installations. They should not be edited because updates overwrite them.

Custom rules go in `/var/ossec/etc/rules/local_rules.xml`, using rule IDs between 100000 and 120000. Custom rules are where the team adapts detection to its own environment. For example, a rule that fires when SSH login succeeds from outside the internal network, during off-hours:

```xml
<group name="local,sshd,">
  <rule id="100100" level="12">
    <if_sid>5715</if_sid>
    <srcip>!10.0.0.0/8</srcip>
    <time>10 pm - 6 am</time>
    <description>SSH: login from external IP during
      off-hours</description>
    <mitre><id>T1078</id></mitre>
  </rule>
</group>
```

This rule builds on top of rule 5715 (SSH authentication success), adding business context: the source must be outside the internal range, and the time must be between 22:00 and 06:00. The `mitre` tag maps the alert to ATT&CK technique T1078 (Valid Accounts).

Alert levels range from 0 to 15. The higher the level, the more urgent the alert:

| Level | Meaning | Example |
|-------|---------|---------|
| 2 | System notification, low priority | System status messages |
| 3 | Successful or authorized event | 5715: successful SSH login |
| 5 | User-generated error | 5716: wrong SSH password |
| 7 | Match on a suspicious pattern | 550: monitored file changed |
| 8 | First-time event | 5902: new user created |
| 10 | Multiple errors from the same user | 5720: multiple SSH authentication failures |
| 11 | Integrity check warning | Modified binaries or rootkit indicators |
| 12 | High-importance event | 100100: the custom off-hours rule above |
| 13 to 15 | Unusual error, severe event, severe attack | Immediate action required |

By default, only events at level 3 or above generate alerts. The threshold is configurable in `ossec.conf` (the `log_alert_level` setting). The same activity escalates in severity as it repeats or as context makes it more suspicious: a single wrong password is level 5; many wrong passwords are level 10; a successful login from outside the network at 2 AM is level 12.

Rules are tested with `/var/ossec/bin/wazuh-logtest` and applied by restarting the manager: `sudo systemctl restart wazuh-manager`.

### 11.3 File Integrity Monitoring (FIM)

FIM is one of Wazuh's most practical capabilities. It monitors files and directories for changes and generates alerts when it detects modifications. This matters because many attacks involve changing configuration files, adding backdoors, or modifying system binaries.

Wazuh calculates hashes (SHA-256, MD5) of monitored files and compares them periodically, or in real time if configured. Any change triggers an alert with details about what was modified, including the actual content difference when `report_changes` is enabled.

Configuration in the agent's `ossec.conf`:

```xml
<directories realtime="yes" report_changes="yes">/etc/lab</directories>
```

FIM does not know whether a change is authorized or malicious. It reports the fact that something changed. The analyst determines whether the change was part of an approved maintenance window or a sign of compromise.


## 12. Incident response

When a confirmed incident occurs, the response follows a structured process, not an improvised reaction. The goal is to contain the damage, preserve evidence, and restore operations while learning from what happened.

NIST SP 800-61 Rev. 3 (2025) organizes incident response into six phases:

### 12.1 Preparation

Before any incident occurs: establish playbooks, define roles, identify escalation contacts, ensure logging is active and backups are tested. An organization that waits for an incident to figure out its response process has already lost time it cannot recover.

### 12.2 Identification and analysis

Determine what happened, when it started, what systems are affected, and how severe it is. This is where the detection chain (section 8) ends and the response begins.

### 12.3 Containment

Stop the attacker from doing more damage without destroying evidence or disrupting the business more than necessary. Common containment actions include blocking the attacker's IP, disabling compromised accounts, and isolating affected servers from the network.

Containment decisions must balance security and business impact. Pulling the power cable from a payment server stops the attacker immediately, but it also destroys volatile memory (where evidence lives) and halts payments (which costs the business money every minute).

### 12.4 Eradication

Remove the attacker's foothold. Delete the accounts they created, undo configuration changes, remove backdoors, patch the vulnerability that allowed entry. Re-scan to confirm everything is clean.

### 12.5 Recovery

Restore affected systems to normal operation with enhanced monitoring in place. Verify that services are running correctly and that the attacker has not re-entered.

### 12.6 Lessons learned

After the incident is closed: document what happened, what worked, what failed, and what needs to change. Why was SSH exposed to the internet without MFA? Why did it take four hours to detect the breach? What rule was missing from the SIEM?

Lessons learned feed back into preparation (phase 1), closing the loop. An organization that does not learn from its incidents is condemned to repeat them.

### 12.7 What separates a good response from a bad one

The first action in an incident is rarely technical. It is coordination.

**Preserve**: capture volatile memory before powering off. Copy logs to a secure location. Record every action with timestamp and author. Maintain chain of custody for evidence.

**Communicate**: notify the incident response lead and the system owner. Escalate to management, legal, compliance and data protection as required. If email is compromised, use an alternative channel.

**Coordinate**: one person leads and makes decisions. Roles are clear: who investigates, who contains, who communicates externally. Containment decisions are agreed with the business. Everything is documented for the post-incident review.


## 13. Case study: the payment server scenario

Throughout this module, a single scenario illustrates every concept. Here is the complete timeline:

| Time | Source | Event |
|------|--------|-------|
| 02:05 to 02:14 | NDZ-SRV-PAG | 312 SSH authentication failures for "operador" and other accounts, source 203.0.113.45 |
| 02:14:02 | NDZ-SRV-PAG | Successful SSH login: account "operador", source 203.0.113.45 |
| 02:15:40 | NDZ-SRV-PAG | sudo command executed by "operador" |
| 02:16:10 | NDZ-SRV-PAG | New local account created: "suporte2" |
| 02:17:55 | NDZ-SRV-PAG | FIM alert: /etc/crontab modified |
| 02:19:30 | Firewall | Outbound connection from NDZ-SRV-PAG to 198.51.100.23:443, no prior history |

Context: the "operador" account belongs to a vendor. Normal access is during business hours only, through the VPN. NDZ-SRV-PAG is the payment server.

**Analysis**: a brute force attack (T1110) succeeded after 312 attempts. The attacker used the compromised credentials (T1078), escalated privileges with sudo, created a persistence account "suporte2" (T1136), modified cron for scheduled persistence (T1053.003), and established an outbound connection to an unfamiliar IP (T1071).

**What is still unknown**: what the sudo command did, what the cron modification contains, whether there was lateral movement, and whether data was exfiltrated.

**Severity**: critical. The compromised system is a payment server, and there are signs of persistence.

**Response**: escalate immediately to Tier 2 and the incident response lead. Contain by blocking the source IP, disabling the "operador" and "suporte2" accounts, and isolating the server from the network. Preserve logs and volatile memory before any further action.

**Root cause questions for lessons learned**: why was SSH open to the internet instead of restricted to VPN? Why was MFA not enforced on remote access to a critical server?


## 14. MFA fatigue: a modern attack pattern

A second scenario from the module illustrates a different attack path:

At 03:12, the VPN logs show nine rejected MFA approval requests for the account "m.cossa" (Treasury department) in six minutes. The tenth is approved. A login follows from an IP address never seen before. Over the next 20 minutes, the account accesses 2,340 files in the Treasury/Clients folder (the daily average for this account is 15). At 03:33, the VPN session sends 1.8 GB to a personal cloud storage service.

**ATT&CK mapping**: T1621 (MFA fatigue), T1078 (Valid Accounts), T1567 (Exfiltration Over Web Service).

**What happened**: the attacker had the password (likely from phishing or a credential dump) and bombarded the user with MFA push notifications until the user, exhausted or confused, approved one.

**What would have prevented it**: MFA with number matching (the user must type a code shown on the login screen, not just press "approve"), combined with alerts on multiple MFA rejections in a short window.

**Response**: treat as a probable incident. Terminate all sessions for the account, reset credentials, block the destination cloud service, preserve logs, and involve data protection because customer data was likely exfiltrated.


## 15. The bigger picture

The SIEM is one piece of defensive security, not the whole. Mapping the full scope to the NIST CSF 2.0 functions:

**Govern**: policies, risk management, security awareness, regulatory compliance (Lab 06).

**Protect**: identity and access management, MFA, privileged access management, hardening (Lab 02), vulnerability management and patching (Lab 03), network security, endpoint security, encryption and data protection.

**Detect**: SOC and SIEM operations (this lab), EDR, threat hunting, threat intelligence.

**Respond**: incident response, forensic analysis, communication and coordination.

**Recover**: tested backups, business continuity planning, lessons learned.

This lab trained one part: seeing and interpreting. Protecting, responding and recovering are equally part of defensive security, and each is a career in its own right.

---

## 16. Practical lab: detecting an attack with Wazuh

Sections 1 to 15 built the theory: what logs are, how a SIEM turns them into alerts, how a SOC works, and what the detection chain looks like. This is where it becomes hands-on. In this lab you stand up a working SIEM, then attack the machine it monitors and watch what the SIEM does and does not see.

The exercise is deliberately two-sided. You play both roles: first the defender who builds and tunes the monitoring, then the attacker who runs a sequence of techniques against the monitored host. The point is not the attacks themselves (Lab 04 covered offensive technique in depth) but what each one leaves behind in the logs: which rule fires, at what level, and what an analyst should do about it.

The platform is Wazuh (section 11), installed all-in-one: indexer, server and dashboard on a single machine.

### 16.1 The environment

Two virtual machines on an isolated KVM/libvirt network (the virt-manager default, `virbr0`). They reach each other and nothing else; no internet access is needed once the software is installed.

| Machine | Role | Operating system | IP address |
|---------|------|------------------|------------|
| Base | Monitored server and SIEM | Ubuntu Server 24.04 LTS | 192.168.122.25 |
| Attacker | Offensive toolkit | Kali Linux | 192.168.122.213 |

The base runs the SIEM and is also the machine being monitored. Wazuh watches the host it runs on as agent `000` (the manager's own local agent), so no separate agent install is needed to monitor the base itself. Everything the attacker does against 192.168.122.25 should, in principle, leave a trace that the local agent reads and the server evaluates.

A note on the version. This lab uses Wazuh 4.14. A few defaults changed from older guides; where that matters, section 17.5 records what broke and how it was fixed.

### 16.2 What we build

- A Wazuh all-in-one install (indexer, server, dashboard).
- A deliberately weak bait account (`estagiario`) with a guessable password, to give the brute-force attack something to find.
- Apache, with its access log fed into Wazuh so web attacks become events.
- File Integrity Monitoring (FIM) over `/etc` in real time, so changes to system files alert immediately instead of on the default 12-hour cycle.

Once that is in place, the attacker runs six missions against the base, and the rest of the lab reads the results.

---

## 17. Building the SIEM

### 17.1 Installing Wazuh all-in-one

The base VM was created in virt-manager with enough resources for the indexer and dashboard to run comfortably (80 GB disk, 8 GB RAM, 6 vCPU). Wazuh's official installation assistant puts all three components on one machine in a single run:

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

The `-a` flag means "all-in-one." When it finishes, the assistant prints the dashboard URL and the generated `admin` password. Save that password; it is shown once.

![Wazuh installation finished: the assistant confirms completion and prints the dashboard address and admin credentials](images/wazuh-install-finished.png)

The dashboard is now reachable at `https://<base-ip>:443`.

### 17.2 Creating the bait account

A brute-force attack needs a target account that exists and has a weak password. Create one:

```bash
sudo adduser estagiario
```

Give it a weak, guessable password on purpose; this account exists only to be attacked in the lab. In a real environment this is exactly the kind of account that gets compromised: a low-privilege user with a password that appears in common wordlists.

![Creating the bait account estagiario](images/bait-account-estagiario.png)

Note that `estagiario` is a normal user with no `sudo` rights. That detail matters in mission 6.

### 17.3 Feeding Apache logs into Wazuh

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

(This exact `log_format` value caused a problem on Wazuh 4.14, resolved in section 17.5.)

### 17.4 File Integrity Monitoring in real time

FIM (section 11.3) watches files for changes. By default it checks every 12 hours, which is far too slow to catch an attacker editing a config file during an intrusion. In the `<syscheck>` block of `ossec.conf`, add `realtime="yes"` to the directories line that covers `/etc`:

```xml
<directories realtime="yes" check_all="yes">/etc,/usr/bin,/usr/sbin</directories>
```

![The syscheck block with real-time monitoring enabled on /etc](images/ossec-syscheck-realtime.png)

Now any change under `/etc` (a new cron entry, an edited `hosts` file, a modified password file) raises an alert within seconds instead of hours.

### 17.5 Two problems and how they were fixed

Real setups rarely go cleanly the first time. Two issues came up, and both are worth recording because they are the kind of thing that stops a SIEM from starting at all.

**The disk filled during installation.** Ubuntu Server with LVM assigns, by default, only about half the disk to the `ubuntu-lv` logical volume. On a small disk that leaves too little room, and the Wazuh install fails partway through the Filebeat step with `dpkg-deb: error: paste subprocess was killed by signal (Broken pipe)`, a generic "out of space" symptom. The fix was to give the VM a larger disk (80 GB) and, during the Ubuntu install, expand `ubuntu-lv` to use the whole volume instead of accepting the default. Wazuh then installed without errors.

**The `apache` log format was rejected.** With the `localfile` block from section 17.3 in place, the manager refused to start:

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

### 17.6 Confirming the manager is healthy

After fixing the config, restart the manager and check it:

```bash
sudo systemctl restart wazuh-manager
sudo systemctl status wazuh-manager
```

![The wazuh-manager service active and running, with all modules loaded and no errors](images/wazuh-manager-active.png)

Look for `active (running)` and `status=0/SUCCESS`, and for the full set of processes started: `wazuh-authd`, `wazuh-db`, `wazuh-analysisd`, `wazuh-syscheckd`, `wazuh-remoted`, `wazuh-logcollector`, `wazuh-monitord`, `wazuh-modulesd`. If any of those are missing, a rule or config block is wrong and some detection is silently off.

### 17.7 The dashboard

Log in to the dashboard at `https://192.168.122.25` with the `admin` credentials from the install. The overview shows the alert summary for the base, bucketed by severity: the same 0-to-15 scale from section 11.2, grouped into critical (15), high (12 to 14), medium (7 to 11) and low (0 to 6).

![The Wazuh dashboard overview with the base's alert summary by severity](images/wazuh-dashboard-overview.png)

This is the analyst's window (section 11.1): the agent sees, the server thinks, the indexer remembers, and this is where it is shown. From here on, every mission is judged by what appears here.

### 17.8 Preparing the attacker

From the Kali machine, confirm the base is reachable before starting. `nc` (netcat) is enough to check that the SSH port is open:

```bash
nc -zv 192.168.122.25 22
```

![netcat confirms port 22 (SSH) on the base is open](images/attacker-nc-port22.png)

With the port open and the SIEM watching, the attack can begin.

---

## 18. The six missions

The attacker runs six missions against the base, in order, each exercising a different technique and a different part of the detection surface. They are named in the CTF style of Lab 04, but here the goal is the opposite: not to see how far the attack gets, but to see what the defender catches.

| Mission | Technique | What it tests |
|---------|-----------|---------------|
| 1. Eyes on target | Port and service scan | Whether a host-based SIEM sees network reconnaissance |
| 2. Knock on every door | SSH brute force, generic user list | Detection of failed authentication at volume |
| 3. The right key | SSH brute force, targeted at the bait account | The jump from alert to incident |
| 4. Treasure map | Web directory enumeration | Turning Apache logs into events |
| 5. Poison in the URL | SQLi, XSS and path traversal attempts | Web attack signatures |
| 6. Stay for dinner | Persistence via a new account and host-file edit | Privilege boundaries and FIM |

### 18.1 Mission 1 — Eyes on target (reconnaissance)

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

And here is the first lesson of the lab: **the scan generated no alert.** Nothing appeared in the dashboard. This is covered in full in section 20, but the short version is that Wazuh is a host-based system. It reads the machine's own logs, and a port scan that never completes a connection writes nothing to those logs. Section 20 names the tool that would have caught it.

### 18.2 Mission 2 — Knock on every door (untargeted brute force)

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

### 18.3 Mission 3 — The right key (targeted brute force)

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

Mission 2 and mission 3 use the same technique. The difference is the outcome, and that difference is the whole point of section 20's first question.

### 18.4 Mission 4 — Treasure map (web enumeration)

With SSH handled, the attacker turns to the web server, enumerating directories with gobuster and scanning with nikto:

```bash
gobuster dir -u http://192.168.122.25 -w /usr/share/wordlists/dirb/common.txt
```

![Gobuster enumerates directories on the web server](images/mission4-gobuster.png)

Gobuster sends 4,613 requests, each one a GET for a candidate path. Most return 404; a few return 403 (`.htaccess`, `.htpasswd`, `server-status`) and `index.html` returns 200. A follow-up nikto scan reports the server version and missing security headers:

![Nikto reports the Apache version and missing security headers](images/mission4-nikto.png)

Because the Apache access log is wired into Wazuh (section 17.3), this flood of requests becomes events:

| Detection | Value |
|-----------|-------|
| Alert | Yes |
| Rule (level) | 31101 (5) |
| MITRE ATT&CK | T1595.003 (Active Scanning: Wordlist Scanning) |
| Recommended action | Deploy a WAF and rate-limit requests in Apache |

### 18.5 Mission 5 — Poison in the URL (injection attempts)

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

### 18.6 Mission 6 — Stay for dinner (persistence attempt)

The final mission tries to establish persistence: create a backdoor account and point a hostname at an attacker-controlled address. From the `estagiario` session:

```bash
sudo useradd -m suporte_ti
echo "10.10.10.10 actualizacoes" | sudo tee -a /etc/hosts
```

![Both persistence commands are refused: estagiario is not in the sudoers file](images/mission6-sudo-denied.png)

Both commands are refused: `estagiario is not in the sudoers file`. The bait account is an ordinary user with no administrative rights (section 17.2), so it cannot create accounts or edit `/etc/hosts`. The backdoor was never created and the host file was never changed.

But the attempt is not invisible. Every `sudo` call by a user who is not authorized is logged, and that log line is detectable:

| Detection | Value |
|-----------|-------|
| Alert | Yes (the attempt; the action was denied) |
| Rule (level) | sudo (5) |
| MITRE ATT&CK | T1548 (Abuse Elevation Control Mechanism) |
| Recommended action | Watch sudo attempts and account creation; keep FIM running |

This is least privilege doing its job: the technique failed not because it was detected and blocked in flight, but because the account never had the rights to begin with. Defense in depth (section 6) means the attacker has to beat more than one control.

---

## 19. Reading the detections

### 19.1 The detection summary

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

### 19.2 The threat-hunting view

The Threat Hunting panel, filtered to the base (`agent.id: 000`), aggregates the whole attack window:

![Threat Hunting panel: 11,831 events, 4 alerts at level 12 or above, 653 authentication failures, 18 successes, and the most frequent MITRE techniques](images/threat-hunting-overview.png)

The numbers tell the funnel from section 3 at a glance:

- **11,831 events** total in the window: the raw material, almost all of it noise.
- **653 authentication failures** against **18 successes**: the brute-force missions stand out in that ratio.
- **4 alerts at level 12 or above**: the handful that actually demand attention.

The Top MITRE ATT&CK chart maps those events back to technique names — Vulnerability Scanning, Password Guessing, SSH, Exploit Public-Facing Application, Brute Force — turning thousands of log lines into the attacker's behaviour described in a common language (section 9.3).

### 19.3 The attack timeline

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

## 20. Analyst response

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

- **SSH key-only authentication.** Setting `PasswordAuthentication no` in `sshd_config` (Lab 02, section 7.3) eliminates password brute force entirely: missions 2 and 3 both become impossible.
- **fail2ban.** Automatically blocking an IP after a few failed logins would have ended mission 2 long before its 175th attempt, and denied mission 3 the chance to keep guessing.
- **A web application firewall.** A WAF such as ModSecurity would have blocked the SQLi, XSS and traversal payloads of mission 5 before they reached Apache.

None of these is exotic. Each is a layer from the defense-in-depth model (section 6), and the attack succeeded as far as it did only where a layer was missing.

### 20.1 Source logs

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

### 20.2 What the lab did and did not show

Five of the six missions produced visible alerts in the dashboard. Mission 1 did not, and that is the expected behaviour of a host-based system, explained above; the absence of an alert is itself a finding worth writing down.

Mission 6 did not reach its objective. The persistence commands were run from the unprivileged `estagiario` session and the system refused them, so no backdoor account was created and `/etc/hosts` was never modified. The attempt still left detectable `sudo` records, so even a blocked action produced evidence.

One extension was left for later: an *active response*, configuring Wazuh to block the attacker's IP automatically when the brute-force rule fires, closing the loop from detection to containment without waiting for an analyst. The rules and evidence to build it are all here; wiring up the automated block is the natural next step.

The whole exercise ran in an isolated KVM/libvirt environment with no route to the outside. The two machines talked only to each other, which is the right way to practise an attack: real techniques, real detections, zero blast radius.


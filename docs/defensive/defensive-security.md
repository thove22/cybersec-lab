# Defensive Security

## Overview

The penetration-testing topic put you on the attacker's side: scanning, exploiting, escalating. This topic switches perspective. Defensive security is the set of people, processes and technologies that prevent, detect, respond to and recover from attacks. The attacker needs every step to go right. The defender only needs to see one of those steps to get a chance at stopping it.

These notes cover what defenders actually do: how logs work, how they are collected and correlated, how a SIEM turns millions of raw lines into actionable alerts, how a SOC operates, and what incident response looks like when something gets through. The hands-on companion, where a Wazuh SIEM is built and an attack is run against the host it monitors, is the **Wazuh detection lab** in `labs/defensive/`.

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

The NIST Cybersecurity Framework 2.0 organizes cybersecurity into six functions: Govern, Identify, Protect, Detect, Respond and Recover. Defensive security touches all six, but this module focuses on Detect and Respond, the two functions that deal with finding attacks in progress and acting on them.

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

**Applications**: internet banking portals, APIs, payment systems, core banking applications. Vulnerabilities in application code (the vulnerability-management topic) provide entry points that network controls cannot block.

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

**Endpoints**: operating system hardening (the operating-systems topic), antivirus, EDR (Endpoint Detection and Response). These protect individual machines.

**Applications**: vulnerability management (the vulnerability-management topic), secure coding practices, access controls within applications.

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

Every control in this table appears elsewhere in this collection. Hardening belongs to the operating-systems topic. Vulnerability management is its own topic. The penetration-testing topic demonstrated how an attacker exploits these gaps. Defensive security ties them together: monitoring is what tells you when the other controls have failed.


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

**Govern**: policies, risk management, security awareness, regulatory compliance.

**Protect**: identity and access management, MFA, privileged access management, hardening (the operating-systems topic), vulnerability management and patching (the vulnerability-management topic), network security, endpoint security, encryption and data protection.

**Detect**: SOC and SIEM operations (this lab), EDR, threat hunting, threat intelligence.

**Respond**: incident response, forensic analysis, communication and coordination.

**Recover**: tested backups, business continuity planning, lessons learned.

These notes trained one part: seeing and interpreting. Protecting, responding and recovering are equally part of defensive security, and each is a career in its own right.

The **Wazuh detection lab** (`labs/defensive/`) is where this becomes concrete: you build the SIEM, run a sequence of attacks against the host it watches, and read what it does, and does not, detect.


# Wazuh lab — attacker scripts

`attacker-missions.sh` collects the six "attacker" missions from the
defensive-security lab into one runnable script. You run it from the **Kali
attacker VM** against the **monitored base**, and then read what the Wazuh SIEM
detected.

Companion walkthrough: [`labs/defensive/wazuh-detection-lab.md`](../../labs/defensive/wazuh-detection-lab.md)

## Authorized lab use only

Reconnaissance, brute forcing and web-injection against systems you do not own
are illegal in most places. This script exists for a self-contained lab network
with machines you control, and nothing else. Read it before running it.

## Usage

```bash
chmod +x attacker-missions.sh

# All six missions against the default target (192.168.122.25):
./attacker-missions.sh

# All missions against a specific target:
./attacker-missions.sh 10.0.0.5 all

# A single mission (1-6):
./attacker-missions.sh 10.0.0.5 3
```

## The missions

| # | Name | Technique | MITRE |
|---|------|-----------|-------|
| 1 | Eyes on target | Port and service scan (nmap) | T1046 |
| 2 | Knock on every door | Untargeted SSH brute force (hydra) | T1110.001 |
| 3 | The right key | Targeted brute force of the bait account | T1110.001, T1078 |
| 4 | Treasure map | Web directory enumeration (gobuster, nikto) | T1595.003 |
| 5 | Poison in the URL | SQLi / XSS / path-traversal attempts (curl) | T1190 |
| 6 | Stay for dinner | Persistence attempt (denied by least privilege) | T1548 |

Mission 1 is expected to produce **no** alert: Wazuh is host-based and a port
scan leaves nothing in the host's logs. Mission 6's commands are expected to be
**refused**; run them inside an SSH session as the bait account on the base.

## Expected tools

`nmap`, `hydra`, `gobuster`, `nikto`, `curl` (all present on a default Kali
install). The script checks for each tool before using it and skips any that
are missing.

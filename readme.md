# Log Analysis and Attack Detection Lab
**Bincom Dev Center — Cybersecurity Trainee Program**
**Assignment 4 | June 16, 2026**
**Prepared by: Babatomiwa Israel Joshua**

---

## Overview

This lab demonstrates SSH brute-force attack simulation, real-time detection using Wazuh SIEM, and AI risk assessment on an adversarial machine learning tool. The project covers core SOC analyst skills including log analysis, alert triage, MITRE ATT&CK mapping, and AI security risk evaluation.

---

## Lab Environment

| Component | Details |
|-----------|---------|
| Hypervisor | VMware Workstation (Windows Host) |
| Attacker Machine | Kali Linux — IP: 192.168.14.132 |
| Victim/Defender Machine | Ubuntu 24.04.4 LTS — IP: 192.168.14.134 |
| SIEM Platform | Wazuh v4.14.5 |
| Attack Tool | Hydra v9.7 (THC-Hydra) |
| Wordlist | /usr/share/wordlists/rockyou.txt (14,344,399 entries) |
| Target Service | SSH (Port 22) |
| Network Subnet | 192.168.14.0/24 |

---

## Objectives

- Deploy and configure a SIEM platform for log collection and analysis
- Simulate a brute-force SSH attack using Hydra from Kali Linux
- Detect and analyze the attack using Wazuh SIEM
- Map detected activity to the MITRE ATT&CK framework
- Perform an AI risk assessment on an adversarial machine learning tool

---

## Tools and Technologies

**Attack**
- Hydra v9.7 — parallelized network login cracker
- rockyou.txt wordlist

**Defense and Detection**
- Wazuh v4.14.5 — SIEM and XDR platform
- Ubuntu auth.log — primary log source
- Wazuh Threat Hunting dashboard

**Frameworks**
- MITRE ATT&CK
- PICERL Incident Response Framework
- NIST 800-53
- GDPR / HIPAA / PCI DSS

---

## Part 1 — SSH Brute-Force Attack Simulation

### Attack Command

```bash
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://192.168.14.134 -t 4 -V
```

### Parameter Breakdown

| Parameter | Description |
|-----------|-------------|
| -l root | Target username |
| -P rockyou.txt | Password wordlist |
| ssh://192.168.14.134 | Target protocol and IP |
| -t 4 | 4 parallel threads |
| -V | Verbose output |

### Attack Timeline

| Time (WAT) | Event |
|------------|-------|
| 05:29:00 | Hydra attack initiated from Kali (192.168.14.132) |
| 05:29:16 | First Wazuh alerts triggered (rule 5760) |
| 06:05:00 | Peak attack intensity — 800+ events per minute |
| 06:26:54 | Sample log: Failed password for root from 192.168.14.132 port 33216 |
| 06:35:00 | Observation period ended — 2,651 total alerts recorded |

---

## Part 2 — Wazuh SIEM Detection

### Alerts Generated

| Rule ID | Description | Severity Level |
|---------|-------------|----------------|
| 5760 | sshd: authentication failed | 5 |
| 5503 | PAM: User login failed | 5 |
| 2501 | syslog: User authentication failure | 5 |
| 5551 | Maximum authentication attempts exceeded | 10 |

**Total Alerts:** 2,651 hits recorded in the Wazuh Threat Hunting dashboard within approximately one hour.

### MITRE ATT&CK Mapping

| Technique ID | Name | Tactic |
|--------------|------|--------|
| T1110.001 | Brute Force: Password Guessing | Credential Access |
| T1021.004 | Remote Services: SSH | Lateral Movement |

### Key Alert Fields (from Wazuh Document Details)

```
agent.name:       baba-VMware-Virtual-Platform
data.srcip:       192.168.14.132
data.dstuser:     root
data.srcport:     33216
decoder.name:     sshd
location:         /var/log/auth.log
rule.id:          5760
rule.level:       5
rule.groups:      syslog, sshd, authentication_failed
rule.mitre.id:    T1110.001, T1021.004
rule.mitre.tactic: Credential Access, Lateral Movement
rule.nist_800_53: AU.14, AC.7
rule.pci_dss:     10.2.4, 10.2.5
```

---

## Part 3 — AI Risk Assessment

### Tool Assessed: Adversarial Robustness Toolbox (ART)

IBM Research's Adversarial Robustness Toolbox (ART) is an open-source Python library for evaluating and hardening machine learning models against adversarial attacks. It was selected for this assessment as a realistic, production-grade dual-use adversarial ML tool.

**Repository:** https://github.com/Trusted-AI/adversarial-robustness-toolbox

### Risk Summary

| Risk Category | Risk Level |
|---------------|------------|
| Misuse Potential | HIGH |
| Model Inversion | HIGH |
| Data Poisoning | CRITICAL |
| Privacy Leakage | HIGH |
| Hallucinations | MEDIUM |
| Service Abuse | HIGH |
| Prompt Injection (indirect) | MEDIUM |

### Key Findings

- ART contains functional implementations of FGSM, PGD, C&W, DeepFool, and model extraction attacks
- Data poisoning via ART's backdoor attack modules poses critical risk to ML pipelines
- Model inversion and membership inference attacks threaten GDPR and HIPAA compliance
- Service abuse through model extraction can result in intellectual property theft
- ART's NLP adversarial attack techniques are conceptually related to prompt injection strategies

---

## Deliverables

| Deliverable | File | Description |
|-------------|------|-------------|
| SIEM Dashboard Screenshot | Screenshots folder | Wazuh Threat Hunting — 2,651 SSH brute-force alerts |
| Incident Analysis Report | Incident_Analysis_Report_INC-2026-002.docx | Full incident report using PICERL framework |
| AI Risk Assessment Report | AI_Risk_Assessment_ART_2026.docx | AI risk assessment on IBM ART adversarial ML tool |

---

## Incident Response Summary (PICERL)

**Preparation** — Wazuh deployed and configured; SSH service active on victim machine; auth.log monitored.

**Identification** — Rule 5760 triggered within seconds; 2,651 alerts confirmed sustained brute-force from 192.168.14.132.

**Containment** — Block attacker IP at firewall; disable password-based SSH authentication; enforce key-based auth.

**Eradication** — Audit auth.log for successful logins; scan for indicators of compromise; harden SSH configuration.

**Recovery** — Restore hardened SSH baseline; verify Wazuh agent integrity; monitor for repeat attempts.

**Lessons Learned** — Wazuh detected the attack in real time; root SSH login should be disabled in all production systems; automated active response (fail2ban) would further reduce attack surface.

---

## Hardening Recommendations

- Disable root SSH login: set `PermitRootLogin no` in `/etc/ssh/sshd_config`
- Enforce SSH key-based authentication only: set `PasswordAuthentication no`
- Deploy fail2ban integrated with Wazuh active response
- Restrict SSH access to known IP ranges via firewall rules
- Enable Wazuh email or Slack alerts for rule level 10 and above events
- Integrate AI model monitoring into SIEM dashboards for adversarial ML detection

---

## References

- Wazuh Documentation: https://documentation.wazuh.com
- MITRE ATT&CK T1110.001: https://attack.mitre.org/techniques/T1110/001/
- MITRE ATT&CK T1021.004: https://attack.mitre.org/techniques/T1021/004/
- IBM ART Repository: https://github.com/Trusted-AI/adversarial-robustness-toolbox
- MITRE ATLAS (Adversarial Threat Landscape for AI Systems): https://atlas.mitre.org
- NIST AI Risk Management Framework: https://airc.nist.gov/RMF
- THC-Hydra: https://github.com/vanhauser-thc/thc-hydra

---

## Author

**Babatomiwa Israel Joshua**
Cybersecurity Trainee — Bincom Dev Center
GitHub: https://github.com/Babatomiwa001
LinkedIn: https://linkedin.com/in/israel-joshua-572055153
Email: joshuaisraeltomiwa2003@gmail.com
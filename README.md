# Cyber Attack & Defense Labs

Hands-on attack and defense (purple team) labs using Kali Linux, Security Onion OS, and Elastic SIEM. Each lab documents the technique, the isolated lab setup, attack execution, resulting telemetry, and the detection logic or mitigation.

**Environment:** VMware Workstation · Kali Linux (Offensive and Defensive VMs) · Security Onion OS · Elastic SIEM · Ubuntu · Windows endpoints (planned) · MITRE ATT&CK

> **Ethics and scope:** All activity is performed in isolated virtual lab environments I designed and own, on Host-only or custom VMnets with no bridged access to production or third-party networks. No real targets, no unauthorized access, no weaponized payloads committed to this repository.

## Labs

| # | Lab | Topics | Status |
|---|---|---|---|
| 01 | MITRE ATT&CK & Adversary Emulation Fundamentals | Technique mapping, Atomic Red Team, Sysmon/Event Log telemetry | Planned |
| 02 | Linux Privilege Escalation & Hardening | Enumeration, sudo/SUID misconfigurations, hardening | Planned |
| 03 | Network Attacks & Defenses | ARP spoofing, VLAN hopping, port security, Wireshark, Security Onion alerts | Planned |
| 04 | Purple Team: Attack → Detection | Attack simulation, Elastic SIEM KQL detection rules, Security Onion correlation, alert triage | Planned |
| 05 | ICS/OT Security: Modbus/PLC Attacks & Defense | ISA/IEC 62443, OT monitoring, segmentation | Planned |

## Lab environment

| VM | Role |
|---|---|
| Kali Linux (Offensive) | Attack platform and adversary emulation |
| Kali Linux (Defensive) | Blue-team tooling and detection validation |
| Security Onion OS | Network security monitoring — Zeek, Suricata, IDS alerts |
| Elastic SIEM | Host/endpoint log analysis and detection engineering |
| Ubuntu | Supporting Linux lab host |
| Windows endpoints (planned) | Sysmon and Event Log telemetry |

All VMs run on **Host-only / custom VMnets**, never bridged. Snapshots are taken before each lab.

## Repository structure

```text
cyber-attack-defense-labs/
├── 01-mitre-attack-fundamentals/
│   ├── README.md
│   ├── lab-setup.md
│   ├── attack-steps.md
│   ├── detection/
│   ├── verification/
│   └── screenshots/
└── ...

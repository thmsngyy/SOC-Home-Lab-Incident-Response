# SOC Home Lab & Incident Response

A virtualized Security Operations Center (SOC) lab built to practice detection engineering and incident response. Attacks are launched from a Kali Linux VM against a Windows endpoint, detected by a Wazuh SIEM, then investigated and documented as incident reports.

> ⚠️ All activity in this lab happens in an isolated virtual network that I own and control. Nothing here targets real systems.

---

## Architecture

```mermaid
flowchart LR
    subgraph SOC-Lab["NAT Network: SOC-Lab (10.10.10.0/24)"]
        K["Kali Linux<br/>Attacker<br/>10.10.10.5"]
        W["Windows<br/>Endpoint + Wazuh Agent<br/>10.10.10.4"]
        S["Ubuntu Server<br/>Wazuh SIEM<br/>10.10.10.3"]
    end
    K -- attacks --> W
    W -- logs / alerts --> S
```

<!-- TODO: replace the X's with real IPs once VMs are built, or swap in a draw.io diagram -->

| Component | Role | OS / Version | Resources |
|---|---|---|---|
| Wazuh Server | SIEM, log analysis, alerting | Ubuntu Server 24.04.5 LTS | 4 CPU / 8 GB / 50 GB |
| Windows Endpoint | Victim machine, monitored by Wazuh agent + Sysmon | Windows 11 Enterprise Eval | 4 CPU / 6 GB / 80 GB |
| Kali Linux | Attacker machine | Kali Linux 2026.3 | 2 CPU / 4 GB |
| Host | Runs all VMs in VirtualBox 7.2.22 | Windows 11, 32 GB RAM | — |

---

## Skills Demonstrated

- SIEM deployment and configuration (Wazuh)
- Endpoint log collection and agent management
- Network segmentation with VirtualBox NAT networks
- Adversary simulation (TODO: list techniques as you complete them)
- Alert triage, log analysis, and incident investigation
- Incident documentation and reporting
- Mapping activity to MITRE ATT&CK
- Custom detection rule writing (TODO, if applicable)

---

## Setup Guides

1. [VirtualBox & Lab Network](setup/01-virtualbox-network.md)
2. [Wazuh Server](setup/02-wazuh-server.md)
3. [Windows Endpoint & Wazuh Agent](setup/03-windows-endpoint.md)
4. [Kali Attacker](setup/04-kali-attacker.md)

---

## Incidents

Each incident is documented using the **PICERL** model (Preparation, Identification, Containment, Eradication, Recovery, Lessons Learned). See the [incident report template](templates/incident-report-template.md).

| # | Incident | MITRE ATT&CK | Detected? | Report |
|---|---|---|---|---|
| IR-01 | RDP brute force and account compromise | T1110.001 | Yes (rule 60204) | [Report](incidents/IR-01-rdp-brute-force.md) |

---

## Custom Detections

<!-- TODO: list any custom Wazuh rules in /detections, what they catch, and why -->

_None yet._

---

## Key Takeaways

<!-- TODO: fill in at the end. What surprised you? What did Wazuh miss? What would you do differently in a real SOC? -->

---

## Tools

VirtualBox · Wazuh · Sysmon · Ubuntu Server · Windows · Kali Linux · Nmap · NetExec

# 🛡️ Full Security Simulation – Attack, Defend & Monitor

## 📌 Project Overview

This project demonstrates a complete cybersecurity security lifecycle:

**Build → Attack → Defend → Monitor → Respond**

The objective was to build a small-scale enterprise security environment, simulate attacks against vulnerable systems, implement defensive controls, monitor security events using a SIEM, and document the incident response process.

### Technologies Used

- Kali Linux
- DVWA
- Cowrie Honeypot
- Nmap
- Metasploit Framework
- Windows Firewall
- AWS EC2
- Elasticsearch
- Kibana / Elastic Stack

---

## 🌐 Network Architecture

The lab consisted of an attacker system, vulnerable targets, defensive controls, a honeypot, and a cloud-based SIEM environment.

<p align="center">
    <img src="image1.png">
</p>
---

## 🎯 Phase 1 – DVWA Deployment

DVWA was deployed as the intentionally vulnerable web application used for security testing.

The application provided a controlled environment where reconnaissance and attack techniques could be safely demonstrated.

### Evidence

<p align="center">
    <img src="image2.png">
</p>
---

## 🍯 Phase 2 – Cowrie Honeypot Deployment

Cowrie was deployed as an SSH honeypot to capture and record simulated attacker activity.

The honeypot recorded SSH interactions and commands executed during the security simulation.

Examples of commands observed included:

```bash
whoami
uname -a
ls
pwd
exit
```

Cowrie generated security logs including:

```text
cowrie.log
cowrie.json
```

### Evidence

<p align="center">
    <img src="image3a.png">
</p>
---

## 🔍 Phase 3 – Nmap Reconnaissance

Nmap was used from Kali Linux to perform reconnaissance against the authorized lab target.

The scan helped identify accessible ports and services and demonstrated how an attacker can discover the exposed attack surface of a system.

### Evidence

<p align="center">
    <img src="image4.png">
</p>
---

## ⚔️ Phase 4 – Metasploit Attack Simulation

Metasploit Framework was used to simulate attacker activity against the intentionally vulnerable lab environment.

The purpose of this stage was to demonstrate how information gathered during reconnaissance could be used during an attack.

All testing was performed within an authorized lab environment.

### Evidence

<p align="center">
    <img src="image5.png">
</p>
---

## 🧱 Phase 5 – Firewall Defense

A firewall was configured as the defensive control for the environment.

The firewall was used to restrict unwanted network traffic and reduce the exposed attack surface.

### Firewall Configuration

<p align="center">
    <img src="image6.png">
</p>
---
### Mitigation Evidence

After the defensive control was applied, additional testing was performed to verify the effect of the firewall rule.

<p align="center">
    <img src="image7.png">
</p>
---

## 📊 Phase 6 – SIEM Monitoring with Elastic Stack

A cloud-based security monitoring environment was hosted on AWS EC2.

The monitoring environment used:

- Elasticsearch
- Kibana
- Elastic Security

Security events generated during the simulation were analyzed using the Elastic Stack.

---

## 📥 Cowrie Log Collection

Cowrie generated structured security events containing information such as:

```text
@timestamp
event_type
source_ip
destination_ip
protocol
username
command
message
```

Selected security events were stored in the Elasticsearch index:

```text
cowrie-logs
```

---

## 🔎 Elasticsearch Log Search

The following query was used to retrieve Cowrie security events:

```json
GET cowrie-logs/_search
{
  "size": 20,
  "query": {
    "match_all": {}
  }
}
```

Elasticsearch returned:

```text
200 OK
```

The search confirmed that **4 Cowrie security events** were available for investigation.

### Evidence

<p align="center">
    <img src="image8.png">
</p>
---

## 🔬 Security Event Analysis

Individual Cowrie events were investigated inside Elasticsearch.

The captured events contained information including:

```text
event_type: cowrie.command.input
protocol: ssh
command: ls
message: Command executed inside Cowrie honeypot
```

This demonstrated that honeypot activity could be centrally stored and investigated through the SIEM environment.

### Evidence

<p align="center">
    <img src="image9.png">
</p>
---

## 🚨 Incident Analysis

The simulation produced several security-relevant activities.

| Activity | Detection Source | Security Significance |
|---|---|---|
| Network Reconnaissance | Nmap | Identified exposed services |
| Attack Simulation | Metasploit | Demonstrated potential exploitation |
| SSH Interaction | Cowrie | Captured attacker behavior |
| Command Execution | Cowrie Logs | Recorded honeypot interaction |
| Defensive Mitigation | Firewall | Restricted unwanted access |
| Centralized Monitoring | Elasticsearch/Kibana | Enabled investigation of security events |

---

## 🧯 Incident Response

### 1. Identification

Suspicious activity was identified through:

- Nmap reconnaissance results
- Metasploit activity
- Cowrie honeypot events
- Elasticsearch security logs

### 2. Containment

Firewall rules were used to restrict unwanted network access and reduce the exposed attack surface.

The honeypot provided an isolated environment for observing simulated attacker activity.

### 3. Eradication / Remediation

Recommended remediation actions included:

- Closing unnecessary ports
- Restricting remote access
- Applying security patches
- Removing vulnerable services from production systems
- Reviewing compromised credentials
- Checking systems for unauthorized changes

### 4. Recovery

After applying defensive controls, the environment was tested again to verify that unwanted access was restricted while legitimate services remained available.

### 5. Lessons Learned

The simulation demonstrated that:

- Reconnaissance can quickly identify exposed services.
- Vulnerable applications should be isolated from production systems.
- Honeypots can provide valuable information about attacker behavior.
- Firewalls can reduce the exposed attack surface.
- Centralized logging improves security investigations.
- Security evidence should be collected throughout an incident.

---

## 🛡️ Security Recommendations

The following security improvements are recommended:

- Apply least-privilege firewall rules.
- Close unnecessary network ports.
- Keep operating systems and applications patched.
- Restrict SSH access to trusted systems.
- Use strong authentication and MFA where possible.
- Continuously collect and monitor security logs.
- Configure SIEM detection rules for suspicious activity.
- Investigate repeated authentication failures.
- Monitor unusual command execution.
- Maintain appropriate security log retention.
- Keep vulnerable lab systems isolated from production environments.

---

## 📸 Evidence Summary

| # | Evidence |
|---|---|
| 01 | Network Architecture Diagram |
| 02 | DVWA Deployment |
| 03 | Cowrie Honeypot |
| 04 | Nmap Reconnaissance |
| 05 | Metasploit Attack Simulation |
| 06 | Firewall Configuration |
| 07 | Firewall Mitigation Evidence |
| 08 | Elasticsearch Cowrie Log Search |
| 09 | Cowrie Security Event Analysis |

---

## 🎯 Skills Demonstrated

This project demonstrates practical experience with:

- Network reconnaissance
- Vulnerability testing
- Attack simulation
- Honeypot deployment and monitoring
- Firewall configuration
- Security log analysis
- Elasticsearch
- Kibana
- SIEM monitoring
- Incident investigation
- Incident response
- Cloud security infrastructure

---

## ✅ Project Outcome

The project successfully demonstrated the cybersecurity lifecycle:

```text
BUILD
  ↓
ATTACK
  ↓
DEFEND
  ↓
MONITOR
  ↓
ANALYZE
  ↓
RESPOND
```

The simulation provided hands-on experience in identifying security exposure, simulating attacks, implementing defensive controls, collecting security events, investigating logs, and documenting an incident response process.

---

## ⚠️ Disclaimer

This project was conducted in a controlled and authorized cybersecurity lab environment for educational purposes only.

All security testing was performed against systems specifically configured for the lab. Security testing techniques should only be used against systems that you own or have explicit authorization to test.

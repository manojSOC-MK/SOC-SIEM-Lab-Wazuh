# 🛡️ SOC Home Lab – Wazuh SIEM Detection

![SIEM](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-green)
![Attack](https://img.shields.io/badge/Attack-SSH%20Brute%20Force-red)
![Status](https://img.shields.io/badge/Status-Completed-success)

> **SOC Home Lab** built with Wazuh SIEM for security monitoring, SSH brute-force attack detection, and log analysis across Windows and Linux systems.

---

## 📌 Overview

This project demonstrates a **hands-on SOC (Security Operations Center) home lab** where real-world attack scenarios are simulated and analyzed using **Wazuh SIEM**.

The lab focuses on:
- Detecting and analyzing **SSH brute-force attacks**
- Performing **log analysis** across Windows and Linux
- Understanding how **alerts are generated and investigated** in a real SOC workflow

📖 **[Full Setup Guide →](./setup-guide.md)**

---

## 🧭 Lab Architecture

```
Kali Linux (Attacker)
        ↓
  SSH Brute Force Attack
        ↓
 Windows / Linux Targets
        ↓
Wazuh Agent → Wazuh Server → Dashboard
```

---

## 🖥️ Environment Details

| Component         | Tool / OS              |
|-------------------|------------------------|
| SIEM              | Wazuh (OVA)            |
| Virtualization    | VirtualBox             |
| Attacker Machine  | Kali Linux             |
| Target (Windows)  | Windows 10/11          |
| Target (Linux)    | Ubuntu / Debian        |

---

## 🧠 MITRE ATT&CK Mapping

| Technique      | ID     | Description                                        |
|----------------|--------|----------------------------------------------------|
| Brute Force    | T1110  | Repeated SSH login attempts from attacker machine  |
| Valid Accounts | T1078  | Successful login after multiple failed attempts    |

---

## 🚨 Attack Simulation – SSH Brute Force

- Launched SSH brute-force attack from **Kali Linux** using `hydra`
- Generated hundreds of failed authentication events on the target
- Observed real-time **alert detection** in the Wazuh SIEM dashboard

### Attack Command (Kali Linux)

```bash
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://<TARGET-IP>
```

---

## 🔍 Detection Logic

Wazuh detects the brute-force pattern based on:

| Condition                                | Windows Event ID | Linux Log Source     |
|------------------------------------------|------------------|----------------------|
| Multiple failed authentication attempts  | 4625             | `/var/log/auth.log`  |
| Successful login following failures      | 4624             | `/var/log/auth.log`  |

The combination of repeated **4625** events followed by a **4624** event is a strong indicator of a successful brute-force attack.

---

## 🔍 Log Analysis

### 🪟 Windows Log Analysis

- **Event ID 4625** → Failed login attempt  
- **Event ID 4624** → Successful login

Wazuh correlates these events across time to flag suspicious patterns.

### 🐧 Linux Log Analysis

- Auth logs at `/var/log/auth.log`
- Wazuh agent forwards these to the server for correlation

---

## 🚀 Key Outcomes

- ✅ Built a fully functional SOC lab using **Wazuh SIEM**
- ✅ Simulated real **SSH brute-force attacks**
- ✅ Detected and analyzed **authentication failures**
- ✅ Correlated logs to identify **attack patterns**
- ✅ Investigated and triaged **SIEM alerts**

---

## 💼 Use Case

This project simulates a real SOC analyst workflow — monitoring authentication logs, detecting suspicious login patterns, triaging alerts, and correlating events across multiple endpoints.

---

## 🎯 Skills Demonstrated

| Skill Area                        | Details                                   |
|-----------------------------------|-------------------------------------------|
| SIEM                              | Wazuh deployment, agent management        |
| Log Analysis                      | Windows Event Logs, Linux auth logs       |
| Security Monitoring               | Alert investigation, event correlation    |
| Attack Simulation                 | SSH brute-force using Hydra (Kali Linux)  |
| Threat Mapping                    | MITRE ATT&CK T1110, T1078                |

---

## 📁 Repository Structure

```
SOC-SIEM-Lab-Wazuh/
├── README.md           # Project overview (this file)
├── setup-guide.md      # Step-by-step lab setup instructions
└── screenshots/        # Screenshots from the lab
```

---

## 📬 Connect With Me

- 💼 LinkedIn: [Manoj Kumar Yadav](https://www.linkedin.com/in/manoj-kumar-yadav-cyberseurity)
- 🐙 GitHub: [github.com/Manoj-Root](https://github.com/manojSOC-MK)

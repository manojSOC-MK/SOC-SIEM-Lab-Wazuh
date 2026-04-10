# ⚙️ SOC Lab Setup Guide – Wazuh SIEM (OVA Deployment)

This guide walks through the complete setup of a SOC home lab using the **Wazuh prebuilt OVA** virtual machine for monitoring and analyzing security events.

---

## 🖥️ 1. Lab Environment

| Component         | Details                   |
|-------------------|---------------------------|
| SIEM              | Wazuh (Prebuilt OVA)      |
| Virtualization    | VirtualBox                |
| Attacker Machine  | Kali Linux                |
| Target Systems    | Windows 10/11, Ubuntu     |

---

## 📦 2. Download & Import Wazuh OVA

### Step 1 – Download

Go to the official Wazuh website and download the latest prebuilt OVA:

🔗 https://wazuh.com/downloads/

### Step 2 – Import into VirtualBox

1. Open **VirtualBox**
2. Click **File → Import Appliance**
3. Browse and select the downloaded `.ova` file
4. Click **Next → Import**

### Step 3 – Network Configuration

Before starting the VM, configure the network adapter:

- Set adapter to **Host-Only** or **Bridged** mode so all VMs can communicate

---

## ▶️ 3. Start Wazuh Services

After the VM boots, log in and run the following:

```bash
sudo su

systemctl start wazuh-manager
systemctl start wazuh-indexer
systemctl start wazuh-dashboard
```

### Verify Services Are Running

```bash
systemctl status wazuh-manager
systemctl status wazuh-dashboard
```

Both should show `active (running)`.

---

## 🌐 4. Access the Wazuh Dashboard

### Step 1 – Find the Wazuh Server IP

```bash
ip a
```

Note the IP address (e.g., `192.168.56.101`).

### Step 2 – Open Dashboard in Browser

```
https://<WAZUH-IP>
```

### Step 3 – Login

```
Username: admin
Password: admin
```

> ⚠️ Change the default credentials after first login.

---

## 🔌 5. Add Wazuh Agents

### From the Dashboard

1. Navigate to **Agents → Deploy new agent**
2. Select your target OS (Windows, Linux, macOS)
3. Enter an **agent name** (e.g., `Win10-Target`)
4. Copy the generated installation command

---

### 🪟 Windows Agent Setup

1. Open **PowerShell as Administrator** on the Windows target
2. Paste and run the installation command from the dashboard
3. Start the Wazuh agent service:

```powershell
NET START wazuh
```

4. Verify agent appears as **Active** in the Wazuh dashboard under **Agents**

---

### 🐧 Linux Agent Setup

Run the following on your Linux target machine:

```bash
# Install the Wazuh agent (replace with the command from your dashboard)
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --no-default-keyring \
  --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && chmod 644 /usr/share/keyrings/wazuh.gpg

# Add repo and install
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" \
  | tee /etc/apt/sources.list.d/wazuh.list

apt-get update
apt-get install -y wazuh-agent

# Configure manager IP
sed -i 's/MANAGER_IP/<YOUR-WAZUH-SERVER-IP>/' /var/ossec/etc/ossec.conf

# Enable and start agent
systemctl daemon-reloadsystemctl enable wazuh-agent
systemctl start wazuh-agent
```

---

## 🚨 6. Simulate SSH Brute-Force Attack

### On Kali Linux (Attacker)

Make sure `hydra` is installed:

```bash
sudo apt update && sudo apt install hydra -y
```

Run the brute-force attack:

```bash
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://<TARGET-IP> -t 4 -V
```

| Flag | Meaning                              |
|------|--------------------------------------|
| `-l` | Target username                      |
| `-P` | Path to password wordlist            |
| `-t` | Number of parallel threads           |
| `-V` | Verbose mode (show each attempt)     |

---

## 🔍 7. Detect & Analyze Alerts in Wazuh

### View Alerts

1. Open the Wazuh Dashboard
2. Navigate to **Security Events** or **Threat Hunting**
3. Filter by agent name or IP

### Key Events to Look For

| Event ID | Description                    |
|----------|--------------------------------|
| 4625     | Failed login attempt (Windows) |
| 4624     | Successful login (Windows)     |
| 5710     | SSH authentication failure     |
| 5716     | SSH brute-force threshold hit  |

### Log Analysis (Linux Target)

```bash
cat /var/log/auth.log | grep "Failed password"
cat /var/log/auth.log | grep "Accepted password"
```

---

## 🧠 MITRE ATT&CK Coverage

| Technique      | ID     | Description                          |
|----------------|--------|--------------------------------------|
| Brute Force    | T1110  | Repeated SSH login attempts          |
| Valid Accounts | T1078  | Successful login after brute-force   |

---

## ✅ Lab Checklist

- [ ] Wazuh OVA imported and running
- [ ] Wazuh services started (manager, indexer, dashboard)
- [ ] Dashboard accessible via browser
- [ ] Windows agent enrolled and active
- [ ] Linux agent enrolled and active
- [ ] SSH brute-force attack launched from Kali
- [ ] Alerts visible in Wazuh dashboard
- [ ] Logs analyzed for Event ID 4625 / 4624
- [ ] MITRE ATT&CK techniques identified

---

## 📬 Need Help?

If you face any issues during setup, feel free to open an [Issue](../../issues) in this repository.

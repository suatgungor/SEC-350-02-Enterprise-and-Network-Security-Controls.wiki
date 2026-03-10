### SEC-350 Lab 06 – Port Forwarding and Jump Boxes

**Student**: Suat Gungor  
**Course**: SEC-350  
**Lab**: Port Forwarding and Jump Boxes  

---

### Overview

The goal of this lab was to implement secure remote access to internal systems by using a jump server in the DMZ and configuring port forwarding through the firewall. This approach simulates how organizations allow administrators to access internal systems without exposing them directly to the internet.

The lab involved configuring:

- **Static routing changes**
- **Port forwarding through the firewall**
- **A jump host in the DMZ**
- **SSH key-based authentication**
- **Wazuh agent installation and monitoring**

The final result allows a remote system (`rw01`) to securely access the internal environment through the firewall and jump host.

---

### Network Architecture

The lab environment used the following segmented networks:

| Network | Purpose                   |
|---------|---------------------------|
| WAN     | External access network   |
| DMZ     | Public-facing services    |
| LAN     | Internal systems          |
| MGMT    | Management infrastructure |

**Key systems used in this lab:**

| Host   | IP Address     | Role                   |
|--------|----------------|------------------------|
| rw01   | 10.0.17.15     | Remote workstation     |
| fw01   | 10.0.17.115    | Firewall               |
| web01  | 172.16.50.3    | Web server             |
| jump   | 172.16.50.4    | Jump host              |
| mgmt01 | 172.16.150.10  | Management workstation |
| wazuh  | 172.16.200.10  | SIEM server            |

---

### Step 1 – Remove Direct DMZ Route

Initially, `rw01` had a static route allowing direct access to the DMZ network. This route was removed so that all access must go through the firewall.

Command used:

```bash
ip route
```

The route to the DMZ network was removed to ensure that external access must pass through the firewall. This change enforces proper network segmentation and prevents bypassing security controls.

---

### Step 2 – Configure HTTP Port Forwarding

The firewall (`fw01`) was configured to forward HTTP traffic from the WAN interface to the internal web server located in the DMZ.

The configuration included:

- **Destination NAT rule**
- **Firewall rule allowing traffic from WAN to DMZ**

Example configuration:

```bash
configure

set nat destination rule 10 description "HTTP to Web01"
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 destination port 80
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80

commit
save
```

This allowed external systems to access the web server through the firewall's WAN IP.

Verification was done by visiting:

```text
http://10.0.17.115
```

The browser successfully displayed the web page hosted on `web01`.

---

### Step 3 – Configure the Jump Server

The jump server was deployed in the DMZ to provide a secure administrative access point.

**Jump server network settings:**

| Setting | Value       |
|---------|-------------|
| IP      | 172.16.50.4 |
| Subnet  | /29         |
| Gateway | 172.16.50.2 |

Testing connectivity confirmed the jump host could reach the web server:

```bash
curl http://172.16.50.3
```

The response confirmed successful communication with the web server.

---

### Step 4 – Configure Secure SSH Access

SSH key-based authentication was implemented to allow secure login to the jump host without using passwords.

**Generate SSH key on `rw01`:**

```bash
ssh-keygen -t ed25519 -f ~/.ssh/jump_key
```

This created:

- `~/.ssh/jump_key`
- `~/.ssh/jump_key.pub`

**Create jump user on the jump host:**

```bash
sudo adduser suat-jump
```

Set up SSH directory and permissions:

```bash
mkdir /home/suat-jump/.ssh
chmod 700 /home/suat-jump/.ssh
```

Copy the public key content into:

```text
/home/suat-jump/.ssh/authorized_keys
```

Set proper permissions:

```bash
chmod 600 /home/suat-jump/.ssh/authorized_keys
```

---

### Step 5 – Configure SSH Port Forwarding

The firewall was configured to forward SSH traffic from the WAN interface to the jump host.

**NAT configuration:**

```bash
set nat destination rule 20 description "SSH to Jump"
set nat destination rule 20 inbound-interface name eth0
set nat destination rule 20 destination port 22
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
```

**Firewall rule:**

```bash
set firewall ipv4 name WAN-to-DMZ rule 20 action accept
set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22
```

**Test SSH access from `rw01`:**

```bash
ssh -i ~/.ssh/jump_key suat-jump@10.0.17.115
```

The connection successfully authenticated using the SSH key and logged into the jump server.

---

### Step 6 – Install Wazuh Agent on Jump Host

The Wazuh agent was installed on the jump server so it could be monitored by the SIEM system.

**Install the agent:**

```bash
sudo dpkg -i wazuh-agent_4.7.0-1_amd64.deb
```

**Register the agent:**

```bash
sudo /var/ossec/bin/agent-auth -m 172.16.200.10
```

**Fix configuration:**

The default configuration contained:

```text
MANAGER_IP
```

This was replaced with the actual Wazuh server IP:

```text
172.16.200.10
```

**Enable and start the agent:**

```bash
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

**Verification:**

```bash
sudo systemctl status wazuh-agent
```

Result:

```text
active (running)
```

---

### Step 7 – Verify in Wazuh Dashboard

The final verification was performed through the Wazuh web dashboard.

The jump host appeared as an active agent:

| Agent             | IP           | Status |
|-------------------|-------------|--------|
| web01-suat.gungor | 172.16.50.3 | Active |
| ubuntu (jump host)| 172.16.50.4 | Active |

This confirmed that the jump server was successfully reporting to the Wazuh SIEM system.

---

### Conclusion

This lab demonstrated how organizations securely manage remote administrative access using a jump host architecture.

Key security concepts implemented included:

- **Network segmentation**
- **Firewall port forwarding**
- **SSH key-based authentication**
- **Controlled access through a jump server**
- **Centralized monitoring using Wazuh**

By restricting direct access to internal systems and requiring authentication through a jump host, the environment becomes significantly more secure and easier to monitor.


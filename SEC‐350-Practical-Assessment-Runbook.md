# SEC-350 Practical Assessment Runbook (Suat)

This is a copy/paste runbook for your lab build and deliverables.

Use this in order:

1. Base networking and NAT first
2. Service installs and validation
3. Firewall hardening
4. Evidence screenshots
5. Final config export + GitHub submission

---

## 0) Environment Values

Use these values (update only if your instructor row changed):

- `edge01 WAN (eth0)`: `10.0.17.115/24`
- `edge01 WAN GW`: `10.0.17.2`
- `edge01 DMZ (eth1)`: `172.16.50.2/29`
- `edge01 LAN (eth2)`: `172.16.150.2/24`
- `traveler`: `10.0.17.15/24`
- `mgmt01`: `172.16.150.10/24`
- `nginx`: `172.16.50.3/29`
- `jump`: `172.16.50.4/29`
- `dhcp server`: `172.16.150.60/24`
- `wazuh manager route via`: `172.16.150.3`

> If your class sheet differs, change values everywhere consistently.

---

## 1) edge01 Base Config (Networking + NAT)

Log into `edge01` and apply:

```bash
configure
set interfaces ethernet eth0 address '10.0.17.115/24'
set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth2 address '172.16.150.2/24'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set protocols static route 172.16.200.0/28 next-hop 172.16.150.3

set nat source rule 100 outbound-interface name 'eth0'
set nat source rule 100 source address '172.16.50.0/29'
set nat source rule 100 translation address 'masquerade'

set nat source rule 110 description 'nat LAN to WAN'
set nat source rule 110 outbound-interface name 'eth0'
set nat source rule 110 source address '172.16.150.0/24'
set nat source rule 110 translation address 'masquerade'

set nat destination rule 10 description 'http->NGINX'
set nat destination rule 10 inbound-interface name 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 destination port '80'
set nat destination rule 10 translation address '172.16.50.3'
set nat destination rule 10 translation port '80'

set nat destination rule 20 description 'WAN SSH to jump'
set nat destination rule 20 inbound-interface name 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 destination port '22'
set nat destination rule 20 translation address '172.16.50.4'
set nat destination rule 20 translation port '22'

commit
save
exit
```

Verify:

```bash
show nat destination rules
show nat source rules
show ip route
```

---

## 2) edge01 Firewall Zones and Rules

Apply all zone rules:

```bash
configure
set firewall ipv4 name DMZ-to-LAN default-action 'drop'
set firewall ipv4 name DMZ-to-LAN default-log
set firewall ipv4 name DMZ-to-LAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 1 state 'established'
set firewall ipv4 name DMZ-to-LAN rule 1 state 'related'
set firewall ipv4 name DMZ-to-LAN rule 20 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 20 protocol 'tcp'
set firewall ipv4 name DMZ-to-LAN rule 20 destination port '1514-1515'
set firewall ipv4 name DMZ-to-LAN rule 20 description 'Allow Wazuh agents to manager'

set firewall ipv4 name DMZ-to-WAN default-action 'drop'
set firewall ipv4 name DMZ-to-WAN default-log
set firewall ipv4 name DMZ-to-WAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 1 state 'established'
set firewall ipv4 name DMZ-to-WAN rule 1 state 'related'

set firewall ipv4 name LAN-to-DMZ default-action 'drop'
set firewall ipv4 name LAN-to-DMZ default-log
set firewall ipv4 name LAN-to-DMZ rule 1 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 1 state 'established'
set firewall ipv4 name LAN-to-DMZ rule 1 state 'related'
set firewall ipv4 name LAN-to-DMZ rule 30 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 30 source address '172.16.150.10'
set firewall ipv4 name LAN-to-DMZ rule 30 destination address '172.16.50.3'
set firewall ipv4 name LAN-to-DMZ rule 30 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 30 destination port '22'

set firewall ipv4 name LAN-to-DMZ rule 40 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 40 description 'Allow LAN agents to Wazuh manager'
set firewall ipv4 name LAN-to-DMZ rule 40 destination address '172.16.200.10'
set firewall ipv4 name LAN-to-DMZ rule 40 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 40 destination port '1514-1515'

set firewall ipv4 name LAN-to-WAN default-action 'drop'
set firewall ipv4 name LAN-to-WAN default-log
set firewall ipv4 name LAN-to-WAN rule 1 action 'accept'
set firewall ipv4 name LAN-to-WAN rule 1 state 'established'
set firewall ipv4 name LAN-to-WAN rule 1 state 'related'

set firewall ipv4 name WAN-to-DMZ default-action 'drop'
set firewall ipv4 name WAN-to-DMZ rule 10 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 10 description 'Allow WAN SSH to jump via DNAT'
set firewall ipv4 name WAN-to-DMZ rule 10 destination address '172.16.50.4'
set firewall ipv4 name WAN-to-DMZ rule 10 protocol 'tcp'
set firewall ipv4 name WAN-to-DMZ rule 10 destination port '22'

set firewall ipv4 name WAN-to-LAN default-action 'drop'
set firewall ipv4 name WAN-to-LAN default-log
set firewall ipv4 name WAN-to-LAN rule 1 action 'accept'
set firewall ipv4 name WAN-to-LAN rule 1 state 'established'
set firewall ipv4 name WAN-to-LAN rule 1 state 'related'

set firewall zone WAN member interface 'eth0'
set firewall zone DMZ member interface 'eth1'
set firewall zone LAN member interface 'eth2'

set firewall zone WAN from DMZ firewall name 'DMZ-to-WAN'
set firewall zone WAN from LAN firewall name 'LAN-to-WAN'
set firewall zone DMZ from WAN firewall name 'WAN-to-DMZ'
set firewall zone DMZ from LAN firewall name 'LAN-to-DMZ'
set firewall zone LAN from WAN firewall name 'WAN-to-LAN'
set firewall zone LAN from DMZ firewall name 'DMZ-to-LAN'

commit
save
exit
```

Verify:

```bash
show configuration commands | match "firewall zone"
show configuration commands | match "WAN-to-DMZ"
```

---

## 3) nginx Host Setup

On `nginx`:

```bash
ip a
ip r
sudo apt update
sudo apt install -y nginx
echo "SEC-350 suat nginx" | sudo tee /var/www/html/index.html
sudo systemctl enable nginx
sudo systemctl restart nginx
sudo systemctl status nginx --no-pager
```

Validation:

- From `traveler`, browse `http://10.0.17.115` (DNAT to nginx)
- From `wks01`, browse `http://172.16.50.3`

---

## 4) DHCP Server Setup (Deliverable 6 path)

On `dhcp` (`172.16.150.60`):

```bash
sudo apt update && sudo apt install -y isc-dhcp-server
echo 'INTERFACESv4="ens18"' | sudo tee /etc/default/isc-dhcp-server
```

Set `/etc/dhcp/dhcpd.conf`:

```conf
default-lease-time 600;
max-lease-time 7200;
authoritative;

subnet 172.16.150.0 netmask 255.255.255.0 {
  range 172.16.150.100 172.16.150.150;
  option routers 172.16.150.2;
  option domain-name-servers 172.16.150.2;
}
```

Restart and verify:

```bash
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server --no-pager
sudo journalctl -u isc-dhcp-server -n 50 --no-pager
```

On `wks01`:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

Expected:

- `DHCP Enabled: Yes`
- IP in `172.16.150.100-150`
- Gateway `172.16.150.2`
- DNS `172.16.150.2`

---

## 5) Wazuh Agents (nginx + dhcp)

Install and register agent on both hosts (`nginx`, `dhcp`) with your manager IP `172.16.200.10`.

After install:

```bash
sudo systemctl restart wazuh-agent
sudo systemctl status wazuh-agent --no-pager
sudo grep -E "manager|connected|error" /var/ossec/logs/ossec.log
```

If you used a template with `MANAGER_IP`, fix it:

```bash
sudo sed -i "s/MANAGER_IP/172.16.200.10/g" /var/ossec/etc/ossec.conf
sudo systemctl restart wazuh-agent
```

Generate failed SSH event proof:

```bash
ssh fakeuser@172.16.150.60
```

Then verify in Wazuh dashboard:

- agent visible and active
- event contains `Failed password for invalid user`

---

## 6) Deliverable 8 (Traveler -> jump passwordless SSH)

On `traveler` PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.ssh"
ssh-keygen -t rsa -b 4096 -C "traveler-suat" -f "$env:USERPROFILE\.ssh\id_rsa"
```

Push key through edge01 WAN forward:

```powershell
Get-Content "$env:USERPROFILE\.ssh\id_rsa.pub" | ssh champuser@10.0.17.115 "umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys"
```

Final test:

```powershell
ssh champuser@10.0.17.115
```

Expected:

- logs in to `jump` without password prompt

---

## 7) Deliverable 9 (wks01 -> nginx)

From `wks01` browser:

- Open `http://172.16.50.3`
- Capture screenshot showing page loaded

---

## 8) Deliverable 10 (Export edge01 config + GitHub)

On `edge01`:

```bash
show configuration commands | no-more > /home/vyos/edge01-final-config.txt
ls -l /home/vyos/edge01-final-config.txt
```

If working directly from `edge01`, clone repo and copy file:

```bash
cd ~
git clone https://github.com/suatgungor/SEC-350-02-Enterprise-and-Network-Security-Controls.git
cp /home/vyos/edge01-final-config.txt ~/SEC-350-02-Enterprise-and-Network-Security-Controls/edge01/edge01-final-config.txt
```

Redact credential lines before sharing:

```bash
sed -E \
  -e "s#^(set system login user .+ authentication encrypted-password ).*#\1'<REDACTED>'#" \
  -e "s#^(set system login user .+ authentication plaintext-password ).*#\1'<REDACTED>'#" \
  ~/SEC-350-02-Enterprise-and-Network-Security-Controls/edge01/edge01-final-config.txt \
  > ~/SEC-350-02-Enterprise-and-Network-Security-Controls/edge01/edge01-final-config-REDACTED.txt
```

Commit and push:

```bash
cd ~/SEC-350-02-Enterprise-and-Network-Security-Controls
git config user.name "suatgungor"
git config user.email "suat.gungor@mymail.champlain.edu"
git add edge01/edge01-final-config.txt edge01/edge01-final-config-REDACTED.txt
git commit -m "Add edge01 final exported configuration (redacted)"
git push origin main
```

---

## 9) Quick Troubleshooting (No-Guess Checks)

### TTL expired from Traveler to DMZ IP

Do not test direct DMZ from WAN. Test:

```powershell
ssh champuser@10.0.17.115
```

### SSH to edge01 WAN works but jump login fails

Check:

```bash
show configuration commands | match "nat destination rule 20"
show configuration commands | match "firewall zone DMZ from WAN"
show configuration commands | match "WAN-to-DMZ"
```

### Wazuh agents disconnected

Check `edge01` DMZ/LAN rules for `1514-1515` and manager route:

```bash
show configuration commands | match "1514-1515"
show ip route | match "172.16.200.0/28"
```

---

## 10) Evidence Checklist (Before Submit)

- [ ] Traveler -> `http://10.0.17.115` works
- [ ] DHCP lease proof on `wks01` (`/release`, `/renew`, `/all`)
- [ ] Wazuh agent active on `nginx`
- [ ] Wazuh agent active on `dhcp`
- [ ] Failed SSH event screenshot in Wazuh
- [ ] Traveler passwordless SSH to jump via `10.0.17.115`
- [ ] `wks01` browses to nginx (`172.16.50.3`)
- [ ] `edge01-final-config-REDACTED.txt` committed and linked


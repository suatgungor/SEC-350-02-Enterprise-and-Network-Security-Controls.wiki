# SEC-350 Practical Assessment Master Guide (Start to Finish)

This is a full, copy/paste guide for your build, validation, troubleshooting, and submission.

It includes:

- exact command flow
- known-good values for your row
- mistakes we hit and how to avoid them
- evidence checklist mapped to deliverables

---

## 1) Lab Values and Ground Rules

## Your known-good addressing

- `edge01 eth0 (WAN)`: `10.0.17.115/24`
- `edge01 WAN gateway`: `10.0.17.2`
- `edge01 eth1 (DMZ)`: `172.16.50.2/29`
- `edge01 eth2 (LAN)`: `172.16.150.2/24`
- `traveler`: `10.0.17.15/24`
- `mgmt01`: `172.16.150.10/24`
- `nginx`: `172.16.50.3/29`
- `jump`: `172.16.50.4/29`
- `dhcp`: `172.16.150.60/24`
- `Wazuh manager network`: `172.16.200.0/28`, next-hop `172.16.150.3`

## Safety rules that prevent rework

- Do not mix values from other students.
- Keep interface mapping consistent: `eth0 WAN`, `eth1 DMZ`, `eth2 LAN`.
- Do not test DMZ private IPs directly from Traveler on WAN.
- Apply NAT and firewall changes before testing.
- Screenshot each deliverable proof as soon as it passes.

---

## 2) Build Order (Recommended)

Use this order to avoid lockouts:

1. Configure `edge01` network, routes, NAT
2. Configure `nginx` and validate HTTP
3. Configure `jump`
4. Configure `dhcp` and validate `wks01` lease
5. Enroll Wazuh agents and validate events
6. Apply/verify firewall zone policies
7. Complete passwordless SSH deliverable
8. Export redacted final config and submit

---

## 3) edge01 Base Configuration (Network + NAT)

Run on `edge01`:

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

Validate:

```bash
show ip route
show nat destination rules
show nat source rules
```

---

## 4) edge01 Firewall Zones and Rule Sets (Known Good)

Run on `edge01`:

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
set firewall ipv4 name WAN-to-DMZ rule 10 destination port '22'
set firewall ipv4 name WAN-to-DMZ rule 10 protocol 'tcp'

set firewall ipv4 name WAN-to-LAN default-action 'drop'
set firewall ipv4 name WAN-to-LAN default-log
set firewall ipv4 name WAN-to-LAN rule 1 action 'accept'
set firewall ipv4 name WAN-to-LAN rule 1 state 'established'
set firewall ipv4 name WAN-to-LAN rule 1 state 'related'

set firewall zone DMZ from LAN firewall name 'LAN-to-DMZ'
set firewall zone DMZ from WAN firewall name 'WAN-to-DMZ'
set firewall zone DMZ member interface 'eth1'

set firewall zone LAN from DMZ firewall name 'DMZ-to-LAN'
set firewall zone LAN from WAN firewall name 'WAN-to-LAN'
set firewall zone LAN member interface 'eth2'

set firewall zone WAN from DMZ firewall name 'DMZ-to-WAN'
set firewall zone WAN from LAN firewall name 'LAN-to-WAN'
set firewall zone WAN member interface 'eth0'

commit
save
exit
```

Validate:

```bash
show configuration commands | match "firewall zone"
show configuration commands | match "WAN-to-DMZ"
show configuration commands | match "1514-1515"
```

---

## 5) Host Builds

## 5.1) nginx host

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

## 5.2) jump host

Make sure `jump` has:

- IP `172.16.50.4/29`
- gateway `172.16.50.2`
- SSH server running

Check:

```bash
ip a
ip r
sudo systemctl status ssh --no-pager
```

## 5.3) dhcp host

On `dhcp`:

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

Restart/validate:

```bash
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server --no-pager
sudo journalctl -u isc-dhcp-server -n 50 --no-pager
```

---

## 6) Wazuh Agent Steps (nginx + dhcp)

Install/register both agents to manager `172.16.200.10`.

Validation commands:

```bash
sudo systemctl restart wazuh-agent
sudo systemctl status wazuh-agent --no-pager
sudo grep -E "manager|connected|error" /var/ossec/logs/ossec.log
```

If `MANAGER_IP` placeholder exists:

```bash
sudo sed -i "s/MANAGER_IP/172.16.200.10/g" /var/ossec/etc/ossec.conf
sudo systemctl restart wazuh-agent
```

Generate security event proof:

```bash
ssh fakeuser@172.16.150.60
```

Then screenshot Wazuh event (`sshd`, failed password, invalid user).

---

## 7) Deliverable-by-Deliverable Validation Map

Use this as your proof map.

## D1

- nginx configured and accessible in expected path

## D2

- From `traveler`, browse `http://10.0.17.115`
- Screenshot shows nginx content

## D3 / D7 style Wazuh proof

- Wazuh agents are active
- Failed SSH event appears in dashboard

## D4 / firewall policy work

- zone firewalls attached correctly
- required flows work, disallowed flows log/drop

## D6

On `wks01`:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

Expected:

- DHCP enabled
- IP in `172.16.150.100-150`
- gateway `172.16.150.2`
- DNS `172.16.150.2`

## D8 (Traveler -> jump passwordless SSH)

On `traveler` PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.ssh"
ssh-keygen -t rsa -b 4096 -C "traveler-suat" -f "$env:USERPROFILE\.ssh\id_rsa"
Get-Content "$env:USERPROFILE\.ssh\id_rsa.pub" | ssh champuser@10.0.17.115 "umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys"
ssh champuser@10.0.17.115
```

Expected:

- Login to `jump` without password prompt

## D9

- On `wks01`, browse `http://172.16.50.3`
- Screenshot page load

## D10

On `edge01`:

```bash
show configuration commands | no-more > /home/vyos/edge01-final-config.txt
ls -l /home/vyos/edge01-final-config.txt
```

---

## 8) Full Troubleshooting Guide (Based on Real Issues Hit)

## Issue A: `TTL expired in transit` from Traveler to `172.16.50.4`

Cause:

- Testing DMZ private IP directly from WAN side.

Fix:

- Test via WAN IP and DNAT:

```powershell
ssh champuser@10.0.17.115
```

## Issue B: Ping to WAN works, SSH to WAN hangs/fails

Cause:

- NAT rule exists but WAN->DMZ firewall path missing.

Fix checks:

```bash
show configuration commands | match "nat destination rule 20"
show configuration commands | match "firewall zone DMZ from WAN"
show configuration commands | match "WAN-to-DMZ"
```

## Issue C: Wazuh agents disconnected after firewall recovery

Cause:

- Missing `1514-1515` between DMZ->LAN or LAN->manager path.

Fix checks:

```bash
show configuration commands | match "1514-1515"
show ip route | match "172.16.200.0/28"
```

## Issue D: `git commit` fails with "Author identity unknown"

Fix in repo folder:

```bash
git config user.name "suatgungor"
git config user.email "suat.gungor@mymail.champlain.edu"
```

## Issue E: Push asks for password but fails

Use GitHub PAT (classic token with `repo` scope), not account password.

---

## 9) Export and Redact Config for Submission

If working from `edge01`:

```bash
cd ~
git clone https://github.com/suatgungor/SEC-350-02-Enterprise-and-Network-Security-Controls.git
cp /home/vyos/edge01-final-config.txt ~/SEC-350-02-Enterprise-and-Network-Security-Controls/edge01/edge01-final-config.txt
```

Create redacted file:

```bash
sed -E \
  -e "s#^(set system login user .+ authentication encrypted-password ).*#\1'<REDACTED>'#" \
  -e "s#^(set system login user .+ authentication plaintext-password ).*#\1'<REDACTED>'#" \
  ~/SEC-350-02-Enterprise-and-Network-Security-Controls/edge01/edge01-final-config.txt \
  > ~/SEC-350-02-Enterprise-and-Network-Security-Controls/edge01/edge01-final-config-REDACTED.txt
```

Commit/push:

```bash
cd ~/SEC-350-02-Enterprise-and-Network-Security-Controls
git add edge01/edge01-final-config.txt edge01/edge01-final-config-REDACTED.txt
git commit -m "Add edge01 final exported configuration (redacted)"
git push origin main
```

---

## 10) Pre-Submission Final Checklist

- [ ] `edge01` WAN/DMZ/LAN interfaces correct
- [ ] static routes correct (`0.0.0.0/0`, `172.16.200.0/28`)
- [ ] DNAT rule `80 -> 172.16.50.3` present
- [ ] DNAT rule `22 -> 172.16.50.4` present
- [ ] `WAN-to-DMZ` firewall attached and allowing TCP/22 to jump
- [ ] DHCP leases `.100-.150` on `wks01`
- [ ] Wazuh agents active (`nginx`, `dhcp`)
- [ ] failed SSH evidence present in Wazuh
- [ ] passwordless SSH from Traveler to jump via `10.0.17.115`
- [ ] `wks01` can browse nginx page
- [ ] final config exported and redacted copy committed

---

## 11) Fast Command Index

## edge01 must-know checks

```bash
show ip route
show nat destination rules
show nat source rules
show configuration commands | match "firewall zone"
show configuration commands | match "WAN-to-DMZ"
show configuration commands | match "1514-1515"
```

## DHCP proof checks

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

## D8 final test

```powershell
ssh champuser@10.0.17.115
```


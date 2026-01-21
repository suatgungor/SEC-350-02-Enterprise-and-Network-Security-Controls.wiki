# SEC350 – Lab 01  
## VyOS Routing & DMZ Configuration


## 1. System Information

| Field     | Value                   |
|----------|-------------------------|
| Hostname | `fw01-suat.gungor`      |
| Role     | Firewall / Router       |
| Networks | WAN, DMZ, LAN           |


## 2. Overview

In this lab, VyOS was configured as the primary firewall and router connecting the WAN, DMZ, and LAN networks. The firewall provides routing, NAT, and DNS forwarding services for hosts located in the DMZ. Proper interface configuration, static addressing, and descriptive hostnames were used to support future monitoring and security labs.


## 3. Hostname Configuration

Setting an accurate hostname is critical for logging, troubleshooting, and long-term monitoring.

**Commands:**

configure
set system host-name fw01-suat.gungor
commit
save
exit

shell
Copy code


## 4. Interface Configuration

VyOS uses three Ethernet interfaces to separate logical network segments.

### 4.1 Interface Descriptions

configure
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 description DMZ
set interfaces ethernet eth2 description LAN
commit
save
exit

markdown
Copy code

### 4.2 IP Address Assignment

#### WAN (eth0)

- **Network:** `10.0.17.0/24`
- **Purpose:** Internet-facing interface

set interfaces ethernet eth0 address 10.0.17.115/24

markdown
Copy code

#### DMZ (eth1)

- **Network:** `172.16.50.0/29`
- **Purpose:** DMZ Hosts (web01, log01)

set interfaces ethernet eth1 address 172.16.50.2/29

markdown
Copy code

#### LAN (eth2)

- **Network:** `172.16.150.0/24`
- **Purpose:** Internal LAN (future labs)

set interfaces ethernet eth2 address 172.16.150.2/24

shell
Copy code

#### Commit Changes

commit
save
exit

pgsql
Copy code


## 5. Default Route & DNS Configuration

Default route and DNS server were configured to forward outbound traffic through the SEC350 gateway.

configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
exit

bash
Copy code


## 6. NAT Configuration (DMZ → WAN)

DMZ hosts use source NAT for outbound internet access.

configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
exit

pgsql
Copy code


## 7. DNS Forwarding Configuration

DNS forwarding allows DMZ hosts to resolve domain names via the firewall.

configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
commit
save
exit

markdown
Copy code


## 8. Verification and Testing

### fw01 (Firewall)

Tests performed:

- `ping google.com` → verifies WAN connectivity + DNS resolution

### web01 (DMZ Host)

Tests performed:

- `ping 8.8.8.8` → verifies NAT translation
- `ping google.com` → verifies DNS forwarding

All verification tests passed successfully.


## 9. Result

VyOS successfully routed WAN↔DMZ traffic, provided DNS forwarding, and performed NAT transla
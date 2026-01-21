# SEC350 – Lab 01  
## VyOS Routing & DMZ Configuration


### System Information

- **Hostname:** `fw01-suat.gungor`  
- **Role:** Firewall / Router  
- **Networks:** WAN, DMZ, LAN  


## Overview

In this lab, VyOS was configured as the primary firewall and router connecting the WAN, DMZ, and LAN networks. The firewall provides routing, NAT, and DNS forwarding services for hosts located in the DMZ. Proper interface configuration, static IP addressing, and logging-friendly hostnames were emphasized to support future monitoring and security labs.  


## Hostname Configuration

Setting an accurate hostname is critical for logging, troubleshooting, and long-term monitoring.  


### Commands

configure
set system host-name fw01-suat.gungor
commit
save
exit

shell
Copy code


## Interface Configuration

The firewall uses three Ethernet interfaces to logically separate network segments.  


### Interface Descriptions

configure
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 description DMZ
set interfaces ethernet eth2 description LAN
commit
save
exit

markdown
Copy code


## IP Address Assignment

Each interface was assigned a static IP based on the course IP spreadsheet.  


### WAN (eth0)

- **Network:** 10.0.17.0/24  
- **Purpose:** Internet-facing interface  

set interfaces ethernet eth0 address 10.0.17.115/24

markdown
Copy code


### DMZ (eth1)

- **Network:** 172.16.50.0/29  
- **Purpose:** DMZ hosts (web01, log01)  

set interfaces ethernet eth1 address 172.16.50.2/29

markdown
Copy code


### LAN (eth2)

- **Network:** 172.16.150.0/24  
- **Purpose:** Internal LAN (used in later labs)  

set interfaces ethernet eth2 address 172.16.150.2/24

shell
Copy code


### Apply Changes

commit
save
exit

pgsql
Copy code


## Default Route & DNS Configuration

A default route and DNS server were configured to forward outbound traffic to the SEC350 gateway.  

configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
exit

bash
Copy code


## NAT Configuration (DMZ → WAN)

DMZ hosts use source NAT for outbound internet access.  

configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
exit

shell
Copy code


## DNS Forwarding

DNS forwarding allows DMZ hosts to resolve domains through the firewall.  

configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
commit
save
exit

markdown
Copy code


## Verification & Testing

**fw01:**  
- `ping google.com` → confirms WAN connectivity + DNS  

**web01:**  
- `ping 8.8.8.8` → confirms NAT  
- `ping google.com` → confirms DNS forwarding  


## Result

All configurations and verification tests completed successfully.
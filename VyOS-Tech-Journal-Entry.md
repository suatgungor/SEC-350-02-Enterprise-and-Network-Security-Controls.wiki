# SEC350 – Lab 01  
## VyOS Routing & DMZ Configuration

---

### System Information
- **Hostname:** fw01-suat.gungor  
- **Role:** Firewall / Router  
- **Networks:** WAN, DMZ, LAN  

---

## Overview

In this lab, VyOS was configured as the primary firewall and router connecting the WAN, DMZ, and LAN networks. The firewall provides routing, NAT, and DNS forwarding services for hosts located in the DMZ. Proper interface configuration, static IP addressing, and logging-friendly hostnames were emphasized to support future monitoring and security labs.

---

## Hostname Configuration

Setting an accurate hostname is critical for logging, troubleshooting, and long-term monitoring.

### Commands Used
```vyos
configure
set system host-name fw01-suat.gungor
commit
save
exit

Interface Configuration
The firewall uses three Ethernet interfaces to logically separate network segments.

Interface Descriptions
Clear interface descriptions were added to avoid confusion during troubleshooting and log analysis.

vyos
Copy code
configure
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 description DMZ
set interfaces ethernet eth2 description LAN
commit
save
exit
IP Address Assignment
Each interface was assigned a static IP address based on the course IP assignment spreadsheet.

WAN Interface (eth0)
Network: 10.0.17.0/24

Purpose: Internet-facing WAN interface

vyos
Copy code
set interfaces ethernet eth0 address 10.0.17.115/24
DMZ Interface (eth1)
Network: 172.16.50.0/29

Purpose: DMZ hosts (web01, log01)

vyos
Copy code
set interfaces ethernet eth1 address 172.16.50.2/29
LAN Interface (eth2)
Network: 172.16.150.0/24

Purpose: Internal LAN (used in later labs)

vyos
Copy code
set interfaces ethernet eth2 address 172.16.150.2/24
vyos
Copy code
commit
save
exit
Default Route and DNS Configuration
A default route was configured to forward outbound traffic to the SEC350 gateway. The same gateway was configured as the system DNS server.

vyos
Copy code
configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
exit
NAT Configuration (DMZ to WAN)
Source NAT was configured to allow systems in the DMZ to access the internet using the firewall’s WAN IP address.

vyos
Copy code
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
exit
DNS Forwarding Configuration
DNS forwarding was enabled so DMZ hosts could resolve domain names through the firewall.

vyos
Copy code
configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
commit
save
exit
Verification and Testing
The following tests were performed to validate correct operation:

fw01:

ping google.com (WAN connectivity and DNS resolution)

web01:

ping 8.8.8.8 (NAT functionality)

ping google.com (DNS forwarding verification)

All tests were successful after completing the configuration.
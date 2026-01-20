# SEC350 – Lab 01 – VyOS Routing & DMZ Configuration

**System:** fw01-suat.gungor  
**Role:** Firewall / Router (WAN, DMZ, LAN)

---

## Overview

In this lab, VyOS was configured as the primary firewall and router connecting the WAN, DMZ, and LAN networks. The system provides routing, NAT, and DNS forwarding services for hosts located in the DMZ. Proper interface configuration, IP addressing, and logging-friendly hostnames were emphasized.

---

## Hostname Configuration

Setting an accurate hostname is critical for logging, troubleshooting, and monitoring.

### Commands Used
```vyos
configure
set system host-name fw01-suat.gungor
commit
save
exit
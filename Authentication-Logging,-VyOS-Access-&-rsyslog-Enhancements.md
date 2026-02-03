## Purpose

This entry documents authentication logging, secure access methods, and enhanced rsyslog configurations implemented during Lab 02. These changes improve visibility into login activity across Linux systems and network devices while supporting centralized logging and future SIEM integration.

---

## Topics Covered

- Changing passwords on VyOS  
- SSH key-based authentication  
- Authentication logging on Linux (auth / authpriv)  
- rsyslog server drop-in configuration  
- Forwarding authentication logs from Linux clients  
- Forwarding authentication events from VyOS  
- Observations and lessons learned  

---

## 1. Changing Passwords on VyOS

### Why This Matters

VyOS devices often connect to multiple networks. Leaving default or weak credentials significantly increases security risk.

### Change VyOS User Password

From the VyOS CLI:

```bash
set system login user vyos authentication plaintext-password
commit
save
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
```
---
## 2. SSH Key-Based Authentication (mgmt01 → Linux Hosts)
### Key Generation (mgmt01)

```bash
ssh-keygen -t ed25519
```

### Keys are stored in:

```
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

### Copy Public Key to Remote Host

Example for log01:
```
ssh-copy-id suat@172.16.50.5
```
After this configuration:

- Password authentication is no longer required
- SSH access is faster and more secure
---

## 3. Logging Authentication Events on Linux Systems

### Default Behavior

Authentication logs are generated locally

They are not forwarded by default for security reasons

### Relevant Facilities

- auth
- authpriv  

---

## 4. Forwarding Authentication Logs from web01

### Client Configuration File

On web01, authentication logs were forwarded using a dedicated rsyslog client file:

```
/etc/rsyslog.d/sec350.conf
```

### Configuration Entry

```
authpriv.* @172.16.50.5

authpriv.* → authentication events  
```

@ → UDP transport  

```
172.16.50.5 → log01  
```

### Restart rsyslog

```bash
sudo systemctl restart rsyslog
```
---

## 5. rsyslog Server Drop-In Configuration (log01)

### Why Use Drop-In Files

- Keeps /etc/rsyslog.conf clean
- Prevents configuration conflicts
- Easier troubleshooting and reuse

### Drop-In File Location
```bash
/etc/rsyslog.d/03-sec350.conf
```

### Functionality

- The configuration:
- Listens on UDP/TCP 514
- Uses dynamic templates

### Stores logs by:

- hostname
- date
- service

### Resulting Log Structure
```lua
/var/log/remote-syslog/
└── web01-suat/
    └── 2026.02.03.suat.log
```

## 6. Forwarding Authentication Events from VyOS

### Authentication Events

#### VyOS generates authentication messages when users:

- Log in
- Fail authentication
- Exit and re-authenticate
### Syslog Forwarding Configuration
 - VyOS was configured to forward logs to log01, allowing centralized review of firewall authentication activity.
### Result
- VyOS authentication events appear alongside Linux system logs on the log server, enabling correlation across infrastructure layers.

---

## 7. Verification and Testing

### Linux Authentication Test

- Failed SSH login attempts were generated from rw01 → web01
- Events appeared in log01’s remote-syslog directory

### VyOS Authentication Test

- Repeated login attempts to VyOS
- Authentication messages successfully forwarded and logged

---

## 8. Observations & Lessons Learned

- Authentication logs are intentionally isolated for security
- Drop-in rsyslog configurations prevent duplication errors
- Centralized logging simplifies forensic analysis
- SSH key authentication greatly improves security and usability
- Logging pipelines must be validated end-to-end

---

### Reflection

This lab demonstrated how authentication visibility, secure access, and structured logging work together to support incident response and monitoring. The techniques implemented here form a foundation for SIEM ingestion and advanced log analysis later in the course.

---

### References
rsyslog Documentation
https://www.rsyslog.com/doc/

Red Hat Authentication Logging
https://access.redhat.com/documentation

VyOS Documentation
https://docs.vyos.io/
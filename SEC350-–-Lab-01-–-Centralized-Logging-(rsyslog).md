# SEC350 – Lab 01  
## Centralized Logging (rsyslog Configuration)

---

### System Information
- **Log Server:** log01-suat.gungor  
- **Role:** Central Syslog Server  
- **Protocol:** UDP / TCP 514  
- **Clients:** fw01, web01, rw01  

---

## Overview

In this lab, `log01` was configured as a centralized logging server using **rsyslog**. Centralized logging allows systems across the network to forward log data to a single location for monitoring, troubleshooting, and security analysis. This configuration ensures that firewall, server, and client logs are preserved even if the originating system becomes unavailable.

---

## Verifying rsyslog Service Status

Before modifying the configuration, the rsyslog service was verified to ensure it was installed, enabled, and running.

```bash
sudo systemctl status rsyslog
The service was confirmed to be active (running) and enabled at boot.

Installing Required Tools
The nano text editor was installed to allow configuration file editing.

bash
Copy code
sudo dnf install -y nano
Enabling Remote Syslog Reception
By default, rsyslog does not listen for remote log messages. The configuration file was edited to enable both UDP and TCP log reception on port 514.

bash
Copy code
sudo nano /etc/rsyslog.conf
The following lines were uncommented:

conf
Copy code
module(load="imudp")
input(type="imudp" port="514")

module(load="imtcp")
input(type="imtcp" port="514")
Restarting rsyslog
After saving the configuration changes, the rsyslog service was restarted to apply them.

bash
Copy code
sudo systemctl restart rsyslog
Verifying Listening Ports
To confirm that rsyslog was actively listening for incoming logs, the following command was run:

bash
Copy code
sudo ss -tulnp | grep 514
The output confirmed that rsyslog was listening on:

UDP 514

TCP 514

Client Log Forwarding Configuration
Client systems (including fw01 and web01) were configured to forward logs to the centralized log server (log01).

Each client’s rsyslog configuration file was edited:

bash
Copy code
sudo nano /etc/rsyslog.conf
The following line was added to forward logs to the log server:

conf
Copy code
*.* @172.16.50.5:514
For TCP-based forwarding, the following format can also be used:

conf
Copy code
*.* @@172.16.50.5:514
Restarting rsyslog on Clients
After configuration changes, rsyslog was restarted on each client system.

bash
Copy code
sudo systemctl restart rsyslog
Log Verification
To verify that logs were successfully received by the log server, test messages were generated on client systems.

bash
Copy code
logger "SEC350 test message from web01"
On log01, log files were monitored to confirm receipt of the message:

bash
Copy code
sudo tail -f /var/log/messages
The test messages were successfully received, confirming proper log forwarding.

Summary
In this deliverable, centralized logging was successfully implemented by:

Configuring log01 as a centralized rsyslog server

Enabling UDP and TCP log reception on port 514

Forwarding logs from firewall and server hosts

Verifying successful log transmission using test messages

This centralized logging setup provides a strong foundation for future security monitoring, incident response, and forensic analysis labs.
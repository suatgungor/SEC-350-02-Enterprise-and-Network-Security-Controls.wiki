# SEC350 – Lab 01  
## Centralized Logging (rsyslog Configuration)


## 1. System Information

| Field     | Value                         |
|-----------|-------------------------------|
| Hostname  | `log01-suat.gungor`           |
| Role      | Central Syslog Server         |
| Protocols | UDP 514 / TCP 514             |
| Clients   | `fw01`, `web01`, `rw01`       |


## 2. Overview

In this lab, `log01` was configured as a centralized logging server using **rsyslog**. Centralized logging allows systems across the network to forward logs to a single host for monitoring, troubleshooting, and security analysis. This ensures logs remain accessible even if the originating system becomes unavailable.


## 3. Verifying rsyslog Service Status

Before making changes, service status was verified to ensure rsyslog was installed, enabled, and running.

sudo systemctl status rsyslog

csharp
Copy code

The service was **active (running)** and enabled at boot.


## 4. Installing Required Tools

Nano was installed for configuration file editing.

sudo dnf install -y nano

pgsql
Copy code


## 5. Enabling Remote Syslog Reception

By default, rsyslog does not accept remote log messages. The configuration file was edited to enable both UDP and TCP reception on port 514.

sudo nano /etc/rsyslog.conf

lua
Copy code

The following lines were uncommented:

module(load="imudp")
input(type="imudp" port="514")

module(load="imtcp")
input(type="imtcp" port="514")

shell
Copy code


## 6. Restarting rsyslog

The service was restarted to apply changes.

sudo systemctl restart rsyslog

bash
Copy code


## 7. Verifying Listening Ports

The following command confirmed rsyslog was listening for incoming remote logs:

sudo ss -tulnp | grep 514

yaml
Copy code

Expected results:

- UDP 514 — listening
- TCP 514 — listening


## 8. Client Log Forwarding Configuration (fw01/web01/rw01)

Client systems were configured to forward logs to the centralized server:

sudo nano /etc/rsyslog.conf

pgsql
Copy code

Add the following line for **UDP-based forwarding**:

. @172.16.50.5:514

markdown
Copy code

For **TCP-based forwarding**, use double `@@`:

. @@172.16.50.5:514

perl
Copy code


## 9. Restarting rsyslog on Clients

After editing, each client was restarted:

sudo systemctl restart rsyslog

bash
Copy code


## 10. Generating Test Logs

A test log message was generated from a client:

logger "SEC350 test message from web01"

nginx
Copy code


## 11. Log Verification on Server (log01)

To verify receipt, logs were observed on the log server:

sudo tail -f /var/log/messages

pgsql
Copy code

Test messages were successfully observed, confirming proper log forwarding.


## 12. Result

Centralized logging was successfully implemented using rsyslog. Client logs were forward
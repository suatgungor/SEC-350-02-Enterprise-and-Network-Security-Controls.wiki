## 🎯 Purpose

Accurate timestamps are critical when analyzing logs across multiple systems and networks.  
Without timezone awareness and high-precision timestamps, correlating events between hosts becomes difficult and unreliable.

This entry documents how **timestamp fidelity** was improved on Linux systems used in **SEC350** to support forensic analysis and centralized logging.

---

## 🖥️ Operating Systems Covered

- **Xubuntu** (`rw01`, `mgmt01`)
- **Rocky Linux** (`web01`, `log01`)
- **VyOS** (`fw01`)

---

## ⚠️ Problem: Default Syslog Limitations

By default, many Linux systems:

- ❌ Do not include timezone offsets  
- ❌ Use low-precision timestamps  
- ❌ Do not include the year in forwarded logs  

### Example: Low-Fidelity Timestamp
```text
Feb  3 15:21:17 sshd[1234]: Failed password for invalid user
Missing Critical Information
Timezone

Year

Sub-second precision

This makes accurate cross-system log correlation difficult.

🛠️ Solution: Enable High-Precision Timestamps (rsyslog)
Systems Affected
Xubuntu

Rocky Linux

Both operating systems use rsyslog, and the fix is identical.

📄 File Modified
/etc/rsyslog.conf
✏️ Configuration Change
The following line was commented out:

# $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
When this line is commented, rsyslog defaults to:

RSYSLOG_FileFormat
✅ What This Enables
Year included

Timezone offset included

High-precision timestamps (milliseconds)

Forensic-ready log entries

🔄 Restart rsyslog
After modifying the configuration:

sudo systemctl restart rsyslog
📈 Result: Improved Timestamp Format
High-Fidelity Log Example
2026-02-03T15:21:17.482-05:00 web01 sshd[2273]: Failed password for invalid user
✅ Improvements Achieved
✔ Year included

✔ Timezone offset included

✔ High-precision timestamps

✔ Centralized log correlation ready

✔ Forensic timeline accuracy

⏱️ VyOS Timezone Behavior
VyOS logging differs from Linux rsyslog:

Uses local timezone

Defaults to UTC

Provides consistent timestamps

Successfully forwards logs to log01

Once received by log01, timestamp normalization and long-term storage can be applied centrally.

📌 Best Practice Observations
Timestamp normalization should occur at the log server or SIEM

Timezone and year are essential for forensic analysis

Centralized logging simplifies correlation across:

WAN

DMZ

LAN

High-precision timestamps reduce ambiguity during incident response

📚 References
rsyslog Documentation
https://www.rsyslog.com/doc/

Linux Logging Best Practices (Red Hat)
https://www.redhat.com/sysadmin/linux-log-files

🧠 Reflection
Improving timestamp fidelity significantly enhanced log usability and event correlation across multiple systems.
This configuration will be reused throughout the course as additional hosts and log sources are introduced.
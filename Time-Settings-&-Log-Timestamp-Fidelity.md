
Purpose

Accurate timestamps are critical when analyzing logs across multiple systems and networks. Without timezone and high-precision timestamps, correlating events between hosts becomes difficult and unreliable. This entry documents how timestamp fidelity was improved on Linux systems used in SEC350.

Operating Systems Covered

Xubuntu (rw01, mgmt01)

Rocky Linux (web01, log01)

VyOS (fw01)

Problem: Default Syslog Limitations

By default, many Linux systems:

Do not include timezone offsets in syslog entries

Use low-precision timestamps

Do not include the year in forwarded logs

Example of a low-fidelity timestamp:

Feb  3 15:21:17 sshd[1234]: Failed password for invalid user


This format lacks:

Timezone

Year

High-precision timing

Solution: Enable High-Precision Timestamps in rsyslog
Xubuntu & Rocky Linux

Both operating systems use rsyslog, and the fix is nearly identical.

File Modified
/etc/rsyslog.conf

Change Made

The following line was commented out to enable high-precision timestamps:

# $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat


When this line is commented, rsyslog uses the RSYSLOG_FileFormat, which includes:

Year

Timezone offset

High-precision timestamps

Restart rsyslog

After modifying the configuration, rsyslog must be restarted:

sudo systemctl restart rsyslog

Resulting Improved Timestamp Format

Example of a high-fidelity log entry:

2026-02-03T15:21:17.482-05:00 web01 sshd[2273]: Failed password for invalid user

Improvements Achieved

✅ Year included

✅ Timezone offset included

✅ High-precision timestamps

✅ Suitable for centralized log correlation

VyOS Timezone Behavior

VyOS logging is more limited than Linux rsyslog, but:

VyOS logs local timezone

Default timezone is UTC

Timestamp format is consistent for forwarding to a remote syslog server

VyOS authentication events were successfully forwarded to log01, where timestamp normalization and long-term storage can occur.

Best Practice Observations

Timestamp normalization should occur at the log server or SIEM

Including timezone and year is essential for forensic timelines

Centralized logging simplifies correlation across WAN, DMZ, and LAN systems

References

rsyslog Documentation
https://www.rsyslog.com/doc/

Linux Logging Best Practices
https://www.redhat.com/sysadmin/linux-log-files

Reflection

Improving timestamp fidelity significantly enhanced log usability and event correlation. This configuration will be reused throughout the course as additional systems and log sources are introduced.
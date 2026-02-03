# Deliverable 9 – Time Settings & Log Timestamp Fidelity

Accurate timestamps are essential for analyzing and correlating logs across multiple systems. When logs do not include the year, timezone, or precise timing information, it becomes difficult to reliably reconstruct events or compare activity between hosts. This is especially important in a lab environment where logs are being collected from multiple systems across different network segments.

To improve timestamp accuracy, high-precision logging was enabled on Linux systems using rsyslog. By modifying the rsyslog configuration file and disabling the traditional timestamp format, logs began including the full date, timezone offset, and sub-second precision. After restarting the rsyslog service, log entries were produced in a consistent, high-fidelity format suitable for centralized logging and forensic analysis. VyOS logs were forwarded to the log server, where timestamps can be normalized and correlated with other system logs.

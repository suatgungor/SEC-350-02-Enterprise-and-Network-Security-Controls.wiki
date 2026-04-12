
During this lab, we ran into several issues that required step-by-step troubleshooting to resolve.

---

## 1. Network connectivity and RIP on edge01

The first major issue occurred early on when **network connectivity was not working correctly**. Devices were unable to communicate properly, and certain packets were not being received.

After investigating the routing configuration, we discovered that the problem was caused by an **incorrect RIP (Routing Information Protocol) configuration on `edge01`**. Because RIP was not properly advertising or learning routes, traffic was not being routed between networks.

**Resolution:** Once the RIP configuration was corrected, connectivity was restored and the rest of the lab could proceed.

---

## 2. mgmt02 internet access and NAT

Another issue we encountered was **giving mgmt02 internet access**. Even after adding firewall rules, we were unable to ping external addresses such as `8.8.8.8`.

**Resolution:** This was resolved by properly configuring **NAT (masquerading)** on the firewall. Specifically, we added a rule to translate traffic from the internal management network (`172.16.200.0/28`) to the WAN interface. After this change, mgmt02 was able to reach the internet successfully.

---

## 3. Software installation on mgmt02 (browser)

We also faced challenges when **installing software on mgmt02**. Initially, attempts to install a browser using PowerShell failed because the downloaded file was incomplete or not properly installed.

**Resolution:** After verifying the file path and re-running the installation commands, we were able to successfully install and use a browser.

---

## 4. Wazuh agent status “pending”

A minor issue occurred in **Wazuh** where a newly added agent appeared as **“pending”** instead of **“active.”**

**Resolution:** This was resolved by **refreshing the dashboard**, after which the agent status updated correctly.

---

## 5. Wazuh event log filters and Windows event IDs

While working with **Wazuh event logs**, there was confusion about which event codes to use. Initially, incorrect filters were applied, resulting in no data being shown.

**Resolution:** By inspecting actual logs, we identified the correct event IDs:

| Event ID | Meaning              |
|---------:|----------------------|
| **4624** | Successful logon     |
| **4625** | Failed logon           |

Once the correct filters were used, we were able to successfully complete the required deliverables.

---

## Summary

Overall, each issue was resolved through **systematic troubleshooting**: verifying configurations and adjusting settings step by step rather than making assumptions. This approach helped ensure that problems were identified accurately and fixed efficiently. 

# Also I would like to give credit to Kenneth(https://github.com/Foren-Ken) for trouble shooting my systems when he didnt have to and helping me figure out the RIP problem and Joe since he also helped us figure out the RIP problem
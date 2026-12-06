# 01 — Wazuh SOC Lab

## Project Overview

For this project, I built a virtual Security Operations Center (SOC) using Wazuh to monitor security events, detect suspicious activity, and automate incident response across Windows and Ubuntu endpoints.

The lab focuses on centralized log collection, security event analysis, custom dashboards, file integrity monitoring, and detection rule development.

## Lab Architecture
The virtual network consists of three VMs running on VMware Workstation Pro:
- Wazuh Server (Ubuntu Server): Centralized log collection and security monitoring.
- Ubuntu Endpoint: Linux security and SSH activity.
- Windows 11 Endpoint: Windows security events.
  
<img width="663" height="552" alt="01-wazuh-arch" src="https://github.com/user-attachments/assets/3f6bdb9a-c9d8-4fb0-b367-743fe5d5ed1d" />


---

## 1 — Wazuh Server

Wazuh was installed on an Ubuntu virtual machine. After installation, I verified that the Wazuh dashboard was accessible through a web browser using the server's IP address.

Wazuh agents collect and forward logs from endpoints to the Wazuh manager, where events are analyzed against detection rules. The Wazuh indexer stores and indexes security data, and can be searched in the Wazuh dashboard.

## 2 — Wazuh Agents and Sysmon

I installed Wazuh agents on the Windows 11 and Ubuntu endpoints and registered with the Wazuh manager.
During deployment, I ran into connectivity issues caused by an incorrect manager IP address. After reviewing the agent configuration file (ossec.conf), I corrected the IP address and confirmed that the agent was able to connect.

<img width="1382" height="742" alt="02-wazuh-ossec" src="https://github.com/user-attachments/assets/f0cc30c7-0cd3-44da-a487-bff99c6367a0" />


Sysmon was installed on both Windows and Linux endpoints to collect more detailed system activity, including process creation and network connections. Since Sysmon can generate a large volume of logs, I used the SwiftOnSecurity Sysmon configuration file on the Windows endpoint to filter events and reduce unnecessary logging.

The Wazuh agent ossec.conf file was updated to collect and forward the additional events to the Wazuh manager.

Event collection unexpectedly stopped following a configuration change. I checked the agent service status and noticed it was stopped, so I restarted the service and verified that events were being collected.

<img width="1203" height="313" alt="03-wazuh-agents" src="https://github.com/user-attachments/assets/0525240c-c56d-41ca-8577-85b01f379ace" />


## 3 — Security Events

To verify log collection, I generated security events by enabling accounts, resetting passwords, creating and deleting users, and modifying group memberships.

<img width="685" height="419" alt="04-wazuh-generated" src="https://github.com/user-attachments/assets/b08dfb99-ff05-4a5a-8879-9782b11a8781" />


I reviewed the alerts in Wazuh and checked the event IDs, affected systems, user accounts, timestamps, and source IP addresses. This helped me understand what happened, when and where it happened, and which users and systems were involved.

<img width="1192" height="1255" alt="05-wazuh-events" src="https://github.com/user-attachments/assets/f5fd66b3-04c6-4b46-91cb-423a2b3b44e6" />


Here are a few of the Event IDs that I investigated:
- 4720: User account created
- 4722: User account enabled
- 4724: Attempt to reset and account password
- 4726: User account deleted
- 4732: Member added to a security-enabled local group

## 4 — SOC Dashboards

I created custom Wazuh dashboards to make it easier to identify unusual authentication activity and account changes without having to search through individual logs.

The dashboards include:
- Failed Windows logons
- Windows user account changes over time
- Failed SSH authentication attempts

<img width="1219" height="617" alt="06-wazuh-dashboard" src="https://github.com/user-attachments/assets/3fa105c6-6a79-41a1-a0a3-024813214f24" />


A sudden jump in failed logins or unexpected account changes can indicate suspicious activity.

## 5 — File Integrity Monitoring and Custom Rules

**File Integrity Monitoring**

I configured File Integrity Monitoring (FIM) in Wazuh to monitor changes to files and directories on both Windows and Ubuntu endpoints. This helps detect unauthorized changes to sensitive files and system configurations.

I tested the configuration by modifying monitored files and confirmed that Wazuh detected the changes and generated the appropriate alerts.

<img width="1218" height="775" alt="07-wazuh-fim" src="https://github.com/user-attachments/assets/8f8080b6-9d91-41f3-95da-395a07825745" />


**Custom Detection Rules**

I used ChatGPT to help develop a custom Wazuh detection rule that matches Windows Event ID 4722 (user account enabled) and the built-in Guest account username. This account is disabled by default, and unexpected activation could indicate that a threat actor is attempting to establish or maintain unauthorized access to the system.

The rule initially did not work because of an incorrect parent rule ID. After reviewing the rule logic, I identified and corrected the issue.

<img width="1089" height="257" alt="08-wazuh-xml" src="https://github.com/user-attachments/assets/81dfb0d3-06b8-4a1b-9d7e-d9804a002582" />

To validate the rule, I enabled the Guest account and confirmed that Wazuh generated an alert associated with the custom rule ID.

<img width="600" height="80" alt="09-wazuh-rule" src="https://github.com/user-attachments/assets/db113de0-cccc-4ad6-aeee-2ca7b17253b9" />

To further validate the rule, I would test whether enabling other user accounts generates false positives.

## 6 — Active Response

I configured Wazuh Active Response to automatically block source IP addresses after repeated failed SSH login attempts. The custom rule detects multiple failures from the same IP address within a set period of time, and triggers the firewall-drop command once the threshold is reached.

I used a low detection threshold to make testing easier in the lab. In a production environment, increasing the threshold to 5–10 failed login attempts and temporarily blocking the source IP address could help reduce disruptions to legitimate users.

**Active Response Configuration**

- Target Service: SSH
- Trigger Rule ID: 100101
- Correlation Timeframe: 120 seconds 
- Detection Threshold: 3 failed attempts from the same source IP address
- Response Command: firewall-drop 
- Block Duration: No automatic expiration 
- Location: Ubuntu endpoint

<img width="1106" height="215" alt="10-wazuh-custom-rule" src="https://github.com/user-attachments/assets/c474127f-a415-440a-a4cd-1cc0a25bc39a" />

<img width="321" height="114" alt="11-wazuh-active-response" src="https://github.com/user-attachments/assets/d8df767f-b349-4cea-9443-1764554d1d22" />


## 7 — Security Incident Investigation

**Incident Summary**
- Incident: Simulated SSH brute-force attempt (T1110)
- Detected: November 28, 2026, 13:24:54
- Detection Source: Wazuh - rule 100101
- Source IP: 192.168.23.131
- Destination IP: 192.168.23.130 (Ubuntu Server)
- Classification: True positive
- Status: Contained - Source IP blocked

**Scenario**
To test the Active Response configuration, I simulated a brute-force attempt by making multiple unsuccessful SSH login attempts from the Windows VM to the Ubuntu endpoint.

<img width="775" height="285" alt="12-wazuh-brute-force" src="https://github.com/user-attachments/assets/145f8a23-a4c3-41fc-9723-b480f51d4a83" />

**Detection/Investigation**
The Wazuh agent collected the SSH authentication logs and forwarded them to the Wazuh manager. An alert was generated when the conditions of the custom detection rule were met.

<img width="1209" height="507" alt="13-wazuh-firewall-drop" src="https://github.com/user-attachments/assets/cc48e598-c0de-4149-b280-ad10b8a114bc" />

Multiple failed login attempts from the same source IP address within a short period of time indicated a possible brute-force attack. However, failed login attempts alone do not confirm that an account was compromised. Further investigation is needed to identify any successful logins or unauthorized activity.

**Containment**
Wazuh Active Response executed the firewall-drop command, blocking traffic from the source IP address and preventing further SSH login attempts from the same source.

**Recommendations**
- Use SSH key-based authentication and disable password authentication where possible.
- Restrict SSH access to authorized systems.
- Adjust detection thresholds and blocking durations to minimize disruptions to legitimate users.

In a production environment, IP addresses could be added to an allowlist to minimize service disruptions. However, activity from these addresses should still be monitored, as a trusted IP address does not necessarily mean a trusted user or device.

## Key Takeaways

One of my biggest takeaways from this project was the importance of testing and validating security configurations. Receiving security events does not guarantee that alerts or automated responses will work as expected. Each step needs to be tested individually.

It was also valuable to apply many of the technical concepts I've taught throughout my career, particularly networking and operating systems in the context of security monitoring and incident response.

## References
I used the MyDFIR Wazuh SOC Lab Challenge as a guide to build this lab. The configurations, screenshots, testing, troubleshooting, and findings documented in this project reflect my own hands-on work.

- [Wazuh SOC Lab Challenge](https://www.youtube.com/watch?v=duEibRGYMHo)
- [Wazuh Documentation](https://documentation.wazuh.com/)
- [SwiftOnSecurity](https://github.com/SwiftOnSecurity/sysmon-config?utm_source=chatgpt.com)
- [Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)

# 01 — Wazuh SOC Lab
Security Monitoring, Threat Detection, Incident Response
## Project Overview

Woof Technologies, a simulated organization, requires centralized visibility into endpoint activity to identify security threats and support incident investigations.

This project establishes a centralized security monitoring environment using Wazuh to collect and analyze security events across Windows and Linux endpoints.

File integrity monitoring, custom detection rules, and automated response policies were implemented to detect suspicious activity and respond to potential threats. Simulated security incidents were used to validate detection capabilities and evaluate the effectiveness of automated containment.

The project also addresses how detection thresholds and response policies can be configured to minimize disruptions to legitimate users.

## Lab Architecture
The security monitoring environment consists of three virtual machines running on VMware Workstation Pro:
- Wazuh Server (Ubuntu Server): Centralized security event collection, detection, and analysis.
- Ubuntu Endpoint: Linux security monitoring and SSH activity.
- Windows 11 Endpoint: Windows security monitoring and endpoint activity.
  
<img width="663" height="552" alt="01-wazuh-arch" src="https://github.com/user-attachments/assets/3f6bdb9a-c9d8-4fb0-b367-743fe5d5ed1d" />


---

## 1 — Wazuh Server

Wazuh was deployed on an Ubuntu virtual machine to centralize security event collection, threat detection, and analysis. After installation, I verified access to the management dashboard using the server's IP address.

Wazuh agents forward endpoint logs to the manager, where events are analyzed against detection rules. The indexer stores security data, allowing analysts to search events, investigate alerts, and monitor endpoint activity through the dashboard.

Centralized monitoring allows security analysts to investigate activity across multiple systems without reviewing logs on each endpoint individually.

## 2 — Wazuh Agents and Sysmon

Wazuh agents were deployed on both endpoints and registered with the Wazuh manager to establish centralized security event collection.

An incorrect manager IP address initially prevented agent communication. I corrected the address in ossec.conf, restoring connectivity between the agents and the manager.

<img width="1382" height="742" alt="02-wazuh-ossec" src="https://github.com/user-attachments/assets/f0cc30c7-0cd3-44da-a487-bff99c6367a0" />


Sysmon was deployed on the Windows and Linux endpoints to provide additional visibility into system activity, including process creation and network connections.

To manage log volume on the Windows endpoint, I applied the SwiftOnSecurity Sysmon configuration to filter events and prioritize activity relevant to security monitoring.

The Wazuh agent configuration (ossec.conf) was updated to collect and forward the additional events.

Event collection stopped following a configuration change. I checked the agent service and found that it was not running. Restarting the service restored log collection.

<img width="1203" height="313" alt="03-wazuh-agents" src="https://github.com/user-attachments/assets/0525240c-c56d-41ca-8577-85b01f379ace" />

Maintaining agent connectivity and verifying event collection are important for identifying monitoring gaps that could prevent suspicious activity from being detected.

## 3 — Security Events

To validate security event collection, I generated events associated with account creation, account activation, password resets, account deletion, and security group membership changes.

<img width="685" height="419" alt="04-wazuh-generated" src="https://github.com/user-attachments/assets/b08dfb99-ff05-4a5a-8879-9782b11a8781" />


I reviewed the event IDs, timestamps, source IP addresses where available, affected systems, and user accounts to establish the sequence of activity and identify the accounts and endpoints involved.

<img width="1192" height="1255" alt="05-wazuh-events" src="https://github.com/user-attachments/assets/f5fd66b3-04c6-4b46-91cb-423a2b3b44e6" />

Monitoring account management activity helps identify unexpected account changes and provides evidence when investigating potentially unauthorized administrative activity.

**Windows Security Events Reviewed**
- 4720: User account created
- 4722: User account enabled
- 4724: Attempt to reset an account password
- 4726: User account deleted
- 4732: Member added to a security-enabled local group

## 4 — SOC Dashboards

Custom Wazuh dashboards were developed to provide centralized visibility into authentication failures and account management activity. These visualizations help security analysts identify unusual patterns and prioritize activity requiring further investigation.

The dashboards include:
- Failed Windows logons.
- Windows user account changes over time.
- Failed SSH authentication attempts.

<img width="1219" height="617" alt="06-wazuh-dashboard" src="https://github.com/user-attachments/assets/3fa105c6-6a79-41a1-a0a3-024813214f24" />

Increases in authentication failures or unexpected account changes may indicate suspicious activity. These events should be reviewed alongside other security logs and normal user activity before determining whether they represent a security incident.

## 5 — File Integrity Monitoring and Custom Rules

**File Integrity Monitoring**

File Integrity Monitoring (FIM) was configured on both endpoints to detect changes to monitored files and directories, providing visibility into potentially unauthorized modifications.

I modified monitored files and verified that Wazuh detected the changes and generated alerts.

<img width="1218" height="775" alt="07-wazuh-fim" src="https://github.com/user-attachments/assets/8f8080b6-9d91-41f3-95da-395a07825745" />

File integrity monitoring helps identify unexpected changes to sensitive files and system configurations that may require further investigation.


**Custom Detection Rules**

Unexpected activation of the built-in Windows Guest account may indicate unauthorized account activity. To monitor for this behavior, I developed a custom Wazuh detection rule with assistance from ChatGPT that identifies when the Guest account is enabled (Event ID 4722).

An incorrect parent rule ID initially prevented the rule from triggering. I reviewed the rule logic and corrected the ID.

<img width="1089" height="257" alt="08-wazuh-xml" src="https://github.com/user-attachments/assets/81dfb0d3-06b8-4a1b-9d7e-d9804a002582" />

Enabling the Guest account triggered the custom alert, confirming that the rule detected the intended activity.

<img width="600" height="80" alt="09-wazuh-rule" src="https://github.com/user-attachments/assets/db113de0-cccc-4ad6-aeee-2ca7b17253b9" />

Additional testing is needed to confirm that enabling other user accounts does not trigger the Guest account alert.

## 6 — Active Response

To limit repeated unauthorized SSH authentication attempts, Wazuh Active Response was configured to automatically block source IP addresses associated with brute-force activity.
Automated containment can reduce the time between detecting suspicious activity and taking action to limit further attempts.

A low detection threshold was used to validate the response in a controlled environment. In production, detection thresholds and block durations should reflect normal authentication activity, security requirements, and the potential impact on legitimate users.

**Active Response Configuration**

- Target Service: SSH
- Trigger Rule ID: 100101
- Correlation Timeframe: 120 seconds 
- Detection Threshold: 3 failed attempts from the same source IP address
- Response Command: firewall-drop 
- Block Duration: No automatic expiration 
- Location: Ubuntu endpoint

<img width="1106" height="215" alt="10-wazuh-custom-rule" src="https://github.com/user-attachments/assets/c474127f-a415-440a-a4cd-1cc0a25bc39a" />
Custom Wazuh rule configured to detect repeated failed SSH login attempts from the same IP address.

<img width="321" height="114" alt="11-wazuh-active-response" src="https://github.com/user-attachments/assets/d8df767f-b349-4cea-9443-1764554d1d22" />
Active Response configured to block the source IP address when the custom detection rule is triggered.


## 7 — Security Incident Investigation

**Incident Summary**
- Incident: Simulated SSH brute-force attempt
- Detected: November 28, 2026, 13:24:54
- Detection Source: Wazuh - rule 100101
- Source IP: 192.168.23.131 (Windows 11)
- Destination IP: 192.168.23.130 (Ubuntu Endpoint)
- MITRE ATT&CK: T1110 — Brute Force
- Classification: True positive
- Status: Source IP blocked; investigation limited to detection and containment

**Investigation Findings**

- Repeated failed SSH login attempts from the same IP address triggered a brute-force alert.
- Successful SSH logins were not reviewed. Potential account compromise remains unverified.

<img width="775" height="285" alt="12-wazuh-brute-force" src="https://github.com/user-attachments/assets/145f8a23-a4c3-41fc-9723-b480f51d4a83" />

<img width="1209" height="507" alt="13-wazuh-firewall-drop" src="https://github.com/user-attachments/assets/cc48e598-c0de-4149-b280-ad10b8a114bc" />


**Containment**

Wazuh Active Response blocked the source IP address using the firewall-drop command.

**Recommendations**
- Review successful SSH logins associated with the suspicious activity to identify potential account compromise.
- Use SSH key-based authentication and disable password authentication where possible.
- Restrict SSH access to authorized systems.
- Adjust alert thresholds and IP block durations to avoid disrupting legitimate users.
  
In production, IP addresses could be added to an allowlist where justified by operational requirements. Activity from these addresses should still be monitored, as a trusted IP address does not necessarily indicate a trusted user or device.

## Project Outcomes and Production Considerations

The Wazuh environment establishes centralized security monitoring for Windows and Linux endpoints within Woof Technologies.

Security event collection, file integrity monitoring, custom detection rules, and automated response capabilities provide a foundation for identifying suspicious activity and responding to potential threats.

Testing demonstrated that successful log collection does not guarantee effective detection or containment. Event collection, detection rules, and automated responses must be validated individually to identify configuration issues and monitoring gaps.

In production, detection thresholds, log retention, and automated response policies would need to be adjusted based on security requirements, normal system activity, and operational impact.

This environment provides the foundation for centralized security monitoring of the Active Directory infrastructure implemented in subsequent projects.

## References
The MyDFIR Wazuh SOC Lab Challenge was used as a reference for the initial environment deployment. The configurations, screenshots, testing, troubleshooting, and findings documented in this project reflect my own hands-on work.

- [Wazuh SOC Lab Challenge](https://www.youtube.com/watch?v=duEibRGYMHo)
- [Wazuh Documentation](https://documentation.wazuh.com/)
- [SwiftOnSecurity](https://github.com/SwiftOnSecurity/sysmon-config)
- [Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)

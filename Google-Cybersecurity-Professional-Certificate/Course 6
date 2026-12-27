# Course 6: Sound the Alarm – Detection and Response

## 1. Security Incident Detection and Response

A **security incident** is an event that threatens the confidentiality, integrity, or availability of an organization's information systems or data.

**Incident detection and response** involves identifying suspicious activity, investigating whether it is a security incident, and taking appropriate action to limit its impact.

### Incident Response Lifecycle

The incident response lifecycle provides a structured approach to handling security incidents.

1. **Preparation:** Establish incident response plans, assign responsibilities, prepare tools, and train response teams.
2. **Detection and Analysis:** Monitor systems, identify suspicious activity, investigate alerts, and verify whether an incident has occurred.
3. **Containment, Eradication, and Recovery:**
   - **Containment:** Limit the spread and impact of the incident.
   - **Eradication:** Remove the threat and its underlying cause.
   - **Recovery:** Restore affected systems and return operations to normal.
4. **Post-Incident Activity:** Document findings, review the response, identify improvements, and update security procedures.

### Incident Response Teams

Incident response teams coordinate the investigation and management of security incidents.

Common responsibilities include:
- Detecting and investigating suspicious activity.
- Coordinating technical response activities.
- Communicating with relevant teams and stakeholders.
- Maintaining incident documentation.
- Escalating incidents when necessary.

An effective response requires communication, collaboration, and clearly defined responsibilities.

## 2. Incident Documentation and Investigation

Documentation helps security teams maintain an accurate record of an incident, the actions taken, and the evidence collected.

### Incident Handler's Journal

An incident handler's journal records important information throughout an investigation, including:
- Date and time of observations.
- Description of suspicious activity.
- Systems or assets involved.
- Investigation steps performed.
- Findings and actions taken.
- Relevant evidence and conclusions.

### Evidence Collection

Digital evidence must be collected and documented carefully so that it can be reviewed and its integrity maintained.

A **chain of custody** is a documented record of how evidence is collected, handled, transferred, and stored.

### Incident Triage

**Triage** is the process of assessing and prioritizing security alerts or incidents.

Analysts consider factors such as severity, potential impact, urgency, and available evidence to determine which incidents require immediate attention.

### Indicators of Compromise (IOCs)

An **Indicator of Compromise (IOC)** is evidence that may suggest a system or network has been compromised.

Examples include:
- Suspicious IP addresses.
- Unusual domain names.
- Unexpected network connections.
- Suspicious file hashes.
- Unusual system or account activity.

Investigative tools such as VirusTotal can help analysts examine suspicious file hashes and other artifacts.

### Cybersecurity Playbooks

A **playbook** is a documented set of procedures that guides analysts through responding to a specific type of security incident.

For example, a phishing incident playbook may describe how to investigate a suspicious message, assess its impact, and coordinate the response.

## 3. Network Monitoring and Packet Analysis

**Network monitoring** involves observing network traffic to identify unusual activity, performance issues, and potential security threats.

### Network Traffic

Network traffic is the data transmitted between devices across a network.

Analysts monitor traffic flows to identify suspicious communication patterns, unauthorized connections, and possible data exfiltration.

**Data exfiltration** is the unauthorized transfer of data from an organization or system to an external destination.

### Packets and Packet Captures

A **packet** is a formatted unit of data transmitted across a network.

A packet capture (PCAP) is a record of network packets collected for analysis.

Packet analysis helps security analysts:
- Examine communication between devices.
- Identify source and destination addresses.
- Review network protocols.
- Investigate unusual traffic patterns.
- Detect potentially malicious communication.

### Packet Sniffers

A **packet sniffer** is a tool used to capture and inspect network traffic.

Tools covered in this course include:

- **Wireshark:** A graphical network protocol analyzer used to inspect packets and examine network communications.
- **tcpdump:** A command-line packet analyzer used to capture and filter network traffic.

Filtering commands help analysts focus on relevant packets instead of examining all captured traffic.

## 4. Logs and Security Monitoring

A **log** is a record of events that occur within an operating system, application, network device, or security tool.

Logs provide information that helps analysts investigate events and identify suspicious activity.

### Common Log Information

Depending on the source and format, logs may contain:
- Timestamps.
- Source and destination IP addresses.
- User or account information.
- Event descriptions.
- Activity status.
- System or application details.

### Log Management

Effective log management involves collecting, storing, organizing, and reviewing log data.

**Log ingestion** is the process of collecting log data from different sources and bringing it into a system for analysis.

Centralized log collection helps security teams investigate activity across multiple systems.

## 5. Intrusion Detection Systems (IDS) and Network Intrusion Detection Systems (NIDS)

An **Intrusion Detection System (IDS)** monitors activity to identify possible security threats and generate alerts.

A **Network Intrusion Detection System (NIDS)** monitors network traffic for suspicious patterns or potential attacks.

IDS tools analyze activity using detection methods such as signatures.

### Detection Signatures

A **detection signature** is a set of rules or patterns used to identify known suspicious or malicious activity.

Signatures can help identify specific patterns in network traffic or system activity.

### Suricata

**Suricata** is an open-source network threat detection tool that can function as an IDS, Intrusion Prevention System (IPS), and network security monitoring tool.

In this course, Suricata is introduced through:
- Examining detection signatures.
- Understanding alerts and events.
- Reviewing log information.
- Identifying potentially malicious network traffic.

## 6. Security Information and Event Management (SIEM)

A **Security Information and Event Management (SIEM)** system collects and analyzes security-related data from multiple sources.

SIEM tools help analysts identify suspicious patterns, investigate alerts, and monitor security events across an organization.

### SIEM Functions

- Collecting and centralizing logs.
- Monitoring security events.
- Correlating information from different sources.
- Generating alerts for suspicious activity.
- Supporting incident investigation.
- Searching and analyzing event data.

### Splunk

**Splunk** is a platform used to search, monitor, and analyze machine-generated data, including security logs.

Security analysts can use Splunk queries to:
- Search collected log data.
- Filter events.
- Identify suspicious activity.
- Investigate alerts.
- Examine patterns across security events.

### Google SecOps (Chronicle)

**Google SecOps**, formerly known as Chronicle, is a security operations platform that helps organizations collect, search, and analyze security telemetry.

It supports security investigations by allowing analysts to search and examine security events from different sources.

### SIEM and SOAR

- **SIEM:** Collects and analyzes security event data to help detect and investigate threats.
- **SOAR (Security Orchestration, Automation, and Response):** Helps coordinate and automate security operations and response workflows.

These technologies support security teams by improving visibility, investigation, and incident response.

## 7. Important Tools Covered

| Tool | Purpose |
|---|---|
| Wireshark | Capturing and analyzing network packets |
| tcpdump | Capturing and filtering network traffic through the command line |
| VirusTotal | Investigating suspicious files and file hashes |
| Suricata | Network threat detection and security monitoring |
| Splunk | Searching and analyzing logs and security events |
| Google SecOps (Chronicle) | Searching and analyzing security telemetry |
| SIEM | Centralized security event monitoring and investigation |
| SOAR | Coordinating and automating security response workflows |

## 8. Key Concepts to Remember

- **Security Incident:** An event that threatens an organization's systems or information.
- **Incident Response:** The process of detecting, investigating, containing, and recovering from security incidents.
- **IOC:** Evidence that may indicate a security compromise.
- **Chain of Custody:** Documentation of how evidence is handled and transferred.
- **Triage:** Assessing and prioritizing incidents or alerts.
- **Packet Capture:** Recording network packets for analysis.
- **Packet Sniffer:** A tool used to capture and inspect network traffic.
- **Data Exfiltration:** Unauthorized transfer of data outside an organization.
- **Log Ingestion:** Collecting log data into a system for analysis.
- **IDS:** A system that detects suspicious activity and generates alerts.
- **NIDS:** An IDS that monitors network traffic.
- **Detection Signature:** A rule or pattern used to identify suspicious activity.
- **SIEM:** A platform for collecting and analyzing security event data.
- **SOAR:** Technology that helps automate and coordinate security response workflows.

## Practical Learning Outcomes

After completing this course, I can describe the incident response lifecycle, understand the responsibilities involved in incident handling, interpret network packets, investigate suspicious artifacts, understand logs and detection signatures, and explain how IDS and SIEM tools support security monitoring.

**Portfolio Activity:** Create an incident handler's journal documenting an investigation, including observations, evidence, actions, and findings.

# Course 2: Play It Safe – Manage Security Risks

## 1. Security Domains

Security domains are areas of cybersecurity that organize different security responsibilities and practices.

The eight CISSP security domains are:

1. **Security and Risk Management:** Managing security policies, risks, governance, and compliance.
2. **Asset Security:** Protecting organizational information and assets.
3. **Security Architecture and Engineering:** Designing and implementing secure systems.
4. **Communication and Network Security:** Protecting networks and communications.
5. **Identity and Access Management (IAM):** Managing identities, authentication, and access permissions.
6. **Security Assessment and Testing:** Evaluating security controls and identifying weaknesses.
7. **Security Operations:** Monitoring systems, managing incidents, and maintaining security.
8. **Software Development Security:** Integrating security into software development.

## 2. Threats, Risks, and Vulnerabilities

- **Threat:** Anything that has the potential to cause harm to an organization or its systems.
- **Vulnerability:** A weakness in a system, application, or process that could be exploited.
- **Risk:** The possibility of damage or loss when a threat exploits a vulnerability.
- **Exploit:** A technique used to take advantage of a vulnerability.
- **Risk Mitigation:** Actions taken to reduce the likelihood or impact of security risks.

Common threats include:
- Malware
- Phishing
- Social engineering
- Insider threats
- Password attacks
- Denial-of-Service (DoS) attacks

### Risk Management

Risk management is the process of identifying, assessing, prioritizing, and addressing security risks.

Common approaches to handling risks:

- **Risk Avoidance:** Eliminating activities that create unacceptable risks.
- **Risk Mitigation:** Implementing controls to reduce risks.
- **Risk Transfer:** Shifting some financial responsibility for a risk to another party, such as through insurance.
- **Risk Acceptance:** Acknowledging a risk and deciding to tolerate it.

## 3. Security Frameworks and Controls

A security framework is a structured collection of guidelines, standards, and best practices that helps organizations manage cybersecurity risks.

Security controls are safeguards used to protect organizational assets.

Three main categories:

- **Administrative Controls:** Security policies, procedures, employee training, and background checks.
- **Technical Controls:** Firewalls, encryption, antivirus software, and access controls.
- **Physical Controls:** Locks, security cameras, fences, and access badges.

### CIA Triad

The CIA triad is a fundamental information security model.

- **Confidentiality:** Ensures information is accessible only to authorized individuals.
- **Integrity:** Ensures information remains accurate, complete, and protected from unauthorized modification.
- **Availability:** Ensures systems and information remain accessible when needed.

Examples:
- Confidentiality: Encryption and access restrictions.
- Integrity: Hashing and digital signatures.
- Availability: Backups and redundant systems.

### NIST Frameworks

NIST stands for the National Institute of Standards and Technology.

The NIST Cybersecurity Framework (CSF) helps organizations understand, assess, and manage cybersecurity risks.

Its six core functions in CSF 2.0 are:

1. **Govern:** Establish cybersecurity strategy, policies, and responsibilities.
2. **Identify:** Understand organizational assets and risks.
3. **Protect:** Implement safeguards against cybersecurity threats.
4. **Detect:** Identify potential security incidents.
5. **Respond:** Take action to contain and manage incidents.
6. **Recover:** Restore systems and operations after incidents.

### NIST Risk Management Framework (RMF)

The NIST RMF provides a structured process for managing security and privacy risks in information systems.

Its seven steps are:

1. **Prepare:** Establish the organizational context and prepare for risk management.
2. **Categorize:** Classify information systems based on their impact levels.
3. **Select:** Choose appropriate security controls.
4. **Implement:** Apply the selected security controls.
5. **Assess:** Evaluate whether the controls are implemented correctly and working effectively.
6. **Authorize:** Obtain approval to operate based on the assessed risks.
7. **Monitor:** Continuously monitor security controls and system changes.

## 4. OWASP Security Principles

OWASP stands for Open Worldwide Application Security Project.

It is a nonprofit organization that provides resources and guidance for improving software and application security.

Important security principles include:

- **Least Privilege:** Give users only the permissions necessary for their responsibilities.
- **Defense in Depth:** Use multiple layers of security.
- **Separation of Duties:** Divide critical responsibilities among different individuals.
- **Keep Security Simple:** Avoid unnecessarily complicated security designs.
- **Fail Securely:** Ensure systems maintain a secure state when failures occur.

## 5. Security Audits

A security audit is a systematic evaluation of an organization's security policies, systems, procedures, and controls.

Its purpose is to identify security weaknesses and determine whether an organization follows its security requirements.

Common audit activities:
- Reviewing security policies.
- Identifying organizational assets.
- Examining existing security controls.
- Identifying vulnerabilities and risks.
- Evaluating compliance requirements.
- Documenting findings and recommending improvements.

A security audit helps organizations understand their current security posture and improve their protection measures.

## 6. Security Information and Event Management (SIEM)

SIEM stands for Security Information and Event Management.

SIEM tools collect, organize, and analyze security-related data from different sources to help security teams detect and investigate suspicious activities.

Main functions:
- Collect logs from multiple systems.
- Monitor security events.
- Identify suspicious activities.
- Correlate related security events.
- Generate alerts.
- Support security investigations.

Examples of SIEM platforms:
- Splunk
- Microsoft Sentinel
- Google Security Operations
- IBM QRadar

### SIEM Dashboards

A SIEM dashboard provides a visual representation of security information.

Common dashboard elements include:
- Security alerts.
- Login activity.
- Failed authentication attempts.
- Network activity.
- Suspicious events.
- Security trends.

Security analysts use dashboards to monitor systems, investigate alerts, and prioritize potential incidents.

## 7. Incident Response Playbooks

A playbook is a documented set of instructions that guides security professionals through specific tasks or incident response procedures.

Playbooks help organizations:
- Follow consistent procedures.
- Assign responsibilities.
- Reduce response time.
- Identify appropriate actions.
- Document security incidents.

### Phases of Incident Response

- **Preparation:** Establish procedures, assign responsibilities, and prepare security tools.
- **Detection and Analysis:** Identify suspicious activity and determine whether an incident has occurred.
- **Containment:** Limit the impact and prevent further spread.
- **Eradication:** Remove the cause of the incident and address affected systems.
- **Recovery:** Restore systems and return operations to normal.
- **Post-Incident Activity:** Document findings and identify lessons for future improvements.

### SIEM and SOAR

- **SIEM:** Collects and analyzes security data to identify suspicious activities and generate alerts.
- **SOAR (Security Orchestration, Automation, and Response):** Helps security teams coordinate and automate parts of security operations and incident response.

SIEM tools help identify potential incidents, while SOAR platforms help coordinate and automate response workflows.

## Key Takeaways

- CISSP organizes cybersecurity knowledge into eight security domains.
- Risk management involves identifying, assessing, prioritizing, and addressing risks.
- Security frameworks provide structured guidance for protecting organizations.
- The CIA triad represents confidentiality, integrity, and availability.
- NIST CSF 2.0 contains six core functions: Govern, Identify, Protect, Detect, Respond, and Recover.
- NIST RMF provides a seven-step risk management process.
- OWASP promotes secure application development principles.
- Security audits evaluate an organization's security posture.
- SIEM tools collect and analyze security events.
- Playbooks provide structured procedures for responding to incidents.
- SOAR helps automate and coordinate security response activities.

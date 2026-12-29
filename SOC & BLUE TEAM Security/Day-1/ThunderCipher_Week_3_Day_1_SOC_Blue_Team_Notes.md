# ThunderCipher – Week 3, Day 1
# Introduction to SOC & Blue Team Security

Beginner-friendly notes based on the uploaded Day 1 class transcript. Obvious speech-to-text errors have been corrected for readability. Examples are teaching scenarios from the session, not claims about a real incident.

## 1. Session overview

Week 3 begins the **SOC and Blue Team Security** track. The instructor introduces a seven-day progression from SOC fundamentals and networking to log analysis, SIEM, threat detection, and incident response. The final day is planned as a simulated security-incident investigation.

The session is beginner-friendly. Linux is identified as an environment learners should have available, for example through a virtual machine.

Topics covered:
- Why cybersecurity matters.
- The CIA triad.
- What a Security Operations Center (SOC) does.
- L1, L2, and L3 SOC analyst responsibilities.
- Blue Team roles and defensive functions.
- Logs, events, alerts, and detection rules.
- The SOC alert lifecycle.
- Phishing and compromised-account response.
- Initial investigation of repeated failed logins.
- Proactive monitoring, risk management, prioritisation, and continuous improvement.

## 2. Why cybersecurity matters

People and organisations use websites, social media, email, UPI/payment services, business applications, and connected devices. These systems may hold passwords, photographs, personal details, financial information, and business records.

Cybersecurity protects systems, networks, applications, users, and data from unauthorised access, attacks, damage, and disruption. It includes prevention, monitoring, investigation, response, and recovery.

## 3. The CIA triad

CIA means **Confidentiality, Integrity, and Availability**. In this context it does not mean the Central Intelligence Agency.

### 3.1 Confidentiality
Information should be accessible only to authorised people or systems.

Examples of violations:
- Someone views a private document without permission.
- An attacker accesses an account and reads private information.
- Someone captures sensitive information from network communications.

Protections discussed:
- Encryption.
- Access Control Lists (ACLs).
- Multi-Factor Authentication (MFA).
- Restricting access according to roles and permissions.

### 3.2 Integrity
Integrity means maintaining the accuracy and trustworthiness of data and preventing unauthorised changes. It applies to data **at rest** (stored) and **in transit** (being transmitted).

Examples:
- An unauthorised person changes a database record.
- A document is modified without permission.

Protections discussed:
- Hashing to help detect changes.
- Digital signatures to help verify authenticity and detect modification.
- Auditing and appropriate change controls.

A hash can detect a change when compared with a trusted hash. A plain hash alone does not prove who created the data or prevent an attacker from replacing both the data and its hash. Digital signatures provide stronger authenticity and integrity verification when properly implemented and checked.

### 3.3 Availability
Systems and information should be accessible to authorised users when needed.

Examples of violations:
- A service becomes unreachable.
- A server is overwhelmed by a denial-of-service attack.
- Users cannot access an application.

Protections discussed:
- Backups.
- Redundancy and multiple copies where appropriate.
- Load balancing.
- Denial-of-service mitigation.

| Principle | Main question | Example violation | Example protection |
|---|---|---|---|
| Confidentiality | Who can see the data? | Unauthorised disclosure | Encryption, ACLs, MFA |
| Integrity | Is the data accurate and unaltered without permission? | Unauthorised modification | Hashing, signatures, auditing |
| Availability | Can authorised users access it when needed? | DoS makes a service unavailable | Backups, redundancy, mitigation |

### CIA and ransomware
The instructor connects ransomware with all three principles:
- **Confidentiality:** stolen data may be viewed by unauthorised people.
- **Integrity:** files may be changed or encrypted, so their original state cannot be relied on.
- **Availability:** users may be unable to access files and systems.

One incident can affect several CIA principles.

## 4. What is a SOC?

**SOC** stands for **Security Operations Center**. It can be a dedicated team, function, or organisational capability that monitors an environment and handles security alerts and incidents.

Main responsibilities:
1. Monitor systems, endpoints, networks, and security information.
2. Detect suspicious activity using logs, telemetry, and detection rules.
3. Investigate alerts.
4. Respond to confirmed incidents.
5. Escalate complex or serious cases.
6. Document findings and actions.

SOC teams may work in shifts to provide coverage across different hours. The structure varies by organisation.

### Basic SOC workflow

```text
Systems and endpoints
        |
        v
Logs and telemetry
        |
        v
Security monitoring tools
        |
        v
Detection rule matches activity
        |
        v
Alert generated
        |
        v
Analyst reviews and investigates
        |
        v
Response, escalation, documentation
```

## 5. Logs, events, alerts, and detection rules

- **Log:** A recorded account of an activity on a system or application. Examples include a login, failed password, process start, service stop, or file access.
- **Event:** An activity or occurrence recorded by a system. Not every event is malicious.
- **Alert:** A notification generated when a security tool identifies activity matching a detection condition.
- **Detection rule:** Logic or conditions used by a security tool to identify activity that may be suspicious.

An alert is not automatically proof of an attack.

- **True positive:** The alert correctly identifies genuinely suspicious or malicious activity.
- **False positive:** The alert fires, but the activity is legitimate or does not represent the suspected threat.

Analysts must validate alerts rather than assume every alert is a confirmed incident.

## 6. SOC analyst levels: L1, L2, and L3

The instructor describes three common levels. Actual responsibilities differ between organisations; smaller teams may combine tasks.

### L1 – Level 1 analyst
Focus: initial monitoring and triage.
- Monitor incoming alerts.
- Review alert details and relevant logs.
- Perform initial checks.
- Consider whether activity is suspicious or a false positive.
- Escalate suspicious cases according to the process.

Example: For multiple failed logins, check the username, source IP, timestamps, frequency, and whether a successful login followed.

### L2 – Level 2 analyst
Focus: deeper investigation and response.
- Investigate suspicious activity in depth.
- Help confirm whether an incident occurred.
- Examine affected systems and related evidence.
- Isolate affected systems when appropriate and authorised.
- Restrict malicious activity and coordinate remediation.

### L3 – Level 3 analyst
Focus: complex incidents and advanced security work.
- Handle complex or major incidents.
- Proactively hunt for hidden or emerging threats.
- Look for activity that may have been missed in initial monitoring.
- Maintain and improve detection rules.

| Level | Main focus | Typical work |
|---|---|---|
| L1 | Monitor and triage | Review alerts, check evidence, identify possible false positives, escalate |
| L2 | Investigate and respond | Confirm incidents, investigate scope, coordinate containment and remediation |
| L3 | Advanced investigation and improvement | Complex incidents, threat hunting, detection improvement |

These are common patterns, not universal job descriptions. Read the responsibilities in each actual job posting.

## 7. Blue Team security

The **Blue Team** focuses on defending an organisation's systems, networks, applications, and data.

The session contrasts:
- **Red Team:** Simulates attacks to identify weaknesses.
- **Blue Team:** Defends systems, detects attacks, and responds to incidents.
- **Purple Team:** Encourages collaboration between offensive and defensive teams so that testing improves defence and detection.

### Four defensive functions

#### 7.1 Prevention
Reduce the chance of an attack succeeding:
- Apply security patches.
- Configure security rules.
- Implement MFA.
- Restrict sensitive data according to roles and access levels.
- Maintain appropriate security controls.

#### 7.2 Detection
Identify suspicious activity that gets past preventive controls:
- Monitor systems.
- Review logs.
- Analyse alerts.
- Investigate suspicious behaviour.
- Ensure alerts are not ignored.

The instructor stresses that perfect security is not realistic; prevention must be supported by detection.

#### 7.3 Response
After validating an incident, take appropriate action:
- Confirm the incident using multiple pieces of evidence.
- Isolate an affected device when appropriate.
- Block or restrict malicious access.
- Revoke compromised sessions.
- Reset compromised credentials.
- Coordinate with relevant teams.

Do not take disruptive action solely because one alert looks suspicious. Validate evidence and follow the organisation's procedures.

#### 7.4 Recovery
Return affected systems and services to normal operation safely:
- Remove the malicious cause.
- Restore affected systems or data.
- Verify containment.
- Confirm normal operation.
- Review improvements needed after the incident.

## 8. SOC alert lifecycle

The instructor describes these stages:

```text
New
 |
 v
Triage
 |
 v
Investigating
 |
 v
Escalation (when required)
 |
 v
Containment
 |
 v
Resolution
 |
 v
Closed
```

1. **New:** A security tool generates an alert and it enters the queue.
2. **Triage:** L1 performs an initial assessment: what happened, which user/device is involved, when and where it happened, and whether it looks suspicious.
3. **Investigating:** The analyst examines logs, user activity, endpoint information, source IPs, timestamps, and other context.
4. **Escalation:** The case is passed to L2, L3, or another team if it is complex, serious, or outside the analyst's authority.
5. **Containment:** The organisation limits the spread or impact, for example by isolating a device or restricting a compromised account.
6. **Resolution:** The threat is addressed and the system is prepared for safe restoration.
7. **Closed:** The incident is documented and the alert is closed after required checks.

### Reopening
If the issue returns or the team discovers that it was not fully resolved, the case can be reopened and investigated again.

### What should be documented?
- What happened.
- Affected users and systems.
- Evidence reviewed.
- Actions taken.
- Findings and root cause, if established.
- Lessons learned and recommended improvements.

## 9. Worked example: phishing leading to account compromise

The instructor's scenario:
1. An employee receives a phishing email.
2. The employee clicks its link.
3. A fake login page imitates the company's real website.
4. The employee enters corporate credentials.
5. An attacker obtains the credentials and attempts to access the account.
6. The SOC receives a suspicious-login alert.

### Prevention before an incident
The organisation should have controls such as email security/filtering, MFA, endpoint monitoring, phishing-awareness training, and an incident-response plan.

### SOC handling
**New alert:** A security tool reports suspicious account activity.

**L1 triage:** Check:
- Affected username.
- Source IP address.
- Login timestamps.
- Login location.
- Whether the login succeeded.
- Related account and endpoint activity.

**Investigation and escalation:** If evidence suggests account compromise, investigate further and escalate as required. If malware or multiple systems are involved, relevant teams may need to work together.

**Containment:** Possible actions include securing the account, revoking active sessions, resetting compromised credentials, removing malicious items, and checking other potentially affected systems.

**Resolution and recovery:** Verify that the account and affected systems are safe and the incident is no longer active.

**Closure and lessons learned:** Document the incident and identify improvements. The instructor specifically mentions reviewing email filtering, detection rules, and employee awareness training.

Key lesson: response does not end when access is blocked. Verify the outcome, document the incident, and reduce the chance of recurrence.

## 10. Practical SOC exercise: multiple failed login attempts

The instructor asks learners to imagine they are L1 analysts and receive an alert reporting multiple failed login attempts. Investigate methodically; do not immediately block an IP or declare an attack.

### Investigation checklist

1. **Identify the account:** Which username is targeted? Is one account or are several accounts affected?
2. **Check the source:** Which IP addresses appear? Are there multiple sources? Could a VPN or changing IP explain variation?
3. **Review timestamps:** When did attempts occur? Are they concentrated in a short period? Are they unusual for the user?
4. **Measure frequency:** How many attempts occurred? Are they repeated regularly? Could the pattern indicate password guessing or password spraying?
5. **Check successful logins:** Did a successful login follow the failures? Was it from an unusual source or location? Was there other suspicious activity?
6. **Compare with normal behaviour:** Is the location, time, device, or network unusual for this user?
7. **Validate with the user or relevant team:** Could the employee have forgotten their password? Follow the organisation's identity-verification process.
8. **Assess before acting:** Consider false positives and the consequences of blocking an IP or locking an account.
9. **Respond based on evidence:** Use approved controls such as rate limiting, account protection, session revocation, or credential reset when justified. Document the evidence and actions.

### Brute force and password spraying
- **Brute-force attack:** Repeatedly tries many password combinations against an account or authentication target.
- **Password spraying:** Tries a small number of commonly used passwords across many accounts, often to reduce the chance of triggering account lockouts.

These are hypotheses to investigate, not conclusions that can be made from a failed-login alert alone.

### Why an IP address alone is not enough
An attacker may use a VPN, causing the source IP to change. A legitimate user may also travel or use different networks. Consider multiple indicators together:
- Username.
- Source IP address.
- Timestamp.
- Location.
- Number and frequency of attempts.
- Successful logins after failures.
- User confirmation and expected behaviour.
- Related activity in other logs.

### Unusual time and location example
The instructor describes a user who normally logs in from India during an expected evening window, but an attempt appears from another location at an unusual time. This is a reason to investigate, not proof of compromise. The analyst should check travel, VPN use, and whether the activity was authorised.

## 11. Proactive security and continuous improvement

The session closes with strategies for individuals and organisations:

- **Proactive monitoring:** Do not wait for an incident. Monitor systems and review alerts so suspicious activity is less likely to go unnoticed.
- **Continuous training:** Keep learning as threats, tools, and techniques evolve.
- **Risk management:** Identify possible risks and understand their potential impact.
- **Prioritisation:** Identify which alerts require immediate attention based on severity, affected assets, evidence, and business impact.
- **Security improvement:** Review detection rules, adopt suitable technologies, and adjust defensive controls as the organisation and threat landscape change.

## 12. Important terms

| Term | Meaning |
|---|---|
| Cybersecurity | Protecting systems, networks, applications, users, and data |
| CIA triad | Confidentiality, Integrity, Availability |
| SOC | Security Operations Center |
| Blue Team | Defensive security team |
| Red Team | Team that simulates attacks to test security |
| Purple Team | Collaboration between offensive and defensive security |
| Endpoint | A device such as a laptop, desktop, phone, or server |
| Log | A recorded activity or occurrence |
| Event | An activity that happened in a system |
| Alert | Notification generated when activity matches a security condition |
| Detection rule | Logic used to identify suspicious activity |
| SIEM | Security Information and Event Management |
| EDR | Endpoint Detection and Response |
| Triage | Initial assessment and prioritisation of an alert |
| False positive | Alert that does not represent the suspected malicious activity |
| True positive | Alert that correctly identifies the suspected malicious activity |
| Escalation | Passing a case to a more specialised analyst or team |
| Containment | Limiting the spread or impact of an incident |
| Remediation | Correcting the issue or removing the threat |
| Recovery | Restoring affected systems and services safely |
| Threat hunting | Proactively searching for threats that may not have generated an alert |
| MFA | Multi-Factor Authentication |
| ACL | Access Control List |
| DoS | Denial of Service |
| DDoS | Distributed Denial of Service |

## 13. Beginner practice questions and answers

**Q1. What does CIA stand for?**  
Confidentiality, Integrity, and Availability.

**Q2. What is confidentiality?**  
Ensuring that information is accessible only to authorised people or systems.

**Q3. What is integrity?**  
Maintaining the accuracy and trustworthiness of information and preventing unauthorised modification.

**Q4. What is availability?**  
Ensuring authorised users can access systems and data when required.

**Q5. What is a SOC?**  
A Security Operations Center is a team or function that monitors, detects, investigates, and responds to security threats.

**Q6. What does an L1 analyst do?**  
Monitors alerts, performs initial triage, checks evidence, considers false positives, and escalates suspicious cases.

**Q7. What does an L2 analyst do?**  
Performs deeper investigations, helps confirm incidents, and coordinates or carries out authorised response actions.

**Q8. What does an L3 analyst do?**  
Handles complex incidents, performs advanced investigations and threat hunting, and improves detection capabilities.

**Q9. What is a log?**  
A record of an activity that occurred on a system or application.

**Q10. What is an alert?**  
A notification generated by a security tool when activity matches a detection condition.

**Q11. Does every alert mean an attack occurred?**  
No. An alert must be validated; it may be a true positive or false positive.

**Q12. What are the four defensive functions?**  
Prevention, Detection, Response, and Recovery.

**Q13. What is containment?**  
Taking appropriate steps to limit an incident's spread or impact.

**Q14. What is the purpose of triage?**  
To perform the initial assessment, understand the alert, determine priority, and decide whether further investigation or escalation is needed.

**Q15. Why check timestamps and source IP addresses?**  
They help establish when and where activity originated and whether it matches normal behaviour. They must be considered with other evidence.

**Q16. Why not immediately block every IP associated with failed logins?**  
The activity may be legitimate or a false positive. VPNs, shared networks, and changing IP addresses complicate attribution. Validate evidence and follow approved procedures.

**Q17. What happens during incident closure?**  
The team documents the incident, evidence, actions, findings, and lessons learned, then closes the alert after required checks.

**Q18. What is threat hunting?**  
Proactively searching for hidden or emerging threats that may not have triggered existing alerts.

## 14. Day 1 understanding checklist

- [ ] Explain why cybersecurity is important.
- [ ] Explain all three parts of the CIA triad.
- [ ] Give an example of a confidentiality, integrity, and availability violation.
- [ ] Explain what a SOC does.
- [ ] Explain the difference between a log, event, and alert.
- [ ] Explain what a detection rule does.
- [ ] Describe common L1, L2, and L3 responsibilities.
- [ ] Explain Red Team, Blue Team, and Purple Team.
- [ ] Describe prevention, detection, response, and recovery.
- [ ] Explain the SOC alert lifecycle.
- [ ] Describe how a SOC responds to phishing-related account compromise.
- [ ] List the evidence to review for multiple failed login attempts.
- [ ] Explain why alerts must be validated before disruptive action.
- [ ] Explain why documentation and continuous improvement matter.

## 15. Transcript-specific notes

- Linux is identified as an environment learners should have available, such as through a virtual machine.
- SIEM is mentioned as a tool category to be covered during the training. This session does not provide a detailed SIEM installation or configuration procedure.
- Endpoint monitoring tools are mentioned; EDR is expanded here using its standard meaning.
- The phishing, ransomware, data-breach, and failed-login examples are teaching scenarios.
- The instructor briefly references the Equifax breach as a historical example of exposed personal records. These notes do not add technical details beyond the transcript.
- No detailed Linux commands or hands-on tool installation steps are taught in this Day 1 session.
- The attendance code announced in the session is **`TCALERT1`** (uppercase). The speech-to-text transcript contains inconsistent spellings, but the instructor repeatedly clarifies it as “TC ALERT” followed by “ONE”.

## 16. Final revision

Remember these five ideas:

1. **CIA triad:** Protect confidentiality, integrity, and availability.
2. **SOC:** Monitor, detect, investigate, and respond to security activity.
3. **Analyst levels:** L1 performs initial triage, L2 investigates further, and L3 handles complex incidents and advanced security work.
4. **Blue Team:** Prevent attacks where possible, detect suspicious activity, respond to incidents, and recover safely.
5. **Alert lifecycle:** New → Triage → Investigating → Escalation when required → Containment → Resolution → Closed.

The most important SOC analyst habit is to investigate using evidence. Do not assume every alert is an attack, and do not take disruptive action before understanding the context.

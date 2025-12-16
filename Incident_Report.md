# Incident Response Report

## 1. Incident Overview
A corporate Windows workstation generated abnormal outbound network traffic to an untrusted external IP address. SIEM alerts indicated repeated authentication failures followed by suspicious successful logins. Further investigation revealed malware communicating with a command-and-control (C2) server and evidence of credential harvesting activity.

## 2. Detection
- SIEM alert triggered due to multiple failed authentication attempts
- Unusual outbound traffic to an external IP not previously observed
- User reported system slowness and unexpected background activity

## 3. Timeline of Events
| Time (UTC) | Event |
|-----------|------|
| 09:12 | SIEM alert for repeated login failures |
| 09:15 | Successful login from unfamiliar IP |
| 09:18 | Outbound traffic to suspected C2 server detected |
| 09:25 | Endpoint isolated from network |
| 09:40 | Malware identified and removed |
| 10:15 | Credentials reset and system restored |

## 4. Indicators of Compromise (IOCs)
| Type | Indicator |
|----|----------|
| IP Address | 185.203.119.45 |
| Domain | malicious-update[.]net |
| File Hash (SHA-256) | d41d8cd98f00b204e9800998ecf8427e |
| Process | updater.exe |

## 5. Analysis
Network traffic analysis confirmed periodic beaconing behavior to the external IP address consistent with command-and-control communication. Authentication logs showed credential misuse following malware execution. Activity aligns with known credential harvesting techniques.

## 6. MITRE ATT&CK Mapping
| Tactic | Technique |
|------|-----------|
| Initial Access | Phishing (T1566) |
| Credential Access | Credential Dumping (T1003) |
| Command and Control | Application Layer Protocol (T1071) |

## 7. Containment, Eradication, and Recovery
- Isolated affected endpoint from the network
- Terminated malicious processes and removed malware artifacts
- Reset compromised credentials
- Applied system patches and updated security definitions
- Increased monitoring for similar activity

## 8. Lessons Learned
- Strengthen email filtering controls
- Enforce MFA on all user accounts
- Improve outbound traffic monitoring and alerting

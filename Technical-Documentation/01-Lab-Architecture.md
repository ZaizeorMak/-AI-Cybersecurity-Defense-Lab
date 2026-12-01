# Cybersecurity Defense Lab Architecture

## 1. Objective

The objective of this laboratory is to establish a controlled virtual environment for learning cybersecurity defense, network security, system administration, security monitoring, and AI-assisted threat detection.

## 2. Purpose

This laboratory is designed to simulate components of a small enterprise IT environment.

By using multiple operating systems and centralized security monitoring, I intend to develop practical experience in understanding how systems communicate, how security events are generated, and how cybersecurity professionals investigate potential threats.

The laboratory will also serve as a foundation for studying emerging cybersecurity threats involving artificial intelligence.

## 3. Virtualization Platform

Oracle VirtualBox was selected as the virtualization platform because it allows multiple operating systems to operate independently on a single physical computer.

Virtualization provides several advantages:

- Reduced hardware requirements.
- Controlled network environments.
- Virtual machine snapshots and recovery.
- Independent operating system configurations.
- Repeatable security exercises.
- Reduced risk to production systems.

## 4. Laboratory Components

| System | Assigned Role |
|---|---|
| Kali Linux | Authorized security testing and threat simulation |
| Ubuntu Server | Enterprise Linux server simulation |
| Ubuntu Desktop | Defensive security research and future AI integration |
| Windows 11 | Enterprise employee workstation simulation |
| Wazuh | Centralized security monitoring and threat detection |

## 5. Network Architecture

The laboratory uses a VirtualBox Internal Network named AI-Defense-Lab.

The intended network design allows virtual machines to communicate with each other while restricting direct access to external networks.

Network isolation was selected to reduce the risk of security testing affecting systems outside the laboratory.

## 6. Security Considerations

The following security controls are planned or implemented:

- Virtual network isolation.
- Controlled administrative access.
- Virtual machine snapshots.
- Centralized security monitoring.
- Authorized security testing.
- System hardening.
- Security event logging.

All security testing will be performed exclusively against authorized systems within the laboratory.

## 7. Current Implementation Status

- Kali Linux installed.
- Ubuntu Server installed.
- Ubuntu Desktop installed.
- Windows 11 installed.
- Wazuh installed.
- Internal virtual network configured.
- Windows 11 communication with Wazuh verified through ICMP testing.
- Remaining network connectivity validation pending.
- Endpoint security monitoring configuration pending.
- AI integration pending.

## 8. Expected Learning Outcomes

Upon completing this laboratory, I expect to develop practical skills in:

- Virtualization.
- Network troubleshooting.
- Windows and Linux administration.
- Security monitoring.
- Log analysis.
- Threat detection.
- Incident response.
- AI-assisted cybersecurity analysis.

## 9. Enterprise Application

Organizations use centralized monitoring, network segmentation, endpoint security, and virtual infrastructure to manage and protect their information systems.

Although this laboratory operates on a smaller scale, it provides opportunities to practice fundamental concepts used in enterprise IT departments and Security Operations Centers.

## 10. Project Status

Infrastructure deployment completed. Network validation and security monitoring configuration are in progress.

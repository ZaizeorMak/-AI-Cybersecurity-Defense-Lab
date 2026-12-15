# AI Cybersecurity Defense Home Lab

**Project Started:** November 29, 2026
**Project Status:** Active Development
**Current Phase:** Security Monitoring and Log Analysis
**Last Updated:** December 14, 2026

## Project Overview

The AI Cybersecurity Defense Home Lab is a controlled virtual environment designed to develop practical skills in cybersecurity, networking, system administration, security monitoring, incident response, and AI-assisted threat detection.

This project simulates components of an enterprise IT environment, allowing me to investigate security events, identify potential threats, troubleshoot infrastructure problems, and understand how security professionals monitor and defend computer systems.

The environment is intended for educational and defensive cybersecurity purposes.

## Purpose of This Project

The purpose of this project is to bridge the gap between theoretical cybersecurity knowledge and practical experience.

Rather than relying exclusively on coursework and certifications, I am developing hands-on experience by building, configuring, maintaining, and monitoring a virtual security environment.

My objectives include:

- Developing practical Security Operations Center (SOC) skills.
- Understanding Windows and Linux system administration.
- Learning centralized security monitoring using Wazuh.
- Investigating authentication events and suspicious activities.
- Understanding network isolation and segmentation.
- Developing technical troubleshooting and problem-solving skills.
- Exploring AI-assisted cybersecurity operations.
- Practicing professional technical documentation and incident reporting.

## Hardware Environment

| Component | Specification |
|---|---|
| Processor | AMD Ryzen 9 9900X |
| Memory | 64 GB DDR5 |
| Graphics Card | AMD Radeon AI PRO R9700 32 GB |
| Storage | 2 TB NVMe SSD |
| Host Operating System | Ubuntu Linux |
| Virtualization Platform | Oracle VirtualBox |
| Local AI Platform | Ollama and Open WebUI |

The hardware provides sufficient computing resources for running multiple virtual machines and experimenting with locally hosted AI models.

## Virtual Lab Infrastructure

| Virtual Machine | Operating System | Purpose | Status |
|---|---|---|---|
| Wazuh Server | Linux | Centralized security monitoring and SIEM | Operational |
| Linux-01 | Ubuntu Server | Linux administration and endpoint monitoring | Operational |
| WIN-01 | Windows 11 | Windows endpoint security and monitoring | Operational |
| AI-SEC-1 | Ubuntu Desktop | AI-assisted cybersecurity research | Operational |
| Kali Linux | Kali Linux | Controlled security testing | Operational |

## Network Architecture

The virtual environment utilizes a dedicated VirtualBox internal network named `AI-Defense-Lab`.

**Internal network:** `10.10.10.0/24`

The internal network allows the virtual machines to communicate with one another while providing a controlled environment for cybersecurity exercises.

The Windows 11 endpoint is intentionally configured without internet access to reduce unnecessary external exposure during security testing.

Network connectivity has been validated between the virtual machines.

## Technologies and Tools

- Oracle VirtualBox
- Wazuh SIEM and XDR
- Ubuntu Server
- Ubuntu Desktop
- Windows 11
- Kali Linux
- Linux Netplan
- TCP/IP networking
- Linux authentication logs
- Pluggable Authentication Modules (PAM)
- Ollama
- Open WebUI
- GitHub
- Markdown documentation

## Project Progress

### Phase 1 — Infrastructure Deployment

- [x] Prepare host operating system
- [x] Install and configure VirtualBox
- [x] Deploy Wazuh Server
- [x] Deploy Ubuntu Server
- [x] Deploy Windows 11
- [x] Deploy Ubuntu Desktop
- [x] Deploy Kali Linux
- [x] Configure virtual networking
- [x] Validate internal network connectivity
- [x] Validate Windows endpoint internet isolation

### Phase 2 — Security Monitoring

**Status: In Progress**

- [x] Deploy Wazuh security monitoring infrastructure
- [x] Prepare Linux-01 for endpoint monitoring
- [x] Begin investigating Linux authentication events
- [x] Examine PAM-related security events
- [ ] Complete validation of Linux endpoint log collection
- [ ] Confirm failed authentication alert detection
- [ ] Configure Windows endpoint monitoring
- [ ] Investigate Windows security events
- [ ] Complete first security investigation report

### Phase 3 — System Hardening

**Status: Planned**

- [ ] Review Linux user permissions
- [ ] Review Windows security configurations
- [ ] Configure firewall rules
- [ ] Investigate unnecessary services
- [ ] Implement least-privilege principles
- [ ] Document security configuration changes

### Phase 4 — Threat Detection and Incident Response

**Status: Planned**

- [ ] Simulate unauthorized authentication attempts
- [ ] Investigate suspicious network activity
- [ ] Analyze security alerts
- [ ] Identify false positives
- [ ] Develop incident response procedures
- [ ] Map observed activity to MITRE ATT&CK
- [ ] Produce incident investigation reports

### Phase 5 — AI-Assisted Cybersecurity

**Status: Planned**

- [ ] Integrate locally hosted AI models into defensive workflows
- [ ] Develop Python-based log analysis scripts
- [ ] Experiment with AI-assisted alert summarization
- [ ] Evaluate AI-generated security recommendations
- [ ] Investigate AI hallucinations and false positives
- [ ] Explore AI-assisted incident reporting
- [ ] Evaluate the security risks of AI integration

## Practical Lab Exercises

| Lab | Description | Status |
|---|---|---|
| Lab 01 | Virtual infrastructure deployment and network configuration | Completed |
| Lab 02 | Linux endpoint monitoring and authentication analysis | In Progress |
| Lab 03 | Windows endpoint monitoring | Planned |
| Lab 04 | File integrity monitoring | Planned |
| Lab 05 | Network traffic analysis | Planned |
| Lab 06 | Linux and Windows system hardening | Planned |
| Lab 07 | Security incident investigation | Planned |
| Lab 08 | AI-assisted security log analysis | Planned |

## Technical Challenges and Troubleshooting

Throughout the development of this cybersecurity home lab, various infrastructure, networking, virtualization, and security monitoring challenges have been encountered.

These challenges are documented through GitHub Issues to maintain a structured record of technical investigations, root-cause analysis, attempted solutions, successful resolutions, and lessons learned.

| Technical Challenge | Status |
|---|---|
| VirtualBox kernel module and Secure Boot compatibility | Resolved |
| Ubuntu virtual machine graphical display problems | Resolved |
| Ubuntu Server network connectivity | Resolved |
| Virtual machine IP addressing and configuration | Resolved |
| Windows endpoint network isolation | Validated |
| Linux authentication alert identification | Under Investigation |

Both resolved and ongoing issues are maintained to demonstrate continuous learning, analytical thinking, and practical troubleshooting experience.

## Skills Being Developed

### Technical Skills

- Security monitoring
- SIEM administration
- Log analysis
- Linux system administration
- Windows system administration
- Network configuration
- Virtualization
- Endpoint security
- Technical troubleshooting
- Root-cause analysis
- Security event investigation

### Professional Skills

- Technical documentation
- Analytical thinking
- Problem-solving
- Independent research
- Incident reporting
- Continuous learning
- Evidence-based decision-making

## Lessons Learned

Building this environment has demonstrated that cybersecurity requires more than familiarity with security tools. It requires an understanding of networking, operating systems, system dependencies, and how different technologies interact.

Technical failures are documented as learning opportunities. Each investigation helps improve my ability to identify problems, evaluate possible causes, test solutions, and verify results.

This project emphasizes understanding why a solution works rather than simply following instructions.

## Project Update Log

| Date | Progress |
|---|---|
| November 2026 | Began virtual cybersecurity infrastructure deployment |
| December 1, 2026 | Deployed the five primary virtual machines |
| December 2026 | Validated internal network connectivity and endpoint isolation |
| December 2026 | Began Linux endpoint monitoring and authentication event investigation |
| December 14, 2026 | Updated project documentation to reflect current progress |

## Disclaimer

All security testing performed within this project is intended for educational purposes and is conducted against systems that I own or am authorized to test.

## Final Objective

The long-term objective is to develop an enterprise-inspired cybersecurity environment that combines traditional defensive security practices with emerging AI technologies while maintaining human oversight, security, and responsible use.

This repository documents my continuing development as an IT and cybersecurity professional through practical implementation, investigation, troubleshooting, and continuous learning.

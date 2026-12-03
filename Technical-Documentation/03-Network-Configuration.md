# Network Architecture, Configuration, and Security

## 1. Introduction

The network infrastructure of the AI Cybersecurity Defense Home Lab was designed to establish a controlled virtual environment where multiple operating systems, security monitoring applications, and future artificial intelligence technologies can communicate.

The network serves as the foundation for developing practical experience in network administration, security monitoring, endpoint protection, threat detection, incident response, and AI-assisted cybersecurity analysis.

The primary design objective is to establish communication between authorized laboratory systems while limiting the risk of cybersecurity exercises affecting the host computer, home network, or external systems.

This document provides a technical overview of the network architecture, configuration decisions, implementation procedures, security considerations, verification methods, troubleshooting activities, and future development plans.

## 2. Network Objectives

The laboratory network is designed to support the following objectives:

- Establish communication between Windows and Linux virtual machines.
- Create a controlled cybersecurity testing environment.
- Separate laboratory network traffic from the physical home network.
- Develop practical knowledge of IPv4 addressing and subnetting.
- Implement centralized security monitoring using Wazuh.
- Collect and investigate endpoint security events.
- Understand network protocols and communication methods.
- Develop network troubleshooting skills.
- Conduct authorized security testing.
- Establish a foundation for future network segmentation.
- Support future AI-assisted security analysis.
- Identify and mitigate potential network security risks.

## 3. Network Design and Architecture

The laboratory uses Oracle VirtualBox to establish an internal virtual network named AI-Defense-Lab.

Each virtual machine is assigned a specific operational role within the environment.

The internal network allows participating virtual machines to communicate without requiring direct access to the internet or physical home network.

### 3.1 Laboratory Network Components

| System | Network Role | Primary Function |
|---|---|---|
| Kali Linux | Security testing workstation | Generate authorized test activity |
| Ubuntu Server | Linux server endpoint | Server administration and service monitoring |
| Ubuntu Desktop | AI security workstation | Security research and future AI integration |
| Windows 11 | Enterprise workstation | Endpoint administration and security monitoring |
| Wazuh | Centralized security platform | Security event collection and analysis |
| VirtualBox | Virtual network infrastructure | Virtual machine connectivity and network isolation |
| Ubuntu Host | Physical infrastructure | Virtualization and local AI processing |

### 3.2 Logical Network Topology

```text
Physical Host — Ubuntu Linux
│
├── VirtualBox Hypervisor
│   │
│   └── Internal Network: AI-Defense-Lab
│       Network: 10.10.10.0/24
│       │
│       ├── Wazuh Server
│       │   10.10.10.10
│       │
│       ├── Windows 11
│       │   Enterprise Endpoint
│       │
│       ├── Ubuntu Server
│       │   Linux Server Endpoint
│       │
│       ├── Ubuntu Desktop
│       │   AI Security Workstation
│       │
│       └── Kali Linux
│           Security Testing Workstation
│
└── Future Host-Based AI Integration
    ├── Ollama
    ├── Open WebUI
    └── Local Large Language Models
```

Host-based AI integration is a separate component and will require a controlled communication method before interacting with the isolated virtual network.

## 4. VirtualBox Network Mode Selection

VirtualBox provides multiple networking modes, each designed for different communication requirements.

The selection of an appropriate networking mode is important because it determines how virtual machines communicate with other systems.

| Network Mode | Internet Access | Host Communication | VM-to-VM Communication |
|---|---|---|---|
| NAT | Normally available | Limited | Not directly by default |
| NAT Network | Normally available | Limited | Yes |
| Bridged Adapter | Depends on physical network | Yes | Yes |
| Host-Only Adapter | No, by default | Yes | Yes |
| Internal Network | No, by default | No, by default | Yes |

### 4.1 Selected Network Mode

Internal Network was selected as the primary network mode for the cybersecurity laboratory.

This configuration was selected for the following reasons:

- Laboratory systems can communicate with one another.
- Virtual machines are not directly connected to the physical home network.
- Internet connectivity is not automatically provided.
- Security exercises can be conducted within a controlled environment.
- External network exposure is reduced.
- The laboratory network can operate independently of the home network.

Network isolation reduces risk but does not guarantee complete protection against every virtualization or configuration vulnerability.

### 4.2 Why Bridged Networking Was Not Selected

Bridged networking would allow virtual machines to operate as participants on the physical network.

Although this configuration is useful for certain administrative tasks, it could unnecessarily expose laboratory systems and security testing activity to other devices.

For this reason, bridged networking is not intended to be used during controlled threat simulations.

### 4.3 Temporary Internet Access

Certain activities may require internet connectivity, including:

- Operating system updates.
- Application installation.
- Security definition updates.
- Package downloads.
- Wazuh agent installation.

Temporary NAT connectivity may be considered for these activities when necessary.

Security testing will be suspended while temporary external connectivity is enabled. External connectivity will be removed and network isolation verified before controlled security exercises resume.

## 5. IPv4 Addressing and Subnet Design

The laboratory uses the private IPv4 network 10.10.10.0/24.

Private IPv4 addressing allows systems to communicate within an internal network without requiring publicly routable IP addresses.

### 5.1 Network Specifications

| Configuration | Value |
|---|---|
| Network Name | AI-Defense-Lab |
| Network Address | 10.10.10.0 |
| CIDR Prefix | /24 |
| Subnet Mask | 255.255.255.0 |
| First Usable Host Address | 10.10.10.1 |
| Last Usable Host Address | 10.10.10.254 |
| Broadcast Address | 10.10.10.255 |
| Total IPv4 Addresses | 256 |
| Usable Host Addresses | 254 |
| Default Gateway | Not required for isolated same-subnet communication |
| DNS Server | Not required for direct IP-based communication |
| Address Assignment | Static IPv4 addressing |

The /24 subnet provides sufficient address space for the current laboratory and allows additional virtual machines to be introduced as the project expands.

### 5.2 Proposed IP Address Allocation

| System | IP Address | Subnet Prefix | Status |
|---|---|---|---|
| Wazuh | 10.10.10.10 | /24 | Previously tested |
| Windows 11 | 10.10.10.20 | /24 | Proposed — verify actual address |
| Ubuntu Server | 10.10.10.30 | /24 | Proposed — verify actual address |
| Ubuntu Desktop | 10.10.10.40 | /24 | Proposed — verify actual address |
| Kali Linux | 10.10.10.50 | /24 | Proposed — verify actual address |

Static IP addresses are preferred for this laboratory because they provide predictable communication between systems and simplify security monitoring configuration.

Each virtual machine must have a unique IP address to prevent address conflicts.

### 5.3 Address Management Strategy

The following address ranges may be reserved as the laboratory expands:

| Address Range | Intended Function |
|---|---|
| 10.10.10.1–9 | Future network infrastructure |
| 10.10.10.10–19 | Security monitoring systems |
| 10.10.10.20–29 | Windows endpoints |
| 10.10.10.30–39 | Linux servers |
| 10.10.10.40–49 | AI and automation workstations |
| 10.10.10.50–59 | Security testing systems |
| 10.10.10.60–99 | Additional laboratory systems |
| 10.10.10.100–254 | Future expansion |

These ranges represent an organizational addressing strategy. They do not provide network segmentation or access control by themselves.

## 6. VirtualBox Network Adapter Configuration

Each participating virtual machine should use the same internal network name to establish communication.

### 6.1 Adapter Settings

| Setting | Configuration |
|---|---|
| Network Adapter | Adapter 1 |
| Enable Network Adapter | Enabled |
| Attached To | Internal Network |
| Network Name | AI-Defense-Lab |
| Promiscuous Mode | Deny |
| Cable Connected | Enabled |
| Additional Adapters | Disabled unless specifically required |

### 6.2 Implementation Procedure

1. Open Oracle VirtualBox.
2. Select the appropriate virtual machine.
3. Open the virtual machine settings.
4. Navigate to the Network section.
5. Select Adapter 1.
6. Enable the network adapter.
7. Select Internal Network.
8. Enter AI-Defense-Lab as the network name.
9. Set Promiscuous Mode to Deny.
10. Verify that Cable Connected is enabled.
11. Save the configuration.
12. Start the virtual machine.
13. Configure its IPv4 address within the guest operating system.
14. Verify network communication.

### 6.3 Security Justification

Promiscuous Mode is initially set to Deny to restrict a virtual machine from receiving network traffic that is not normally addressed to it.

This setting may be reconsidered for a dedicated network monitoring system during future packet analysis exercises.

Changing this setting will require documenting the purpose, associated risks, and verification results.

## 7. Windows 11 Network Configuration

Windows 11 represents an enterprise employee workstation within the laboratory.

The system will be used to develop practical experience with Windows administration, endpoint protection, security event logging, and troubleshooting.

### 7.1 Proposed IPv4 Configuration

| Setting | Value |
|---|---|
| IP Address | 10.10.10.20 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | Not configured |
| DNS Server | Not configured |
| Network Mode | Internal Network |

### 7.2 Verification Commands

Display the current network configuration:

```powershell
ipconfig /all
```

Review network adapters:

```powershell
Get-NetAdapter
```

Review IP address assignments:

```powershell
Get-NetIPAddress -AddressFamily IPv4
```

Test communication with Wazuh:

```powershell
ping 10.10.10.10
```

Review the routing table:

```powershell
route print
```

Review the Windows firewall configuration:

```powershell
Get-NetFirewallProfile
```

These commands support the investigation of network addressing, adapter functionality, routing behavior, and firewall configuration.

## 8. Linux Network Configuration

Kali Linux, Ubuntu Server, and Ubuntu Desktop will participate in the same internal network.

Each operating system will be assigned a unique IPv4 address.

The configuration method may differ depending on the operating system and installed network management software.

Ubuntu Server commonly uses Netplan, while desktop Linux environments may use NetworkManager.

The active network management method will be verified before modifying persistent network settings.

### 8.1 Network Verification Commands

Display network interfaces and IP addresses:

```bash
ip addr
```

Display a simplified network interface overview:

```bash
ip -br addr
```

Review network interface status:

```bash
ip link show
```

Review the routing table:

```bash
ip route
```

Test communication with Wazuh:

```bash
ping -c 4 10.10.10.10
```

Display listening network services:

```bash
ss -tuln
```

Review the Linux firewall configuration where UFW is installed:

```bash
sudo ufw status verbose
```

Review neighboring devices learned through network communication:

```bash
ip neigh
```

These commands will be used to develop foundational Linux networking and troubleshooting skills.

## 9. Network Protocols and Communication

Understanding network protocols is essential for identifying normal and abnormal network behavior.

The laboratory will provide opportunities to observe and investigate the following protocols.

| Protocol | Purpose | Laboratory Application |
|---|---|---|
| Ethernet | Local network frame transmission | Virtual network communication |
| ARP | Resolves IPv4 addresses to MAC addresses | Local device discovery |
| IPv4 | Logical network addressing | Communication between systems |
| ICMP | Network diagnostics | Connectivity testing |
| TCP | Reliable transport | Security services and remote administration |
| UDP | Connectionless transport | Supported network services |
| SSH | Secure remote administration | Linux server management |
| HTTPS | Encrypted web communication | Wazuh dashboard access |
| DNS | Hostname resolution | Future name resolution exercises |
| DHCP | Automatic address assignment | Future network administration exercises |

Understanding these protocols will assist with future Wireshark exercises, security event investigations, and network troubleshooting.

## 10. Wazuh Network Communication

Wazuh will serve as the centralized security monitoring platform.

The intended implementation involves installing compatible Wazuh agents on monitored endpoints and configuring them to communicate with the Wazuh manager.

### 10.1 Relevant Wazuh Network Ports

| Port | Protocol | Intended Purpose |
|---|---|---|
| 1514 | TCP by default | Agent-to-manager communication |
| 1515 | TCP | Agent enrollment |
| 443 | TCP | HTTPS dashboard access when configured |
| 55000 | TCP | Wazuh API communication |
| 9200 | TCP | Wazuh indexer API communication |

Actual ports and listening services will be verified against the installed Wazuh version and deployment configuration.

Not all ports should be accessible from every virtual machine. Access will be restricted according to the system's operational requirements.

### 10.2 Planned Communication Flow

```text
Windows 11 — Wazuh Agent
                 │
Ubuntu Server — Wazuh Agent
                 │
Ubuntu Desktop — Wazuh Agent
                 │
                 ▼
           Wazuh Manager
                 │
                 ▼
           Wazuh Indexer
                 │
                 ▼
          Wazuh Dashboard
                 │
                 ▼
          Security Analyst
```

Once endpoint integration is completed, security events generated by monitored systems can be collected and analyzed through the centralized platform.

Kali Linux will primarily be used to generate authorized test activity within the laboratory.

### 10.3 Application Connectivity Verification

Basic network connectivity does not guarantee that a security application is functioning.

For example, successful ICMP communication confirms that a system responds to ping requests but does not confirm that the Wazuh manager, enrollment service, or dashboard is available.

Windows TCP connectivity can be tested using:

```powershell
Test-NetConnection 10.10.10.10 -Port 1514
```

Linux TCP connectivity can be tested using Netcat, if installed:

```bash
nc -vz 10.10.10.10 1514
```

These tests will help distinguish between network-level connectivity and application-level availability.

## 11. Network Security Controls

The laboratory incorporates or plans to incorporate multiple defensive security controls.

| Security Control | Purpose | Status |
|---|---|---|
| Internal virtual networking | Reduce external network exposure | Implemented |
| Static IP addressing | Provide predictable communication | Verification required |
| Promiscuous Mode restriction | Restrict packet visibility | Configured on verified adapter; remaining systems to be reviewed |
| Windows Firewall | Control endpoint network access | Verification required |
| Linux host firewall | Restrict unnecessary network services | Planned |
| Centralized security monitoring | Collect security events | In progress |
| Least privilege | Restrict administrative access | Planned |
| Network segmentation | Separate systems by security requirements | Future development |
| Service access restrictions | Reduce unnecessary exposure | Planned |
| Network traffic analysis | Investigate network communication | Planned |

The effectiveness of these controls will be evaluated throughout the laboratory project.

## 12. Network Connectivity Verification

**Verification Date:** December 3, 2026

**Implementation Status:** Internal Network Connectivity Validated

### 12.1 Verification Objective

The purpose of the network connectivity verification process was to determine whether the virtual infrastructure was operating according to its intended network design.

The primary objectives were to confirm successful internal communication between all laboratory systems, identify potential connectivity problems, and verify that the Windows 11 endpoint did not have direct internet access.

Successful verification establishes the foundational network infrastructure required for centralized security monitoring and subsequent cybersecurity exercises.

### 12.2 Expected Network Behavior

The laboratory was designed to support the following network behavior:

- All five virtual machines should be able to communicate internally.
- Wazuh should be reachable from the laboratory systems.
- Windows 11 should be able to communicate with internal laboratory resources.
- Windows 11 should not have direct internet access.
- Required application services should be available once configured.
- Unauthorized external communication should be restricted.

### 12.3 Internal Connectivity Results

| System | Internal Connectivity | Internet Access | Result |
|---|---|---|---|
| Kali Linux | Successful | Not verified | Passed internal connectivity |
| Ubuntu Server | Successful | Not verified | Passed internal connectivity |
| Ubuntu Desktop | Successful | Not verified | Passed internal connectivity |
| Windows 11 | Successful | Unavailable as intended | Passed |
| Wazuh | Successful | Not verified | Passed internal connectivity |

All five virtual machines successfully established internal network communication.

The Windows 11 endpoint was unable to directly access the internet, which was consistent with the intended network configuration.

### 12.4 Application Connectivity Test Matrix

| Source | Destination | Test Method | Status |
|---|---|---|---|
| Windows 11 | Wazuh | ICMP ping | Passed |
| Ubuntu Server | Wazuh | Internal connectivity | Successful |
| Ubuntu Desktop | Wazuh | Internal connectivity | Successful |
| Kali Linux | Wazuh | Internal connectivity | Successful |
| Windows 11 | Other laboratory systems | Internal connectivity | Successful |
| Linux systems | Other laboratory systems | Internal connectivity | Successful |
| Windows 11 | Internet | External connectivity | Unavailable as intended |
| Windows 11 | Wazuh Manager | TCP 1514 | Pending |
| Ubuntu Server | Wazuh Manager | TCP 1514 | Pending |
| Ubuntu Desktop | Wazuh Manager | TCP 1514 | Pending |
| Monitored endpoints | Wazuh enrollment service | TCP 1515 | Pending |
| Authorized workstation | Wazuh Dashboard | HTTPS | Pending |
| Remaining virtual machines | Internet | Isolation verification | Pending |

Detailed command outputs and supporting screenshots will be retained as evidence of individual verification activities.

### 12.5 Technical Findings

The verification process established the following findings:

- Internal communication across all five virtual machines is operational.
- Wazuh is reachable within the laboratory environment.
- Windows 11 can communicate with internal laboratory systems without requiring direct internet access.
- Previously encountered network reachability issues have been resolved.
- The internal network provides the foundational connectivity required for future security monitoring exercises.

### 12.6 Security Significance

Restricting direct internet connectivity while maintaining internal communication demonstrates the practical application of network isolation.

This design reduces unnecessary external network exposure and provides a controlled environment for learning endpoint administration, security monitoring, and authorized cybersecurity testing.

Successful internal connectivity also establishes the communication infrastructure required for future Wazuh agent deployment and centralized security event collection.

### 12.7 Verification Criteria

- [x] All five virtual machines deployed.
- [x] Internal network established.
- [x] Internal communication across all virtual machines verified.
- [x] Windows 11 internet restriction verified.
- [x] Previous network reachability issues resolved.
- [ ] Complete IP address inventory documented.
- [ ] All virtual network adapters reviewed.
- [ ] External network isolation verified across remaining systems.
- [ ] Required Wazuh application ports verified.
- [ ] Endpoint firewall configurations reviewed.
- [ ] Wazuh agent communication verified.
- [ ] Baseline network configurations preserved.

### 12.8 Limitations

Successful internal network communication does not independently confirm that Wazuh application services, endpoint agents, security event collection, or firewall configurations are functioning correctly.

Additionally, internet access restrictions have only been confirmed for Windows 11 during this verification phase.

Further testing is required before the laboratory can be considered fully validated for controlled cybersecurity simulations.

### 12.9 Lessons Learned

During the network implementation and verification process, I developed a greater understanding of the relationship between virtual network adapters, IP addressing, routing, network isolation, and system communication.

One important lesson was recognizing that the absence of internet connectivity does not necessarily indicate a technical failure.

In a security-focused environment, restricted connectivity may represent an intentional security control.

This experience reinforced the importance of evaluating actual system behavior against established infrastructure requirements rather than making assumptions about how a system should operate.

### 12.10 Enterprise Application

Enterprise IT departments perform infrastructure validation before deploying applications and security monitoring technologies.

These validation activities help ensure that systems communicate as intended, required services are accessible, and unnecessary network exposure is restricted.

The verification process performed in this laboratory introduces practical concepts used in infrastructure deployment, network administration, change management, and cybersecurity operations.

### 12.11 Conclusion

The internal network connectivity milestone has been successfully completed.

The laboratory is ready to proceed with application connectivity verification, Wazuh endpoint integration, centralized security monitoring, and network baseline development.

Additional security validation will be performed before conducting controlled threat simulation exercises.

## 13. Troubleshooting Methodology

A structured troubleshooting methodology will be used to investigate network-related problems.

### Step 1 — Identify the Problem

Determine whether the issue affects:

- A single virtual machine.
- Multiple virtual machines.
- A specific network service.
- Local network communication.
- External network communication.

### Step 2 — Verify the Virtual Infrastructure

Review the VirtualBox network configuration, including adapter status, internal network name, and virtual cable connection.

### Step 3 — Verify IP Configuration

Confirm that the source and destination systems have appropriate IP addresses, subnet masks, and routing configurations.

### Step 4 — Test Basic Connectivity

Use ICMP testing to determine whether the destination responds.

### Step 5 — Investigate Firewall Rules

Review firewall configurations to determine whether relevant traffic is being permitted or blocked.

### Step 6 — Verify Application Services

Determine whether the required application is running and listening on the appropriate port.

### Step 7 — Apply Corrective Actions

Modify only the settings necessary to address the identified problem.

### Step 8 — Verify the Resolution

Repeat the original test and confirm whether expected functionality has been restored.

### Step 9 — Document the Findings

Record the problem, initial hypothesis, troubleshooting actions, results, corrective measures, and lessons learned.

Detailed troubleshooting investigations will be tracked using GitHub Issues.

## 14. Troubleshooting Experience

### 14.1 Windows 11 Internet Connectivity

During the initial deployment, Windows 11 was unable to access the internet.

My initial assumption was that the network configuration was incorrect.

After reviewing the VirtualBox network settings and performing connectivity tests, I confirmed that Windows 11 could communicate with the Wazuh server at 10.10.10.10.

This demonstrated that internal network connectivity was functioning.

The absence of internet connectivity was consistent with the intended VirtualBox Internal Network configuration.

This experience reinforced the importance of understanding expected network behavior before making configuration changes.

### 14.2 Ubuntu Server Reachability

During laboratory deployment, Ubuntu Server was initially reported as unreachable.

The issue was investigated and connectivity was subsequently reported as restored.

The exact corrective action and root cause require further documentation before a final technical conclusion can be established.

### 14.3 Lessons Learned

These experiences demonstrated that:

- A functioning virtual machine does not automatically indicate a functioning network.
- Internal connectivity and internet connectivity are separate concepts.
- Network isolation can be an intentional security control.
- Firewall restrictions may affect diagnostic results.
- Successful ping responses do not guarantee application availability.
- Troubleshooting requires a systematic approach.
- Root causes should not be assumed without supporting evidence.

## 15. Network Baseline Development

A network baseline represents the expected behavior of a system under normal operating conditions.

After initial configuration and verification, baseline information will be collected for future comparison.

The baseline will include:

- Assigned IP addresses.
- Network interface configurations.
- Routing information.
- Active network services.
- Listening network ports.
- Expected communication between systems.
- Normal security event activity.
- Firewall configurations.
- Expected network traffic patterns.

Future security exercises will use this information to identify deviations from expected behavior.

Wireshark and Wazuh may be used to support baseline collection and investigation.

## 16. Network Risks and Limitations

| Identified Risk | Potential Impact | Mitigation Strategy |
|---|---|---|
| Duplicate IP addresses | Connectivity conflicts | Maintain an address allocation record |
| Incorrect subnet configuration | Communication failures | Verify IP settings |
| Incorrect virtual network name | Systems unable to communicate | Standardize network configuration |
| Unintended external connectivity | Increased security exposure | Verify adapter and routing configurations |
| Excessive firewall permissions | Unauthorized service access | Apply least-privilege firewall rules |
| Blocked required services | Application communication failures | Verify necessary ports |
| Unencrypted communication | Potential data exposure | Prefer secure protocols where supported |
| Excessive administrative access | Unauthorized configuration changes | Apply least privilege |
| Flat network architecture | Increased lateral movement risk | Introduce controlled segmentation |
| Untrusted AI recommendations | Incorrect network changes | Independently validate AI output |

The initial laboratory uses a flat internal network. While this simplifies foundational networking exercises, it does not provide the internal access restrictions associated with a segmented enterprise architecture.

## 17. Future Network Development

After completing the foundational networking exercises, the laboratory may be expanded to include:

- Virtual routers and firewalls.
- Multiple IP subnets.
- Network segmentation.
- VLAN concepts.
- Controlled inter-network communication.
- Centralized DNS services.
- DHCP services.
- Network traffic monitoring.
- Intrusion detection systems.
- Firewall rule development.
- Restricted administrative networks.
- Dedicated security monitoring networks.
- Controlled AI service communication.

Future network changes will be implemented gradually to ensure that the underlying networking concepts are understood before introducing additional complexity.

## 18. AI-Assisted Network Security

Artificial intelligence will eventually be evaluated as a supporting technology for defensive network security operations.

Potential applications include:

- Summarizing network security events.
- Explaining unfamiliar network protocols.
- Assisting with log interpretation.
- Identifying potentially unusual communication patterns.
- Supporting firewall rule reviews.
- Generating network troubleshooting recommendations.
- Assisting with incident documentation.
- Evaluating potential configuration weaknesses.

AI-generated findings will be independently validated using system logs, network captures, configuration evidence, and established technical references.

Artificial intelligence will not be permitted to make unrestricted network configuration changes.

Host-based AI services will require an explicitly designed and restricted integration method before communicating with the isolated laboratory.

## 19. Enterprise Relevance

Enterprise organizations rely on network infrastructure to support communication between workstations, servers, applications, and security monitoring platforms.

Network administrators and cybersecurity professionals must understand how systems communicate, how network access is controlled, and how configuration problems can affect security operations.

This laboratory provides opportunities to develop practical experience in:

- IPv4 addressing and subnetting.
- Network administration.
- Network isolation and segmentation.
- Connectivity troubleshooting.
- Firewall management.
- Endpoint communication.
- Security monitoring.
- Network traffic investigation.
- Infrastructure risk management.
- Technical documentation.

Although the environment operates on a smaller scale than an enterprise network, many of the fundamental networking and security principles are directly applicable to professional IT environments.

## 20. Personal Learning Objectives

My objective is not simply to establish communication between virtual machines.

I intend to develop a deeper understanding of how network infrastructure operates, how security controls influence communication, and how cybersecurity professionals identify and investigate network-related problems.

Through this laboratory, I aim to improve my ability to:

- Understand network behavior rather than memorize configuration settings.
- Identify the relationship between IP addresses, subnet masks, and routing.
- Recognize expected and unexpected network communication.
- Investigate connectivity failures systematically.
- Evaluate network security risks.
- Understand how centralized monitoring depends on reliable network infrastructure.
- Explain technical decisions in a professional manner.
- Apply foundational networking knowledge to real-world cybersecurity scenarios.

## 21. Current Implementation Status

**Last Updated:** December 3, 2026

### 21.1 Infrastructure Deployment

| Milestone | Status |
|---|---|
| Physical host infrastructure | Completed |
| VirtualBox installation | Completed |
| Kali Linux installation | Completed |
| Ubuntu Server installation | Completed |
| Ubuntu Desktop installation | Completed |
| Windows 11 installation | Completed |
| Wazuh installation | Completed |
| VirtualBox internal network creation | Completed |

### 21.2 Network Implementation and Validation

| Milestone | Status |
|---|---|
| Windows 11 internal connectivity | Verified |
| Ubuntu Server internal connectivity | Verified |
| Ubuntu Desktop internal connectivity | Verified |
| Kali Linux internal connectivity | Verified |
| Wazuh internal connectivity | Verified |
| Internal network connectivity validation | Completed |
| Windows 11 internet restriction | Verified |
| Previous network reachability issues | Resolved |
| Complete IP address inventory | Pending documentation |
| Complete virtual adapter review | Pending verification |
| External network isolation across remaining systems | Pending verification |

### 21.3 Security Monitoring and Validation

| Milestone | Status |
|---|---|
| Wazuh application service verification | Pending |
| Application port verification | Pending |
| Windows firewall configuration review | Pending |
| Linux firewall configuration review | Pending |
| Wazuh endpoint agent deployment | Pending verification |
| Endpoint registration | Pending verification |
| Security event collection | Pending verification |
| Network baseline collection | Planned |
| Virtual machine baseline snapshots | Pending verification |
| Wireshark traffic analysis | Planned |

### 21.4 Future Cybersecurity Development

| Milestone | Status |
|---|---|
| System hardening | Planned |
| Authentication monitoring | Planned |
| File integrity monitoring | Planned |
| Vulnerability management | Planned |
| Controlled threat simulations | Planned |
| Security alert investigation | Planned |
| Incident response documentation | Planned |
| Network segmentation | Future development |
| Python security automation | Future development |
| AI-assisted cybersecurity analysis | Future development |

### 21.5 Current Project Milestone

The laboratory's foundational virtual infrastructure and internal network connectivity have been successfully established.

All five virtual machines are operational and capable of internal network communication.

Windows 11 has been verified to operate without direct internet access, consistent with the intended network design.

The next implementation phase will focus on validating Wazuh application services, establishing endpoint monitoring, and collecting security events.

### 21.6 Professional Development

Completing the internal connectivity milestone provided practical experience in virtual infrastructure deployment, network configuration, connectivity troubleshooting, and infrastructure verification.

The knowledge gained during this phase will support subsequent learning activities involving centralized security monitoring, threat detection, incident investigation, and AI-assisted cybersecurity defense.

## 22. Revision History and Change Management

### 22.1 Purpose

The purpose of maintaining a revision history is to establish a documented record of infrastructure changes, technical verification activities, configuration decisions, and project development.

As the laboratory evolves, technical documentation will be updated to reflect the current operational environment.

Previous versions will remain available through GitHub version control.

### 22.2 Document Revision History

| Version | Date | Description |
|---|---|---|
| 1.0 | December 2026 | Initial network architecture documentation, proposed IP addressing strategy, VirtualBox network configuration, security objectives, and implementation requirements. |
| 1.1 | December 3, 2026 | Updated documentation following successful internal network connectivity validation and verification of Windows 11 internet access restrictions. |

### 22.3 Version 1.1 — Change Summary

**Change Category:** Infrastructure Verification and Documentation Update

**Change Status:** Completed

#### Reason for Change

The original network architecture document was created during the initial infrastructure deployment phase.

Several network configurations and connectivity tests were identified as proposed or pending verification.

Following successful internal connectivity testing, the documentation required revision to accurately represent the current operating environment.

#### Changes Implemented

- Updated network architecture documentation to reflect operational internal connectivity.
- Confirmed communication across all five virtual machines.
- Documented Windows 11 internet access restrictions.
- Updated network verification results.
- Updated previously pending infrastructure milestones.
- Documented the resolution of network reachability issues.
- Identified remaining application and security verification requirements.
- Established the next implementation phase.

#### Impact Assessment

This revision improves the accuracy and reliability of the laboratory's technical documentation.

No additional network configuration changes are claimed as part of this documentation revision.

The update reflects the results of completed connectivity verification activities.

#### Validation Results

Internal network connectivity has been successfully established.

Additional verification remains necessary for application services, endpoint security monitoring, firewall configurations, and external network isolation.

### 22.4 Documentation Management Strategy

Future documentation updates will be performed following significant infrastructure changes, successful verification activities, security configuration changes, and completed troubleshooting investigations.

Each major revision will include:

- The reason for the change.
- A description of the change.
- Relevant verification results.
- Security considerations.
- Remaining limitations.
- Lessons learned.

### 22.5 Lessons Learned

Maintaining accurate technical documentation is an important responsibility in IT and cybersecurity environments.

Documentation should reflect verified system behavior rather than outdated configurations or unconfirmed assumptions.

This revision establishes a structured approach to managing technical documentation throughout the development of the AI Cybersecurity Defense Home Lab.

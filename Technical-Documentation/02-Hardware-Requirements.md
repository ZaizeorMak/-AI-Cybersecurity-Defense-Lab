# Hardware and Software Requirements

## 1. Introduction

The AI Cybersecurity Defense Home Lab was developed using a dedicated physical workstation capable of supporting multiple virtual machines, centralized security monitoring, network security exercises, and local artificial intelligence workloads.

The hardware and software infrastructure serves as the foundation for a controlled environment that simulates components of an enterprise IT and cybersecurity environment.

The purpose of documenting these requirements is to demonstrate an understanding of hardware selection, virtualization, resource allocation, system performance, infrastructure planning, and security considerations.

This documentation will also serve as a reference for future troubleshooting, infrastructure improvements, and laboratory expansion.

## 2. Project Objectives

The infrastructure is designed to support the following objectives:

- Operate multiple Windows and Linux virtual machines simultaneously.
- Establish a controlled and isolated virtual network.
- Simulate components of an enterprise IT environment.
- Implement centralized security monitoring using Wazuh.
- Conduct authorized cybersecurity testing.
- Develop Windows and Linux system administration skills.
- Investigate security events and potential threats.
- Implement local AI-assisted cybersecurity analysis.
- Develop Python-based security automation.
- Monitor and optimize system resource utilization.

## 3. Physical Host System Specifications

| Component | Specification |
|---|---|
| Processor | AMD Ryzen 9 9900X |
| CPU Cores | 12 cores |
| CPU Threads | 24 threads |
| System Memory | 64 GB DDR5 |
| Graphics Card | AMD Radeon AI PRO R9700 |
| GPU Memory | 32 GB VRAM |
| Primary Storage | 2 TB NVMe SSD |
| Motherboard | MSI MAG X870E Tomahawk WiFi |
| Host Operating System | Ubuntu Linux |
| Virtualization Platform | Oracle VirtualBox |
| Primary Function | Cybersecurity education, virtualization, and AI research |

## 4. Hardware Selection and Technical Justification

### 4.1 Central Processing Unit (CPU)

The AMD Ryzen 9 9900X provides 12 physical cores and 24 processing threads, making it suitable for operating multiple virtual machines and processing security-related workloads.

Virtualization requires the host processor to distribute computing resources between the host operating system and individual guest operating systems.

The processor supports workloads such as:

- Simultaneous Windows and Linux virtual machines.
- Security event processing.
- System monitoring.
- Python automation.
- Network security exercises.
- Vulnerability assessments.
- Security log analysis.
- CPU-based artificial intelligence processing.

CPU utilization will be monitored throughout the project to identify performance bottlenecks and prevent excessive resource allocation.

### 4.2 Random Access Memory (RAM)

The workstation contains 64 GB of DDR5 memory.

Memory capacity is an important consideration because each virtual machine requires dedicated or allocated memory to operate effectively.

The laboratory includes multiple operating systems with different memory requirements. Wazuh may also require additional memory as security logs and monitored endpoints increase.

The available memory allows the laboratory to support:

- Multiple active virtual machines.
- Windows and Linux operating systems.
- Centralized security monitoring.
- Security analysis applications.
- Local AI applications.
- Development and automation tools.
- Host operating system requirements.

Memory utilization will be reviewed periodically to prevent excessive resource consumption, swapping, and system instability.

### 4.3 Graphics Processing Unit (GPU)

The AMD Radeon AI PRO R9700 contains 32 GB of dedicated video memory.

Although the graphics card is not required for most traditional cybersecurity laboratory exercises, it was selected to support local artificial intelligence research and future AI-assisted cybersecurity workloads.

Potential applications include:

- Running locally hosted large language models.
- AI-assisted security log analysis.
- Security alert summarization.
- Threat intelligence research.
- Incident report generation.
- Security automation development.
- Evaluating AI-generated security recommendations.
- Researching AI hallucinations and inaccurate conclusions.
- Investigating prompt injection and other AI-related security risks.

Local AI processing may reduce dependence on external cloud-based AI services and provide greater control over laboratory data.

The GPU is intended primarily for AI processing on the host operating system. Direct GPU acceleration inside VirtualBox guest operating systems is not currently assumed or required.

AI-generated findings will be treated as analytical assistance rather than authoritative security conclusions.

### 4.4 Storage Infrastructure

The workstation uses a 2 TB NVMe solid-state drive.

Virtualized environments require sufficient storage for operating system installations, virtual machine disk images, security logs, applications, snapshots, and project documentation.

NVMe storage was selected to improve performance during:

- Virtual machine startup and shutdown.
- Operating system installation.
- Security log processing.
- Application installation.
- Virtual machine snapshot creation.
- File system operations.
- Local AI model loading.

Storage utilization will be monitored because security logs, virtual machine snapshots, and AI models can consume significant amounts of disk space over time.

A storage management strategy will be developed as the laboratory expands.

### 4.5 Motherboard and System Expandability

The MSI MAG X870E Tomahawk motherboard provides the infrastructure necessary to support the processor, system memory, graphics card, storage devices, and networking components.

System expandability is an important consideration because future cybersecurity and AI workloads may require additional resources.

Potential future upgrades include:

- Additional NVMe storage.
- Expanded system memory.
- Dedicated laboratory storage.
- Additional networking equipment.
- External backup solutions.

Hardware upgrades will be evaluated based on demonstrated laboratory requirements rather than unnecessary increases in computing capacity.

## 5. Host Operating System Selection

Ubuntu Linux was selected as the primary host operating system.

Linux is widely used in enterprise servers, cybersecurity environments, software development, cloud infrastructure, and artificial intelligence applications.

Using Ubuntu as the host operating system provides opportunities to develop practical experience with:

- Linux command-line administration.
- Package management.
- User and group administration.
- File permissions.
- System services.
- Process management.
- Network configuration.
- System troubleshooting.
- Security hardening.
- Python development.
- Containerization.
- Local artificial intelligence deployment.

Ubuntu also provides the foundation for integrating virtualization and local AI technologies into a single physical workstation.

## 6. Virtualization Platform

Oracle VirtualBox was selected to create and manage the virtual laboratory environment.

Virtualization allows multiple operating systems to operate independently on a single physical computer without requiring separate physical hardware for every system.

The primary benefits include:

- Reduced physical hardware requirements.
- Flexible virtual machine resource allocation.
- Virtual network isolation.
- Virtual machine snapshots.
- Repeatable security exercises.
- Operating system experimentation.
- Recovery from unsuccessful configurations.
- Controlled cybersecurity testing.

VirtualBox also allows the laboratory infrastructure to be modified as new learning objectives are introduced.

## 7. Virtual Machine Infrastructure

The laboratory currently consists of five primary systems.

| Virtual Machine | Assigned Role | Primary Function |
|---|---|---|
| Kali Linux | Security Testing Workstation | Authorized security assessments and threat simulation |
| Ubuntu Server | Enterprise Linux Server | Server administration, service management, and security monitoring |
| Ubuntu Desktop | AI Security Workstation | Defensive security research, Python automation, and AI integration |
| Windows 11 | Enterprise Endpoint | Windows administration and endpoint security |
| Wazuh | Security Monitoring Platform | Centralized security monitoring, log collection, and threat detection |

Each virtual machine represents a different component commonly found within an enterprise technology environment.

This design allows security events to be generated, collected, investigated, and documented within a controlled laboratory.

## 8. Proposed Virtual Machine Resource Allocation

The following resource allocations represent an initial planning baseline. Actual allocations will be documented and adjusted according to system performance and application requirements.

| Virtual Machine | vCPU | RAM | Virtual Storage |
|---|---:|---:|---:|
| Kali Linux | 2 | 4 GB | 60 GB |
| Ubuntu Server | 2 | 4 GB | 60 GB |
| Ubuntu Desktop | 4 | 8 GB | 100 GB |
| Windows 11 | 4 | 8 GB | 100 GB |
| Wazuh | 4 | 12 GB | 150 GB |
| Total | 16 | 36 GB | 470 GB |

The proposed allocation leaves approximately 28 GB of physical memory outside the configured guest memory allocations for the host operating system, virtualization overhead, AI applications, and other processes.

Actual available memory will depend on active workloads and system overhead.

Virtual machine resources will be reviewed and adjusted based on CPU utilization, memory consumption, storage usage, and application responsiveness.

## 9. Software Infrastructure

### 9.1 Currently Installed Laboratory Components

| Software | Purpose | Status |
|---|---|---|
| VirtualBox | Virtual machine management | Installed |
| Kali Linux | Authorized security testing | Installed |
| Ubuntu Server | Linux server administration | Installed |
| Ubuntu Desktop | Defensive security research | Installed |
| Windows 11 | Windows endpoint administration | Installed |
| Wazuh | Centralized security monitoring | Installed |

Installation does not necessarily indicate that all services, integrations, and security configurations have been completed.

Additional verification will be performed throughout the project.

### 9.2 Planned Security Tools

| Software | Intended Purpose |
|---|---|
| Wireshark | Network traffic analysis |
| Nmap | Authorized network discovery and assessment |
| Sysmon | Enhanced Windows event logging |
| Windows Defender | Endpoint protection |
| OpenSSH | Secure remote system administration |
| UFW | Linux host firewall management |
| Auditd | Linux security event auditing |
| Python | Security automation and data processing |
| Git | Version control and technical documentation |

### 9.3 Planned AI Integration

| Software | Intended Purpose |
|---|---|
| Ollama | Local large language model deployment |
| Open WebUI | Interface for interacting with local AI models |
| Python | AI-assisted security automation |
| Local LLMs | Security event interpretation and analysis |
| ROCm | Supported AMD GPU-accelerated computing workloads |

These technologies will be evaluated for their potential to improve defensive cybersecurity workflows while maintaining appropriate security controls.

## 10. Resource Management and Performance Monitoring

An important component of this project is learning how to manage computing resources effectively.

The following areas will be monitored:

- CPU utilization.
- System memory utilization.
- GPU utilization.
- GPU memory consumption.
- Storage capacity.
- Virtual machine responsiveness.
- Security log growth.
- Operating temperatures.
- Network performance.

Potential monitoring commands include:

| Command | Purpose |
|---|---|
| top | Monitor running processes and CPU usage |
| htop | Review interactive system resource utilization |
| free -h | Review system memory consumption |
| df -h | Monitor available storage capacity |
| lsblk | Identify storage devices |
| lscpu | Review processor information |
| ip addr | Review network interfaces |
| uptime | Review system uptime and load averages |
| vmstat | Review system resource activity |

Monitoring these resources will help identify performance issues before they negatively affect laboratory operations.

## 11. Security Considerations

The laboratory infrastructure will be configured with security as a primary consideration.

Planned and implemented security practices include:

- Isolated virtual networking.
- Controlled administrative access.
- Operating system updates.
- Virtual machine snapshots.
- Secure authentication.
- System hardening.
- Centralized security monitoring.
- Restricted external network access during security exercises.
- Protection of sensitive information.
- Independent verification of AI-generated findings.

All cybersecurity testing will be conducted exclusively against authorized laboratory systems.

Sensitive information, including passwords, API keys, authentication tokens, and private system information, will not be published in the public project repository.

## 12. Infrastructure Limitations and Risk Management

Although the workstation provides substantial computing resources, operating multiple virtual machines and local AI models simultaneously may introduce performance limitations.

Potential risks include:

| Risk | Potential Impact | Mitigation |
|---|---|---|
| Excessive CPU allocation | Reduced system responsiveness | Monitor utilization and adjust vCPU allocations |
| Insufficient available memory | System instability or excessive swapping | Review memory usage and limit concurrent workloads |
| Excessive log accumulation | Reduced available storage | Implement log retention policies |
| Excessive snapshots | Increased storage consumption | Maintain an organized snapshot strategy |
| GPU memory exhaustion | Reduced AI performance or model loading failures | Select appropriate model sizes |
| Incorrect network configuration | Loss of connectivity or unintended exposure | Validate network settings |
| Host hardware failure | Loss of laboratory availability | Maintain independent backups |
| AI-generated inaccuracies | Incorrect security conclusions | Independently validate AI findings |

Identifying these limitations provides an opportunity to practice infrastructure risk management and preventive maintenance.

## 13. Backup and Recovery Strategy

Virtual machine snapshots will be used to preserve known working configurations

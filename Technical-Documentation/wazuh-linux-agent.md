# Wazuh Agent Deployment and Verification

## Objective

Deploy and configure a Wazuh agent on Ubuntu Server to establish centralized endpoint security monitoring within an isolated virtual cybersecurity lab.

## Environment

- Virtualization platform: Oracle VirtualBox
- Endpoint: Linux-01
- Operating system: Ubuntu Server 26.04.1 LTS
- Endpoint IP address: 10.10.10.20
- Wazuh manager IP address: 10.10.10.10
- Wazuh agent version: 4.14.11
- Network: AI-Defense-Lab

## Implementation

1. Verified internal network connectivity.
2. Diagnosed and resolved external network connectivity issues.
3. Configured a secondary NAT interface using Netplan.
4. Updated and upgraded Ubuntu Server.
5. Downloaded and imported the Wazuh signing key.
6. Configured the official Wazuh package repository.
7. Identified and installed a compatible Wazuh agent version.
8. Enabled and started the Wazuh agent.
9. Verified successful communication with the Wazuh manager.

## Verification Results

The Wazuh agent service reported an active status, and its connection state confirmed successful communication with the manager.

At the time of verification:

- Agent status: Connected
- Generated events: 2,676
- Messages sent: 2,647
- Buffered events: 37
- File Integrity Monitoring: Initial scan completed
- System inventory collection: Operational

## Challenges and Troubleshooting

Several challenges were encountered during deployment, including missing internet connectivity, YAML configuration errors, command syntax errors, incorrect directory paths, and differences between Linux package managers.

Each issue was investigated and resolved using systematic troubleshooting techniques.

## Known Limitations

The Ubuntu 22.04 Security Configuration Assessment policy was skipped because of an operating system version check. Compatibility with Ubuntu 26.04.1 requires further investigation.

## Lessons Learned

This exercise strengthened my understanding of Linux administration, network routing, DHCP, DNS, cryptographic signing keys, software repositories, endpoint monitoring, and centralized security management.

## Status

Agent installation and communication verification completed successfully. Dashboard verification is pending.

## Next Steps

Verify endpoint visibility in the Wazuh dashboard, generate controlled security events, and investigate the resulting alerts.

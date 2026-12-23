# Enterprise Cybersecurity Home Lab

## Project Overview

This project documents the design, implementation, and validation of an enterprise-style cybersecurity home lab built using VMware Workstation Pro.

I developed this environment to strengthen my hands-on experience with network security, Active Directory administration, SIEM monitoring, security event investigation, and defensive cybersecurity operations.

The lab integrates pfSense, Windows Server 2025, Kali Linux, Windows 11, Ubuntu, and Wazuh to simulate a segmented enterprise network.

Throughout this project, I focused on understanding how these technologies interact in a security environment, troubleshooting connectivity issues, and validating security controls through practical testing.

## Project Objectives

The primary objectives of this project were to:

- Deploy and configure an enterprise-style firewall.
- Implement network segmentation across multiple security zones.
- Establish an Active Directory domain using Windows Server 2025.
- Configure organizational units, domain users, and security groups.
- Implement Windows security auditing through Group Policy.
- Integrate Windows Server authentication events with Wazuh.
- Conduct controlled authentication security simulations.
- Investigate security events using centralized monitoring.
- Validate firewall rules through connectivity testing and log analysis.

## Technical Documentation

The following documents provide detailed explanations of the lab's architecture, implementation, security controls, and investigations.

| Documentation | Description |
|---|---|
| [Network Architecture](docs/network-architecture.md) | Virtual network topology and security zones |
| [pfSense Configuration](docs/pfsense-configuration.md) | Firewall rules, routing, DHCP, and segmentation |
| [Active Directory](docs/active-directory.md) | Windows Server 2025, domain services, and Group Policy |
| [Wazuh Integration](docs/wazuh-integration.md) | SIEM deployment, agent enrollment, and event monitoring |
| [Security Investigations](docs/security-investigations.md) | Authentication simulation and SOC investigation findings |

## Technologies Used

| Technology | Purpose |
|---|---|
| VMware Workstation Pro | Virtualization |
| pfSense CE 2.9.2 | Firewall, routing, DHCP, DNS, and NAT |
| Windows Server 2025 | Active Directory Domain Services |
| Windows 11 | Trusted workstation |
| Ubuntu 24.04 LTS | Wazuh server |
| Wazuh 4.14.3 | SIEM monitoring and security analysis |
| Kali Linux | Network testing and security validation |
| PowerShell | Windows administration and diagnostics |
| Git and GitHub | Version control and project documentation |

## Network Architecture

The environment is divided into four virtual networks managed through pfSense.

| Network | Subnet | Purpose |
|---|---|---|
| WAN | 192.168.195.0/24 | VMware NAT internet connectivity |
| LAN | 192.168.10.0/24 | Trusted endpoints and Wazuh |
| ISOLATED | 192.168.20.0/24 | Controlled security testing |
| ADLAB | 192.168.30.0/24 | Active Directory infrastructure |

pfSense provides routing between these networks while enforcing firewall policies designed to restrict unauthorized communication.

Specific firewall exceptions allow approved services, including Wazuh agent communication between ADLAB and the trusted LAN.

### Network Topology Diagram

View the [Network Architecture Diagram](docs/network-architecture.md) for a visual overview of the segmented environment.y

### Important Systems

| System | IP Address | Role |
|---|---|---|
| pfSense LAN | 192.168.10.1 | Trusted LAN gateway |
| pfSense ISOLATED | 192.168.20.1 | Isolated network gateway |
| pfSense ADLAB | 192.168.30.1 | Active Directory gateway |
| Ubuntu/Wazuh | 192.168.10.50 | SIEM server |
| WinServer-01 | 192.168.30.10 | Domain controller |
| Kali Linux | 192.168.20.100 | Security testing workstation |
| Windows 11 | 192.168.10.100 | Trusted workstation |

## Active Directory Implementation

Windows Server 2025 was deployed as the domain controller for the following environment:

- **Domain:** `cyberlab.test`
- **Domain Controller:** `WinServer-01`
- **NetBIOS Name:** `CYBERLAB`
- **Forest Functional Level:** Windows Server 2025
- **Domain Functional Level:** Windows Server 2025

The Active Directory environment includes:

- Active Directory Domain Services
- DNS
- Organizational Units
- Domain user accounts
- Security groups
- Group Policy
- Advanced security auditing

For a personalized lab environment, I created fictional domain accounts inspired by current University of Georgia offensive football players.

These accounts were organized into position-based organizational units, providing a practical environment for testing identity management, authentication security, and access controls.

## Group Policy and Security Auditing

I configured a dedicated Group Policy Object named:

`CyberLab-DC-Security-Auditing`

The policy was linked to the Domain Controllers organizational unit.

Auditing was configured to monitor:

- Successful and failed logon attempts
- Kerberos authentication activity
- Account lockouts
- User account modifications
- Security group changes
- Computer account management
- Active Directory changes

These settings allow Windows Server to generate security events that can be investigated through Wazuh.

## Wazuh SIEM Integration

Wazuh was deployed on Ubuntu 24.04 LTS to provide centralized security monitoring.

Windows Server 2025 was enrolled as a Wazuh agent, allowing Windows Security events to be collected and analyzed.

Communication was configured through pfSense using narrowly scoped firewall rules.

| Port | Purpose |
|---|---|
| TCP 1514 | Wazuh agent communication |
| TCP 1515 | Wazuh agent enrollment |

The integration was validated by generating an Active Directory account modification event and confirming its detection in Wazuh.

### Active Directory Account Modification

An account modification was performed against a test domain user.

Windows recorded the activity as:

**Event ID 4738: A user account was changed.**

Wazuh successfully identified the activity and generated a corresponding alert.

- **Rule Description:** User account changed
- **Rule Level:** 8

This verified that Active Directory security events were successfully reaching the SIEM.

## Security Investigation: Failed Authentication Attempts

A controlled authentication simulation was conducted against a fictional test account within the CYBERLAB domain.

Two unsuccessful authentication attempts were generated and investigated using Windows Security logs and Wazuh.

### Investigation Findings

| Field | Result |
|---|---|
| Target Account | gstockton |
| Domain | CYBERLAB |
| Windows Event ID | 4625 |
| Wazuh Rule ID | 60122 |
| Rule Level | 5 |
| Source Address | ::1 |
| Detected Events | 2 |

Both events were successfully identified in Wazuh Threat Hunting.

The IPv6 loopback address indicated that the attempts originated locally from Windows Server.

This exercise demonstrated how Windows authentication activity can be collected, classified, and investigated through centralized security monitoring.

### Authentication Detection Evidence

![Active Directory Failed Login Detection in Wazuh](screenshots/AD-Failed-Login-Detection-Wazuh.png)

## Network Segmentation Validation

Network security controls were validated through connectivity testing from Kali Linux and Windows Server.

Testing confirmed:

- Internet connectivity through pfSense.
- DNS resolution from isolated networks.
- Restricted HTTPS communication between security zones.
- Authorized Wazuh agent communication.
- Blocked unauthorized access to trusted LAN resources.

### Kali Linux Isolation Test

Kali Linux was connected to the isolated network.

Testing verified that Kali could access the internet and resolve DNS queries while direct HTTPS communication to Wazuh was unsuccessful.

![Kali Linux Network Isolation Test](screenshots/Kali-Network-Isolation-Test.png)

### ADLAB Firewall Validation

Windows Server was used to test approved and restricted communication with Wazuh.

| Test | Result |
|---|---|
| Wazuh TCP 1514 | Allowed |
| Wazuh TCP 1515 | Allowed |
| Wazuh HTTPS TCP 443 | Blocked |
| External HTTPS TCP 443 | Allowed |

![ADLAB Firewall Segmentation Test](screenshots/ADLAB-Firewall-Segmentation-Test.png)

### pfSense Firewall Logs

pfSense firewall logs were used to identify traffic blocked by the ADLAB-to-LAN firewall policy.

![pfSense Firewall Block Logs](screenshots/pfSense-Firewall-Block-Logs.png)

## Troubleshooting and Lessons Learned

Throughout this project, I encountered and resolved several challenges involving virtual networking, firewall configuration, and connectivity.

These included:

- Configuring multiple VMware LAN segments.
- Assigning pfSense interfaces to the correct virtual networks.
- Troubleshooting DHCP and routing issues.
- Migrating Ubuntu/Wazuh from VMware NAT to a trusted LAN.
- Configuring a DHCP reservation for the Wazuh server.
- Investigating ARP resolution problems between virtual machines.
- Troubleshooting firewall rule ordering.
- Configuring Active Directory DNS.
- Validating Wazuh agent connectivity across segmented networks.

One of the most valuable lessons was understanding that successful network configuration requires more than assigning IP addresses.

I learned to verify connectivity at multiple layers, examine routing tables, inspect firewall logs, and validate security policies through controlled testing.

## Hardware Considerations

This environment was built using an Acer Swift Go 14 laptop running Windows 11 with approximately 15.7 GB of usable RAM.

Because of these resource limitations, I operated the lab in stages rather than running every virtual machine simultaneously.

This required planning which systems were necessary for each exercise and carefully managing VM resource allocations.

## Key Takeaways

This project strengthened my practical understanding of:

1. Enterprise network segmentation.
2. Firewall administration and rule management.
3. Windows Server and Active Directory.
4. Group Policy security auditing.
5. Centralized SIEM monitoring.
6. Windows authentication event analysis.
7. Security incident investigation.
8. Virtualization and resource management.
9. Network troubleshooting and validation.

The project provided hands-on experience combining several cybersecurity technologies into a functional environment designed around realistic defensive security workflows.

## Disclaimer

This environment was created for educational purposes.

All authentication simulations, network tests, and security investigations were conducted within systems I own and control.

The Active Directory accounts are fictional lab identities inspired by public football roster information and are not associated with the actual individuals.

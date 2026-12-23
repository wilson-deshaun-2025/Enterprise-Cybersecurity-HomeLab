# Wazuh SIEM Integration and Security Monitoring

## Overview

A major objective of my cybersecurity home lab was to implement centralized security monitoring using Wazuh.

I deployed Wazuh on an Ubuntu virtual machine and integrated it with Windows Server 2025 to monitor Active Directory authentication activity, account modifications, and security events.

This integration allowed me to generate controlled security events on Windows Server and investigate the corresponding alerts through the Wazuh dashboard.

The implementation also demonstrated how security monitoring can operate across separate network segments using narrowly scoped firewall rules.

## Wazuh Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu 24.04 LTS |
| SIEM Platform | Wazuh 4.14.3 |
| Deployment | All-in-one |
| Monitoring Server IP | 192.168.10.50 |
| Network | Trusted LAN |
| Default Gateway | 192.168.10.1 |
| Virtualization | VMware Workstation Pro |
| RAM Allocation | 4 GB |

The Wazuh installation includes:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard

These components provide centralized event collection, analysis, indexing, and visualization.

## Network Architecture

The Wazuh server operates within the trusted LAN:

`192.168.10.0/24`

Its reserved IP address is:

`192.168.10.50`

The monitored Windows Server domain controller operates on a separate network:

`192.168.30.0/24`

| System | IP Address | Network |
|---|---|---|
| Ubuntu/Wazuh | 192.168.10.50 | Trusted LAN |
| WinServer-01 | 192.168.30.10 | ADLAB |
| pfSense LAN | 192.168.10.1 | Trusted LAN |
| pfSense ADLAB | 192.168.30.1 | ADLAB |

pfSense provides routing and firewall enforcement between the networks.

## Migrating Wazuh to the Trusted LAN

Ubuntu/Wazuh was originally connected directly to VMware NAT.

Its original address was:

`192.168.195.135`

To integrate the monitoring server into the segmented environment, I migrated Ubuntu to the VMware LAN segment:

`cyber-range-LAN`

The original NAT adapter was preserved but disconnected.

After connecting Ubuntu to the trusted LAN, the server received its network configuration through pfSense DHCP.

### Initial Connectivity Verification

The following commands were used:

```bash
ip -br addr
ip route
ping -c 4 1.1.1.1
```

The results confirmed that Ubuntu had received an address on the trusted LAN and was using pfSense as its default gateway.

DNS resolution was also verified:

```bash
nslookup google.com
```

## DHCP Reservation

Because Wazuh agents require a consistent destination, I configured a DHCP reservation in pfSense.

| Setting | Value |
|---|---|
| Reserved IP | 192.168.10.50 |
| MAC Address | 00:0c:29:5a:e8:27 |
| Interface | LAN |
| Purpose | Wazuh SIEM Server |

The reservation was placed outside the existing dynamic DHCP allocation range.

After the reservation was applied, Ubuntu successfully received its new address.

### Verification

```bash
ip -br addr
ip route
```

The results confirmed:

- IPv4 address: 192.168.10.50
- Default gateway: 192.168.10.1

Internet access and DNS resolution remained operational.

## Wazuh Service Verification

After migrating Ubuntu, I verified that the core Wazuh services remained operational.

```bash
sudo systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard
```

All three services reported:

```text
active
active
active
```

The dashboard was accessible at:

`https://192.168.10.50`

This confirmed that the monitoring platform remained operational following the network migration.

## Windows Server Integration

Windows Server 2025 was configured as the domain controller for:

`cyberlab.test`

Its hostname and address are:

- Hostname: WinServer-01
- IP Address: 192.168.30.10

The objective was to collect Windows Security events from the domain controller and investigate them through Wazuh.

## pfSense Firewall Configuration

Because Windows Server and Wazuh operate on separate networks, firewall exceptions were required.

Two rules were configured on the pfSense ADLAB interface.

| Source | Destination | Protocol | Port | Purpose |
|---|---|---|---|---|
| 192.168.30.10 | 192.168.10.50 | TCP | 1514 | Agent communication |
| 192.168.30.10 | 192.168.10.50 | TCP | 1515 | Agent enrollment |

These exceptions were placed above the general ADLAB-to-LAN block rule.

General access to the trusted LAN remained restricted.

### Connectivity Verification

On Windows Server, I executed:

```powershell
Test-NetConnection 192.168.10.50 -Port 1514
Test-NetConnection 192.168.10.50 -Port 1515
```

Both tests returned:

```text
TcpTestSucceeded : True
```

This verified that the approved Wazuh communication ports were reachable.

Additional segmentation tests confirmed that HTTPS access to the Wazuh dashboard on TCP 443 was blocked from ADLAB.

These results were captured during the network validation exercise. Firewall logs also recorded blocked attempts, including some historical TCP 1514 traffic, which reinforces the importance of checking firewall policy order and current connectivity rather than relying on historical log entries alone.

### Network Validation Evidence

![ADLAB Firewall Segmentation Test](../screenshots/ADLAB-Firewall-Segmentation-Test.png)

## Wazuh Agent Deployment

The Windows Server agent was deployed through the Wazuh dashboard.

The deployment configuration included:

| Setting | Value |
|---|---|
| Operating System | Windows Server 2025 |
| Agent Version | 4.14.3 |
| Agent Name | WinServer-01 |
| Manager Address | 192.168.10.50 |
| Agent Group | Default |

The Wazuh dashboard generated an installation command that configured the Windows agent to communicate with the monitoring server.

After installation, the agent appeared in Wazuh as:

**Active**

This confirmed that WinServer-01 had successfully enrolled and established communication with the Wazuh manager.

## Windows Security Auditing

Before conducting security investigations, I configured advanced auditing through Group Policy.

The Group Policy Object was named:

`CyberLab-DC-Security-Auditing`

It was linked to the Domain Controllers organizational unit.

The configuration enabled auditing for:

- Successful and failed logons
- Credential validation
- Kerberos authentication
- Account lockouts
- User account management
- Security group management
- Computer account management
- Directory Service Changes

The policies were applied using:

```powershell
gpupdate /force
```

Effective settings were verified using:

```powershell
auditpol /get /category:*
```

These settings provided the Windows Security events needed for centralized monitoring.

## Security Event Detection

Two controlled activities were used to validate the monitoring integration.

### 1. Active Directory Account Modification

A fictional domain user account was modified through Active Directory Users and Computers.

Windows Server recorded:

**Event ID 4738: A user account was changed.**

The event was located in Wazuh under:

**Threat Hunting > Events**

The corresponding Wazuh alert showed:

| Field | Result |
|---|---|
| Rule Description | User account changed |
| Rule Level | 8 |
| Agent | WinServer-01 |

This confirmed that Active Directory account changes were being collected and classified by Wazuh.

### 2. Failed Authentication Simulation

Two incorrect authentication attempts were generated against a fictional UGA-themed domain account.

The target account was:

`CYBERLAB\gstockton`

Windows recorded Event ID 4625 for the failed logons.

The events were subsequently identified in Wazuh.

| Field | Result |
|---|---|
| Windows Event ID | 4625 |
| Wazuh Rule ID | 60122 |
| Wazuh Rule Level | 5 |
| Target Account | gstockton |
| Domain | CYBERLAB |
| Source Address | ::1 |
| Detected Events | 2 |

The IPv6 loopback address indicated that the attempts originated locally from Windows Server.

### Detection Evidence

![Active Directory Failed Login Detection](../screenshots/AD-Failed-Login-Detection-Wazuh.png)

## Security Monitoring Workflow

The completed monitoring workflow followed six stages.

1. **Event Generation:** A controlled security activity occurs on Windows Server.
2. **Windows Auditing:** The operating system records the activity in its Security log.
3. **Agent Collection:** The Wazuh agent collects the relevant event.
4. **Network Transmission:** The event is transmitted across the approved pfSense firewall connection.
5. **Event Analysis:** The Wazuh manager processes and classifies the event.
6. **Investigation:** The event is examined through Wazuh Threat Hunting.

This workflow demonstrates how endpoint activity can be correlated with centralized security monitoring.

## Troubleshooting Experience

Several challenges were encountered during the integration.

### Network Migration

Ubuntu originally used VMware NAT rather than the pfSense-managed trusted LAN.

The VM was migrated to the appropriate LAN segment while preserving its existing installation.

### DHCP Configuration

A DHCP reservation was configured to maintain a consistent address for the Wazuh server.

### ARP Resolution

Windows 11 initially experienced connectivity problems after Ubuntu received its reserved address.

ARP tables and VMware network settings were examined to identify the issue.

After temporary testing, normal dynamic ARP communication was verified.

### Firewall Rule Ordering

Wazuh communication required specific firewall exceptions to appear above broader network block rules.

This reinforced the importance of understanding first-match firewall processing.

### Event Investigation

Windows Security events did not always appear immediately under the expected Wazuh filters.

Adjusting the Threat Hunting time range, agent selection, and event filters helped isolate the relevant security activity.

## Key Takeaways

This portion of the project strengthened my understanding of:

1. Centralized security monitoring.
2. Wazuh agent deployment and enrollment.
3. Windows Event Log collection.
4. Active Directory security auditing.
5. Firewall exceptions for SIEM communications.
6. Security event classification.
7. Authentication event investigation.
8. Troubleshooting network and monitoring integrations.

The most valuable outcome was demonstrating that a controlled security event generated on a Windows domain controller could be recorded, transmitted, analyzed, and investigated through Wazuh.

## Related Documentation

- [Network Architecture](network-architecture.md)
- [pfSense Configuration](pfsense-configuration.md)
- [Active Directory Implementation](active-directory.md)
- [Security Investigations](security-investigations.md)

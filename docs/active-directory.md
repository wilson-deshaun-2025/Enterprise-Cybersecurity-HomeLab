# Windows Server 2025 Active Directory Implementation

## Overview

One of the major objectives of my cybersecurity home lab was to gain practical experience deploying, configuring, and securing an Active Directory environment.

I installed Windows Server 2025 as a dedicated virtual machine and configured it as the first domain controller for a new Active Directory forest.

The environment was designed to support identity management, organizational administration, Group Policy, authentication monitoring, and controlled security investigations.

The domain controller operates within a dedicated network segment managed by pfSense.

## Windows Server Configuration

| Component | Configuration |
|---|---|
| Operating System | Windows Server 2025 |
| Hostname | WinServer-01 |
| Domain | cyberlab.test |
| NetBIOS Domain | CYBERLAB |
| IP Address | 192.168.30.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.30.1 |
| Preferred DNS | 192.168.30.10 |
| VMware Network | cyber-range-ad-lab |
| Forest Functional Level | Windows Server 2025 |
| Domain Functional Level | Windows Server 2025 |

The virtual machine was configured with 4 GB of RAM, two virtual CPUs, and a 60 GB virtual disk.

Its network adapter connects to the dedicated Active Directory lab segment rather than directly to VMware NAT.

This allows pfSense to enforce communication policies between the domain controller and other lab networks.

## Active Directory Domain Services Installation

Active Directory Domain Services (AD DS) was installed through Windows Server Manager.

The installation process included:

1. Installing the Active Directory Domain Services server role.
2. Promoting WinServer-01 to a domain controller.
3. Creating a new Active Directory forest.
4. Configuring the domain name as cyberlab.test.
5. Selecting Windows Server 2025 functional levels.
6. Installing Active Directory-integrated DNS.
7. Configuring the Directory Services Restore Mode password.
8. Completing the domain controller promotion.

Following promotion, the server restarted and successfully authenticated using the CYBERLAB domain.

## Domain and Forest Verification

After installation, I verified the environment using PowerShell.

### Domain Verification

```powershell
Get-ADDomain
```

The command confirmed:

- Domain: cyberlab.test
- NetBIOS Name: CYBERLAB
- Domain Mode: Windows2025Domain
- Domain Controller: WinServer-01

### Forest Verification

```powershell
Get-ADForest
```

The results confirmed:

- Forest: cyberlab.test
- Forest Mode: Windows2025Forest
- Global Catalog: WinServer-01
- Schema Master: WinServer-01
- Domain Naming Master: WinServer-01

These results verified that the Active Directory forest and domain were successfully established.

## Active Directory DNS

DNS plays a critical role in Active Directory because domain clients rely on DNS records to discover domain controllers and authentication services.

WinServer-01 was configured to host DNS for cyberlab.test.

Its preferred DNS server was configured as:

`192.168.30.10`

### DNS Verification

The following commands were executed:

```powershell
nslookup cyberlab.test
```

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.cyberlab.test 192.168.30.10
```

The domain successfully resolved to 192.168.30.10.

The LDAP service record identified WinServer-01 as the domain controller using TCP port 389.

External DNS resolution was also tested successfully.

## Active Directory Organizational Structure

I created Organizational Units (OUs) to organize different types of Active Directory objects.

The initial environment included:

- IT
- Security
- Employees
- Workstations
- Servers

These organizational units provide a foundation for managing users, computers, and security policies.

### Georgia Bulldogs-Themed User Environment

To make the lab more engaging, I created fictional Active Directory identities inspired by players on the University of Georgia's 2026 offensive football roster.

The accounts were organized into position-based organizational units beneath Employees.

This structure allowed me to practice user administration while maintaining a memorable lab environment.

### Offensive Position Groups

| Position Group | Example Domain Accounts |
|---|---|
| Quarterbacks | Gunner Stockton, Ryan Puglisi |
| Running Backs | Nate Frazier, Dwight Phillips Jr. |
| Wide Receivers | Talyn Taylor, London Humphreys |
| Tight Ends | Lawson Luckie, Elyiss Williams |
| Offensive Line | Earnest Greene III, Drew Bobo |

These accounts are fictional lab identities and do not represent actual accounts belonging to the athletes.

The domain accounts provide controlled identities for authentication testing, security auditing, and incident investigation.

## Active Directory Security Groups

Security groups were incorporated into the organizational structure to support identity and access management exercises.

The group design follows a role-based approach, organizing users according to their position groups.

This creates opportunities to practice:

- Group membership administration.
- Role-based access control.
- Least-privilege access.
- Security group auditing.
- Access-related Group Policy configuration.

Administrative privileges were not required for the standard test accounts.

## Group Policy Security Auditing

A major security objective was configuring Windows Server to generate useful authentication and account management events.

I created a dedicated Group Policy Object:

`CyberLab-DC-Security-Auditing`

The GPO was linked to the Domain Controllers OU.

This allowed security auditing settings to be applied specifically to the domain controller.

### Audit Policy Configuration

The following advanced audit policies were enabled.

| Audit Category | Policy | Configuration |
|---|---|---|
| Account Logon | Credential Validation | Success and Failure |
| Account Logon | Kerberos Authentication Service | Success and Failure |
| Account Logon | Kerberos Service Ticket Operations | Success and Failure |
| Logon/Logoff | Logon | Success and Failure |
| Logon/Logoff | Account Lockout | Success and Failure |
| Logon/Logoff | Special Logon | Success |
| Account Management | User Account Management | Success and Failure |
| Account Management | Security Group Management | Success and Failure |
| Account Management | Computer Account Management | Success and Failure |
| DS Access | Directory Service Changes | Success and Failure |

These settings provide visibility into authentication attempts and changes to domain identities.

### Applying Group Policy

After configuring the GPO, I executed:

```powershell
gpupdate /force
```

Both computer and user policies updated successfully.

### Verifying Audit Policies

I verified the effective security auditing settings using:

```powershell
auditpol /get /category:*
```

The results confirmed that the selected audit policies were active.

I also verified Directory Service Changes independently:

```powershell
auditpol /get /subcategory:"Directory Service Changes"
```

The result confirmed:

```text
Directory Service Changes    Success and Failure
```

## Windows Security Event Monitoring

The auditing configuration enables Windows Server to record security-relevant events.

Examples include:

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4720 | User account created |
| 4726 | User account deleted |
| 4728 | Member added to a security-enabled global group |
| 4738 | User account changed |
| 4740 | User account locked out |
| 4768 | Kerberos authentication ticket requested |
| 4771 | Kerberos pre-authentication failed |

These events are useful for identifying authentication failures, account modifications, and potentially suspicious activity.

## Security Event Validation

To verify the auditing configuration, I performed a controlled modification to a fictional domain user account.

Windows Server successfully generated:

**Event ID 4738: A user account was changed.**

The event was subsequently identified in Wazuh.

The Wazuh alert included:

| Field | Result |
|---|---|
| Description | User account changed |
| Rule Level | 8 |
| Monitored Endpoint | WinServer-01 |

This confirmed that Active Directory account changes could be recorded locally and investigated through centralized security monitoring.

A separate authentication simulation was also conducted using the gstockton domain account.

The investigation is documented in:

security-investigations.md

## Domain Controller Health Verification

After promoting WinServer-01, I verified its core services.

```powershell
Get-Service NTDS,DNS,Netlogon,DFSR
```

All four services reported a Running status.

I also confirmed that the following network shares were available:

```powershell
net share
```

The results included:

- SYSVOL
- NETLOGON

These shares support Group Policy distribution and domain logon functionality.

### Diagnostic Observations

Initial `dcdiag /q` testing identified historical DFS Replication and System event log warnings.

The system logs included an unexpected shutdown and a DCOM registration timeout.

Subsequent checks confirmed the presence of SYSVOL and NETLOGON shares and that the corresponding Active Directory services were running.

The diagnostic warnings were documented rather than treated as proof of a failed domain controller installation.

## Integration with Network Segmentation

The domain controller operates on the ADLAB network:

`192.168.30.0/24`

Its default gateway is:

`192.168.30.1`

pfSense restricts general communication between ADLAB and the trusted LAN.

Specific firewall exceptions allow WinServer-01 to communicate with the Wazuh server at:

`192.168.10.50`

Approved communication uses:

- TCP 1514 for Wazuh agent communication.
- TCP 1515 for Wazuh agent enrollment.

This demonstrates how centralized security monitoring can operate across segmented networks without unrestricted inter-network access.

## Lessons Learned

Implementing Active Directory provided hands-on experience with:

1. Windows Server administration.
2. Domain controller deployment.
3. Active Directory DNS.
4. Organizational Unit management.
5. Domain users and security groups.
6. Group Policy creation and application.
7. Advanced security auditing.
8. Windows Security Event analysis.
9. Network segmentation for identity infrastructure.
10. Centralized SIEM integration.

One of the most important lessons was understanding the relationship between Active Directory, DNS, Group Policy, and security event monitoring.

Rather than simply installing Active Directory, I configured and validated the services required to support identity administration and security investigation.

## Next Steps

The completed Active Directory environment provides a foundation for future exercises involving:

- Domain authentication.
- Group Policy enforcement.
- Account lockout investigations.
- Security group membership monitoring.
- Controlled Windows endpoint testing.
- Wazuh detection engineering.

The environment remains available for additional cybersecurity training and experiments.

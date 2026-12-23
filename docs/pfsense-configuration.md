# pfSense Firewall and Network Segmentation

## Overview

One of the primary objectives of this cybersecurity home lab was to build a segmented virtual network using pfSense.

Rather than connecting every virtual machine directly to VMware NAT, I configured pfSense as the central routing and firewall authority.

This allowed me to create separate security zones, control communication between them, and investigate network activity through firewall logs.

## Environment

| Component | Configuration |
|---|---|
| Firewall | pfSense CE 2.9.2 |
| Virtualization | VMware Workstation Pro |
| Virtual CPUs | 2 |
| RAM | 2 GB |
| Virtual Disk | 20 GB |
| Network Interfaces | 4 |

## Network Interface Configuration

pfSense was configured with four network interfaces.

| Interface | VMware Connection | Network | Gateway |
|---|---|---|---|
| WAN (em0) | VMware NAT | 192.168.195.0/24 | 192.168.195.2 |
| LAN (em1) | cyber-range-LAN | 192.168.10.0/24 | 192.168.10.1 |
| ISOLATED (em2) | cyber-range-isolated | 192.168.20.0/24 | 192.168.20.1 |
| ADLAB (em3) | cyber-range-ad-lab | 192.168.30.0/24 | 192.168.30.1 |

The WAN interface receives an IP address through VMware NAT.

The three internal interfaces use static addresses and provide connectivity for their respective virtual networks.

## DHCP Configuration

DHCP was configured for the trusted LAN and isolated testing network.

| Network | DHCP Range |
|---|---|
| LAN | 192.168.10.100 - 192.168.10.199 |
| ISOLATED | 192.168.20.100 - 192.168.20.199 |

A DHCP reservation was created for the Ubuntu/Wazuh server.

- Reserved IP: `192.168.10.50`
- MAC Address: `00:0c:29:5a:e8:27`
- Network: Trusted LAN

This ensured that the Wazuh server maintained a consistent address for monitoring and agent enrollment.

The Active Directory domain controller was configured separately with a static IP of `192.168.30.10`.

## Firewall Segmentation Strategy

The primary goal of the firewall configuration was to limit communication between security zones.

### ISOLATED Network

The isolated network was designed for controlled security testing using Kali Linux.

The firewall policy permits:

- DNS queries to pfSense.
- Outbound internet connectivity.

The policy restricts:

- General access to pfSense management services.
- Communication with the trusted LAN.
- Communication with the Active Directory network.

### ADLAB Network

The Active Directory network hosts Windows Server 2025.

The firewall configuration permits:

- Required DNS communication.
- Controlled outbound internet access.
- Approved Wazuh agent communication.

General access from ADLAB to the trusted LAN and isolated network is restricted.

Specific exceptions allow Windows Server to communicate with the Wazuh server at `192.168.10.50`.

| Source | Destination | Protocol | Port | Purpose |
|---|---|---|---|---|
| 192.168.30.10 | 192.168.10.50 | TCP | 1514 | Wazuh agent communication |
| 192.168.30.10 | 192.168.10.50 | TCP | 1515 | Wazuh agent enrollment |

These exceptions were placed above the general ADLAB-to-LAN block rule.

This is important because pfSense evaluates interface firewall rules from top to bottom.

## Network Segmentation Validation

After configuring the firewall, I tested communication from both Kali Linux and Windows Server.

### Kali Linux Testing

Kali Linux was connected to the isolated network.

Its configuration included:

- IPv4: `192.168.20.100`
- Default gateway: `192.168.20.1`

Testing confirmed:

1. Successful internet connectivity.
2. Successful DNS resolution through pfSense.
3. Unsuccessful HTTPS connectivity to the trusted Wazuh server.

The HTTPS test used:

```bash
curl -k -I --connect-timeout 5 https://192.168.10.50
```

The connection timed out, consistent with the intended isolation policy.

### Evidence

![Kali Network Isolation Test](../screenshots/Kali-Network-Isolation-Test.png)

## Active Directory Network Testing

Windows Server was used to validate communication between ADLAB and the trusted LAN.

The following PowerShell commands were executed:

```powershell
Test-NetConnection 192.168.10.50 -Port 1514
Test-NetConnection 192.168.10.50 -Port 1515
Test-NetConnection 192.168.10.50 -Port 443
Test-NetConnection 1.1.1.1 -Port 443
```

### Results

| Destination | Port | Result |
|---|---|---|
| Wazuh | TCP 1514 | Allowed |
| Wazuh | TCP 1515 | Allowed |
| Wazuh HTTPS | TCP 443 | Blocked |
| External internet | TCP 443 | Allowed |

These results demonstrate controlled communication between network segments.

### Evidence

![ADLAB Firewall Segmentation](../screenshots/ADLAB-Firewall-Segmentation-Test.png)

## Firewall Log Analysis

In addition to connectivity testing, I used pfSense firewall logs to investigate blocked traffic.

The relevant logs were accessed through:

**Status > System Logs > Firewall**

The logs identified blocked connections originating from the Active Directory network and targeting restricted services on the trusted LAN.

One example involved HTTPS communication from Windows Server to the Wazuh dashboard.

- Source: `192.168.30.10`
- Destination: `192.168.10.50`
- Destination Port: `443`
- Interface: ADLAB
- Action: Block

This provided additional evidence that pfSense was enforcing the configured network restrictions.

### Evidence

![pfSense Firewall Block Logs](../screenshots/pfSense-Firewall-Block-Logs.png)

## Troubleshooting Experience

Several networking challenges were encountered during implementation.

### Ubuntu Network Migration

Ubuntu/Wazuh was originally connected directly to VMware NAT.

I migrated the VM to the trusted LAN and configured pfSense as its default gateway.

After establishing connectivity, I created a DHCP reservation to maintain a consistent IP address.

### ARP Resolution

Windows 11 initially experienced difficulty communicating with Ubuntu after its IP address changed.

Troubleshooting included:

- Inspecting ARP tables.
- Checking network adapter assignments.
- Verifying VMware LAN segments.
- Testing temporary static neighbor entries.
- Confirming dynamic neighbor resolution afterward.

### WAN DHCP Lease Recovery

After suspending and resuming pfSense, its WAN DHCP lease occasionally became unavailable.

This prevented internal systems from reaching  Key Takeaways

This portion of the project strengthened my understanding of:

- Network segmentation.
- Stateful firewall policies.
- Rule ordering.
- DHCP and static addressing.
- Virtual networking.
- Routing and DNS troubleshooting.
- Firewall log analysis.
- Security control validation.

Most importantly, I learned that firewall configuration should be verified through actual network testing rather than assuming that saved rules are functioning correctly.

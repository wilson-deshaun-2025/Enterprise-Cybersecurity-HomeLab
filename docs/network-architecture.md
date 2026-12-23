# Cybersecurity Home Lab Network Architecture

## Network Topology

The environment is built using VMware Workstation Pro, with pfSense serving as the central firewall and router.

```mermaid
flowchart TB
    INTERNET["Internet"]
    NAT["VMware NAT<br/>192.168.195.0/24"]
    FW["pfSense CE 2.9.2<br/>Firewall / Router"]

    LAN["Trusted LAN<br/>192.168.10.0/24"]
    ISO["Isolated Network<br/>192.168.20.0/24"]
    AD["Active Directory Lab<br/>192.168.30.0/24"]

    WAZUH["Ubuntu 24.04 / Wazuh<br/>192.168.10.50"]
    WIN11["Windows 11<br/>192.168.10.100"]
    KALI["Kali Linux<br/>192.168.20.100"]
    SERVER["Windows Server 2025<br/>WinServer-01<br/>192.168.30.10"]

    INTERNET --> NAT
    NAT --> FW

    FW --> LAN
    FW --> ISO
    FW --> AD

    LAN --> WAZUH
    LAN --> WIN11
    ISO --> KALI
    AD --> SERVER

    SERVER -. "TCP 1514 / 1515 permitted" .-> WAZUH
```

## Network Segmentation

| Network | Subnet | Gateway | Purpose |
|---|---|---|---|
| WAN | 192.168.195.0/24 | VMware NAT | Internet connectivity |
| LAN | 192.168.10.0/24 | 192.168.10.1 | Trusted workstations and SIEM |
| ISOLATED | 192.168.20.0/24 | 192.168.20.1 | Controlled security testing |
| ADLAB | 192.168.30.0/24 | 192.168.30.1 | Active Directory infrastructure |

## Firewall Security Controls

pfSense manages routing and firewall enforcement between network segments.

The configured security controls include:

- Restricting unauthorized access from ISOLATED to LAN.
- Restricting unauthorized access from ADLAB to LAN.
- Allowing approved Wazuh communication on TCP ports 1514 and 1515.
- Restricting access to pfSense management services.
- Permitting controlled outbound internet access.

## Validation

Network segmentation was validated using:

- Kali Linux connectivity tests.
- Windows PowerShell `Test-NetConnection`.
- DNS resolution testing.
- pfSense firewall logs.

The collected evidence is available in the repository's `screenshots/` directory.

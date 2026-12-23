# Security Investigations and Incident Analysis

## Overview

This document details the security investigations conducted within my enterprise cybersecurity home lab.

The objective was to demonstrate how security events generated within an Active Directory environment can be detected, collected, analyzed, and investigated using Wazuh SIEM.

All activities were performed in a controlled virtual environment using fictional test accounts.

The primary investigation focused on failed authentication attempts against a domain user account.

A separate account modification exercise was also conducted to verify Active Directory auditing and Wazuh event collection.

---

## Investigation 1: Active Directory Failed Authentication

### Scenario

A fictional organization using the `cyberlab.test` Active Directory domain experienced two unsuccessful authentication attempts against a domain account.

The targeted account was:

`CYBERLAB\gstockton`

The account was created as part of a Georgia Bulldogs-themed organizational structure within Active Directory.

The purpose of the simulation was to determine whether Windows Server would record the failed authentication attempts and whether Wazuh could identify the corresponding security events.

### Investigation Objectives

The objectives were to:

1. Generate controlled failed authentication attempts.
2. Confirm Windows Security auditing recorded the activity.
3. Locate corresponding alerts in Wazuh.
4. Identify the affected account and originating system.
5. Review the detection rule and severity.
6. Document the investigation findings.

---

## Environment

| Component | Configuration |
|---|---|
| Domain | cyberlab.test |
| Domain Controller | WinServer-01 |
| Operating System | Windows Server 2025 |
| Domain Controller IP | 192.168.30.10 |
| SIEM | Wazuh 4.14.3 |
| Wazuh Server IP | 192.168.10.50 |
| Firewall | pfSense CE 2.9.2 |
| Target Account | gstockton |

Windows Server operated within the ADLAB network.

Wazuh operated within the trusted LAN.

The two systems communicated through narrowly scoped pfSense firewall exceptions.

---

## Simulation Methodology

The exercise was conducted directly on WinServer-01.

Two unsuccessful authentication attempts were generated using the Windows `runas` command.

```powershell
runas /user:CYBERLAB\gstockton cmd
```

An incorrect password was intentionally entered for each attempt.

Both authentication attempts were rejected.

The exercise was limited to two attempts to avoid unnecessary account lockouts or disruption to the lab environment.

No unauthorized systems or external accounts were targeted.

---

## Windows Security Event Analysis

Following the simulation, Windows Security logs were examined through PowerShell.

The following command was used:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4625,4771,4776
    StartTime=(Get-Date).AddMinutes(-15)
} | Select-Object TimeCreated,Id,Message
```

The investigation focused on Windows Event ID 4625.

### Event ID 4625

**Description:** An account failed to log on.

This event indicates that Windows rejected a logon attempt.

Useful investigation fields include:

- Target username
- Account domain
- Logon type
- Authentication package
- Source workstation
- Source network address
- Failure reason
- Event timestamp

These details help analysts determine which account was targeted, how authentication was attempted, and where the activity originated.

---

## Wazuh Detection

The corresponding events were identified in the Wazuh dashboard under:

**Threat Hunting > Events**

The investigation used filters for:

- Wazuh agent
- Windows Event ID
- Target domain
- Target username

### Investigation Filters

| Field | Value |
|---|---|
| agent.name | WinServer-01 |
| data.win.system.eventID | 4625 |
| data.win.eventdata.targetDomainName | CYBERLAB |
| data.win.eventdata.targetUserName | gstockton |

These filters isolated both failed authentication events.

### Detection Results

| Field | Observed Value |
|---|---|
| Windows Event ID | 4625 |
| Wazuh Rule ID | 60122 |
| Wazuh Rule Level | 5 |
| Target Account | gstockton |
| Account Domain | CYBERLAB |
| Source Address | ::1 |
| Source Workstation | WINSERVER-01 |
| Number of Events | 2 |

Both events were successfully identified in Wazuh.

### Investigation Evidence

![Wazuh Failed Authentication Detection](../screenshots/AD-Failed-Login-Detection-Wazuh.png)

---

## Source Analysis

The source address recorded during the investigation was:

`::1`

This is the IPv6 loopback address.

The source workstation was:

`WINSERVER-01`

Together, these details were consistent with the authentication attempts originating locally on the domain controller.

The activity was not evidence of an external attacker accessing the environment.

Instead, it represented a controlled simulation conducted to validate security monitoring capabilities.

---

## Detection Rule Analysis

Wazuh identified the activity using:

**Rule ID:** `60122`

**Rule Level:** `5`

The rule classified the activity as a Windows logon failure.

The successful detection demonstrated that Wazuh could identify and categorize failed authentication attempts generated within the Active Directory environment.

### Analyst Interpretation

Two failed authentication attempts against a single account do not independently establish that a brute-force attack occurred.

In a real enterprise environment, an analyst would investigate additional context, including:

- The number of failed attempts.
- The frequency of authentication failures.
- Whether multiple accounts were targeted.
- The originating IP address and workstation.
- Whether successful authentication followed the failures.
- Whether the account subsequently became locked.
- Whether the activity matched expected user behavior.

In this lab, the failures were authorized and intentionally generated.

---

## Investigation Findings

The investigation established that:

1. Windows Server successfully recorded failed authentication attempts.
2. The Wazuh agent transmitted the relevant security telemetry.
3. Wazuh generated alerts associated with Windows Event ID 4625.
4. The affected account was identifiable.
5. The source workstation and address were visible.
6. The activity was consistent with the controlled simulation.

### Investigation Conclusion

**Classification:** Authorized Security Simulation

**Observed Activity:** Two failed authentication attempts.

**Affected Account:** `CYBERLAB\gstockton`

**Impact:** No confirmed compromise or unauthorized access.

**Outcome:** Security monitoring and alert generation successfully validated.

No containment or remediation was required because the activity was deliberately generated within an authorized lab environment.

---

## Investigation 2: Active Directory Account Modification

### Scenario

A second exercise was conducted to verify that Active Directory account management activity could be detected through Windows Security auditing and Wazuh.

A controlled modification was made to a fictional domain user account through Active Directory Users and Computers.

### Windows Event

The modification generated:

**Event ID 4738: A user account was changed.**

The event was verified locally using:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4738
    StartTime=(Get-Date).AddMinutes(-15)
} | Select-Object TimeCreated,Id,Message
```

Windows Server successfully recorded the modification.

### Wazuh Detection

The event was subsequently identified in Wazuh Threat Hunting.

| Field | Result |
|---|---|
| Windows Event ID | 4738 |
| Rule Description | User account changed |
| Rule Level | 8 |
| Monitored Endpoint | WinServer-01 |

This confirmed that Windows account management events could be collected and classified through the centralized monitoring environment.

### Investigation Conclusion

**Classification:** Authorized Account Modification

**Observed Activity:** Domain user account updated.

**Outcome:** Successful Windows auditing and Wazuh detection.

---

## Security Monitoring Workflow

Both investigations demonstrated the following workflow:

1. **Generate:** A controlled security event occurs.
2. **Record:** Windows Security auditing records the activity.
3. **Collect:** The Wazuh agent collects the event.
4. **Transmit:** Communication occurs through authorized pfSense firewall exceptions.
5. **Analyze:** Wazuh evaluates and classifies the event.
6. **Investigate:** The event is reviewed through Threat Hunting.
7. **Document:** Findings are recorded with supporting evidence.

This workflow reflects several responsibilities associated with security operations and incident investigation.

---

## Lessons Learned

These exercises strengthened my understanding of several cybersecurity concepts.

### Windows Authentication Monitoring

I gained practical experience identifying failed authentication attempts and interpreting Windows Security Event IDs.

### Active Directory Security Auditing

I learned how Group Policy auditing configurations influence which security events Windows records.

### SIEM Investigation

I practiced filtering Wazuh alerts using event IDs, usernames, domains, agents, and source information.

### Event Context

I learned that detecting an authentication failure does not automatically mean an account has been compromised.

Security events must be interpreted using the surrounding context.

### Network Security Integration

The investigations demonstrated how an endpoint on one network segment could securely communicate with a SIEM on another network through controlled firewall exceptions.

---

## Final Takeaways

The primary accomplishment of these investigations was validating an end-to-end security monitoring process.

I successfully generated Windows security events, verified their collection, identified corresponding Wazuh alerts, and documented the findings.

These exercises provided practical experience with:

- Windows Security Event analysis.
- Active Directory authentication monitoring.
- SIEM alert investigation.
- Event filtering and correlation.
- Source identification.
- Security incident documentation.
- Defensive security workflows.

The environment remains available for future controlled security investigations and detection engineering exercises.

---

## Related Documentation

- [Project README](../README.md)
- [Active Directory Implementation](active-directory.md)
- [Wazuh Integration](wazuh-integration.md)
- [pfSense Configuration](pfsense-configuration.md)
- [Network Architecture](network-architecture.md)

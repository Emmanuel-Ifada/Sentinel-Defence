# Sentinel Defence

### Integrated Cyber Defence & Security Assurance

**Network Security | Firewall Administration | Security Monitoring | Vulnerability Management | Governance, Risk & Compliance**

---

## Project Overview

Sentinel Defence is an independent cybersecurity portfolio project built around a fictional military defence organisation.

The project focuses on securing a simulated enterprise network through firewall administration, network segmentation, security monitoring, endpoint security assessment, vulnerability management and Governance, Risk & Compliance (GRC).

I developed a virtualised security environment using pfSense and Wazuh to demonstrate how network infrastructure can be protected, monitored and assessed through practical security controls.

The project combines hands-on technical implementation with a structured security assurance approach, supported by risk assessment, framework mapping and remediation tracking.

## Network Architecture

The virtual network is divided into four separate segments to support network isolation, controlled communication and centralised security monitoring.

![Sentinel Defence Network Architecture](diagrams/Sentinel_Defence_Network_Architecture.png)

| Network Segment | Subnet | Gateway | Purpose |
|---|---|---|---|
| Corporate LAN | 192.168.10.0/24 | 192.168.10.1 | Internal user network |
| DMZ | 192.168.20.0/24 | 192.168.20.1 | Demilitarised network |
| Security TEST | 192.168.30.0/24 | 192.168.30.1 | Testing and untrusted network |
| MONITOR | 192.168.40.0/24 | 192.168.40.1 | Centralised security monitoring |

**Network Architecture Components**

| Component | Technology | Function |
|---|---|---|
| Firewall | pfSense | Network segmentation, traffic filtering and access control |
| SIEM Platform | Wazuh 4.14.11 | Security monitoring, log analysis and endpoint assessment |
| Endpoint | Windows 11 | Internal workstation and security assessment target |
| Virtualisation | VMware Workstation Pro | Hosts the virtual network infrastructure |
| Network Testing | Nmap | Network discovery and security testing |

## Technologies & Tools

- pfSense Firewall
- Wazuh SIEM
- Windows 11
- VMware Workstation Pro
- Nmap
- CIS Security Configuration Assessment
- NIST Cybersecurity Framework (CSF) 2.0
- NIST SP 800-53 Revision 5

## Security Implementation

### Firewall Administration & Network Segmentation

- Configured pfSense with separate Corporate LAN, DMZ, Security TEST and MONITOR network interfaces.
- Implemented firewall rules to control communication between network segments.
- Applied segmentation controls to restrict unauthorised traffic.
- Conducted connectivity testing to evaluate firewall enforcement.
- Verified blocked LAN-to-DMZ ICMP traffic through pfSense firewall logs.

### SIEM Deployment & Endpoint Monitoring

- Deployed Wazuh Manager, Indexer and Dashboard.
- Upgraded the Wazuh platform to version 4.14.11.
- Enrolled a Windows 11 endpoint using the Wazuh agent.
- Upgraded the Windows endpoint agent to version 4.14.11.
- Verified successful agent connectivity and active status.
- Used Wazuh to review endpoint security information and vulnerability findings.

### Firewall Log Integration

- Configured pfSense to forward firewall logs to Wazuh using syslog over UDP port 514.
- Verified receipt of firewall log records within the Wazuh environment.
- Examined filterlog records through Wazuh archives and Discover.
- Reviewed collected firewall events to support security monitoring and investigation.

### Endpoint Security Configuration Assessment

- Integrated the Windows 11 endpoint with Wazuh.
- Conducted a CIS Windows 11 Enterprise security configuration assessment.
- Identified an account lockout reset interval configuration issue.
- Corrected the setting from 10 minutes to 15 minutes.
- Re-ran the security assessment and verified that the previously failing check passed.

### Vulnerability Management

- Reviewed endpoint vulnerability findings through Wazuh.
- Upgraded the Wazuh platform and endpoint agent.
- Refreshed the vulnerability inventory following the upgrades.
- Observed that a previously identified Wazuh agent vulnerability no longer appeared in the refreshed inventory.
- Identified three outstanding High-severity vulnerability findings requiring further investigation and remediation.

## Governance, Risk & Compliance

A supporting GRC assessment register was developed to document the lab's assets, identified risks, framework references and remediation activities.

The assessment uses the following frameworks as references:

- NIST Cybersecurity Framework (CSF) 2.0
- NIST SP 800-53 Revision 5
### GRC Assessment Register
[Download the Sentinel Defence GRC Assessment Register](grc/Sentinel_Defence_GRC_Assessment_Register.xlsx)

**Risk Register**

| Risk ID | Risk Description |
|---|---|
| SD-RSK-001 | Weak account lockout configuration |
| SD-RSK-002 | Network segmentation rule failure |
| SD-RSK-003 | Incomplete security event visibility |
| SD-RSK-004 | Known vulnerability exposure |

The GRC register includes an asset register, risk assessment, framework mapping, remediation tracker and risk matrix.

## Evidence

The following folders contain screenshots documenting the project's firewall configuration, endpoint monitoring, security assessment, and vulnerability management activities.

- [pfSense Firewall and Network Segmentation](evidence/pfSense/)
- [Wazuh Endpoint and Firewall Monitoring](evidence/Wazuh/)
- [Windows Security Configuration Assessment](evidence/Windows/)
- [Vulnerability Management](evidence/vulnerability-management/)

## Security Testing & Results

| Test Area | Testing Activity | Result |
|---|---|---|
| Network segmentation | Tested LAN-to-DMZ ICMP communication | Traffic was blocked by firewall controls |
| Firewall logging | Examined pfSense firewall logs | Blocked traffic was recorded |
| Syslog integration | Forwarded pfSense logs to Wazuh | Filterlog records were received and searchable |
| Endpoint monitoring | Checked Windows 11 Wazuh agent connectivity | Agent confirmed Active |
| CIS configuration assessment | Reassessed account lockout configuration | Previously failing check passed after remediation |
| Vulnerability management | Reviewed refreshed endpoint vulnerability inventory | Three outstanding High-severity findings remain under investigation |

## Key Findings

- Network segmentation controls were implemented and tested across the virtual environment.
- pfSense firewall logs were successfully forwarded to the Wazuh monitoring environment.
- Windows endpoint security configuration was assessed against a CIS benchmark.
- An account lockout configuration issue was corrected and the subsequent assessment passed.
- Wazuh platform and endpoint agent upgrades were completed.
- A previously identified agent vulnerability no longer appeared in the refreshed inventory.
- Three High-severity vulnerability findings remain outstanding.
- Security event correlation and overall alert coverage require further validation.

## Limitations & Future Improvements

This project was conducted in a controlled virtual lab environment using a fictional military organisation. It does not represent a production military network, formal security audit or certified compliance assessment.

Future improvements include:

- Further validation of security event correlation and alert coverage.
- Investigation and remediation of outstanding vulnerability findings.
- Expansion of security monitoring and detection capabilities.
- Additional network security testing.
- Continued development of GRC assessment and remediation documentation.

## Project Environment

| Attribute | Details |
|---|---|
| Project Name | Sentinel Defence |
| Project Type | Independent Cybersecurity Portfolio Project |
| Environment | Virtualised Enterprise Network |
| Firewall | pfSense |
| SIEM | Wazuh 4.14.11 |
| Endpoint | Windows 11 |
| Virtualisation | VMware Workstation Pro |
| Framework References | NIST CSF 2.0 and NIST SP 800-53 Revision 5 |
| Security Focus | Network Security, SIEM, Vulnerability Management and GRC |

---

**Sentinel Defence**

*Securing the Network. Strengthening Security Assurance.*

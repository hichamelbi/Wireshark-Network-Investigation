
# Wireshark Network Traffic Investigation

![Wireshark](https://img.shields.io/badge/Wireshark-Network%20Analysis-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Digital%20Forensics-2E8B57?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

## 1. Project Overview

This project demonstrates a practical cybersecurity investigation using Wireshark to analyze suspicious network traffic, identify potential malicious activity, and extract indicators of compromise (IOCs).

The investigation is based on a publicly available PCAP training dataset and follows a structured network forensic analysis methodology.

## 2. Incident Scenario

The IT security department of a fictional organization has detected unusual network activity originating from an internal workstation.

The workstation is suspected of communicating with malicious external destinations following a software download from an untrusted website.

As a cybersecurity analyst, my responsibility is to investigate the captured network traffic, identify the affected system, determine the nature of the suspicious activity, and provide appropriate security recommendations.

## 3. Investigation Objectives

- Identify the affected workstation.
- Analyze network protocols and communication patterns.
- Investigate suspicious DNS queries.
- Analyze HTTP and TCP traffic.
- Identify potentially malicious domains and IP addresses.
- Extract indicators of compromise (IOCs).
- Reconstruct the incident timeline.
- Provide remediation and prevention recommendations.

## 4. Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Wireshark | Network packet analysis |
| CyberChef | Data decoding and analysis |
| VirusTotal | Threat intelligence and IOC verification |
| MITRE ATT&CK | Mapping adversary techniques |
| GitHub | Technical documentation |

## 5. Investigation Methodology

1. Initial PCAP analysis
2. Protocol hierarchy analysis
3. Network endpoint identification
4. Affected workstation identification
5. DNS traffic investigation
6. HTTP and TCP traffic analysis
7. Indicators of compromise extraction
8. Incident timeline reconstruction
9. Security recommendations

### Network Traffic Analysis

The investigation focuses on suspicious network activity originating from a Windows workstation following a software download from an untrusted website.

The analysis covers:

- Identification of the affected workstation.
- Analysis of DNS, HTTP and TCP traffic.
- Identification of suspicious external connections.
- Detection of potentially malicious file transfers.

### Wireshark Filters

| Filter | Purpose |
| --- | --- |
| `dns` | Analyze DNS queries |
| `http.request` | Identify HTTP requests |
| `tcp` | Analyze TCP communication |
| `dhcp` | Identify network devices |
| `kerberos` | Investigate authentication activity |
| `tls.handshake.type == 1` | Identify TLS connections |

### Key Findings

- Communication with a suspicious website impersonating legitimate software.
- Download of a suspicious PowerShell script.
- File transfers associated with remote-access software.
- Outbound connections consistent with potential Command and Control (C2) activity.

## 7. Indicators of Compromise (IOCs)

| Indicator | Description |
| --- | --- |
| Suspicious domain | Fake software distribution website |
| External IP addresses | Potential malicious infrastructure |
| PowerShell script | Suspicious file download |
| Remote-access software | Potential unauthorized remote access |
| Outbound traffic | Suspected C2 communication |

Sensitive network and system identifiers have been omitted from this public report.

## 8. Incident Timeline

| Phase | Activity |
| --- | --- |
| Initial Access | Access to a fake software website |
| Payload Delivery | Suspicious file download |
| Potential Compromise | Remote-access-related activity |
| Command and Control | Suspicious outbound communication |

## 9. Security Recommendations

- Isolate the affected workstation.
- Block confirmed malicious domains and external connections.
- Investigate suspicious PowerShell activity.
- Perform a full endpoint security scan.
- Implement DNS filtering and endpoint protection.
- Monitor network traffic using SIEM solutions.
- Restrict unauthorized software downloads.
- Conduct regular cybersecurity awareness training.

## 10. Conclusion

The case demonstrates how network traffic analysis can help identify suspicious communication, potential malware infections and indicators of compromise.

Wireshark provides valuable visibility into network activity and supports cybersecurity investigations, threat detection and incident response.

## 11. Skills Covered

- Network Traffic Analysis
- Network Security
- Digital Forensics
- Threat Detection
- Malware Traffic Analysis
- IOC Identification
- Incident Response
- Technical Documentation

## 12. References

- [Malware Traffic Analysis - Investigation Case](https://www.malware-traffic-analysis.net/2025/01/22/index.html)
- [Wireshark Documentation](https://www.wireshark.org/docs/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)

## Disclaimer

This project is intended for educational and professional development purposes. Findings are based on published training case analyses and are pending independent verification against the original PCAP.

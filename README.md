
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


## 6. DNS Traffic Investigation

<img width="1440" height="900" alt="Screenshot 3" src="https://github.com/user-attachments/assets/05ea271b-eb87-4775-a47c-e72b36875114" />

**Display filter:** `dns.qry.name contains "auth"`

The DNS investigation identified eight relevant packets associated with suspicious software-related domain requests.

Two potentially malicious domains were identified:

- `google-authenticator.burleson-appliance[.]net`
- `authenticatoor[.]org`

The domain names suggest software impersonation and potential typosquatting techniques.

**Display filter:** `http.request`

The investigation identified 655 matching packets, representing 1.7% of the total captured traffic.

<img width="1440" height="900" alt="Screenshot 4" src="https://github.com/user-attachments/assets/535969bf-6d0d-4eb0-b204-c6b4aa30efe0" />

- Suspicious HTTP GET request for a PowerShell script (`29842.ps1`).
- Requests for TeamViewer-related files.
- Repeated outbound HTTP requests suggesting potential Command and Control (C2) communication.
- Suspicious communication over TCP port 80.

These findings indicate potential malware delivery and unauthorized remote-access activity.

**Display filter:** `frame.number == 5071`

<img width="1440" height="900" alt="Screenshot 5" src="https://github.com/user-attachments/assets/86ed126e-abf7-4383-a848-de908f83902e" />

The HTTP response analysis confirmed the successful delivery of a suspicious PowerShell script.

| Property | Finding |
| --- | --- |
| Filename | 29842.ps1 |
| HTTP Status | 200 OK |
| File Size | 1,512 bytes |
| Request Frame | 5063 |
| Response Frame | 5071 |
| Content | Potentially obfuscated script |

### Command and Control (C2) Investigation

<img width="1440" height="900" alt="Screenshot 6" src="https://github.com/user-attachments/assets/1c5aead8-084a-405f-be56-5a143cc22fe4" />

**Display filter:** `http.request.uri == "/1517096937"`

The investigation identified 1,168 matching packets, representing 3.0% of the total captured traffic.

**Key Findings:**

- Repeated HTTP GET requests to the same external server.
- Regular communication intervals of approximately 5.2 seconds.
- HTTP responses containing both 404 Not Found and 200 OK status codes.
- Communication patterns consistent with potential C2 beaconing.


### Key Findings

- Analyzed a network capture containing 39,427 packets.
- Identified 1,532 DNS packets and suspicious domain requests.
- Confirmed the successful transfer of a suspicious PowerShell script (1,512 bytes).
- Identified HTTP requests for TeamViewer-related files.
- Identified 1,168 packets associated with suspected C2 communication.
- Observed repeated HTTP requests at intervals of approximately 5.2 seconds.

## 7. Indicators of Compromise (IOCs)

| Indicator Type | Finding |
| --- | --- |
| Suspicious Domain | authenticatoor[.]org |
| Suspicious Domain | google-authenticator.burleson-appliance[.]net |
| External IP Addresses | Redacted |
| Suspicious File | 29842.ps1 |
| Remote Access Tool | TeamViewer-related file requests |
| Communication Pattern | Periodic HTTP GET requests |
| Suspected C2 Activity | Approximately 5.2-second intervals |

## 8. Incident Timeline

The following timeline is based on relative timestamps from the packet capture.

| Time | Observed Activity |
| --- | --- |
| 38.19s | DNS request for suspicious software-related domain |
| 38.86s | DNS request for authenticatoor[.]org |
| 60.29s | Suspicious HTTP file request |
| 62.14s | PowerShell script requested |
| 62.30s | Successful file transfer confirmed (200 OK) |
| 62.36s | Repeated HTTP communication begins |
| 124.74s | HTTP request followed by a successful response |
| 124.99s | Request for TeamViewer-related file |

## 9. Security Recommendations

### Immediate Response

- Isolate the affected workstation.
- Block confirmed malicious domains and external connections.
- Preserve forensic evidence.
- Investigate suspicious PowerShell execution.
- Perform a full endpoint security scan.

### Preventive Measures

- Implement DNS filtering and endpoint protection.
- Monitor suspicious network activity using SIEM solutions.
- Restrict unauthorized software and remote-access tools.
- Implement application allowlisting.
- Conduct regular cybersecurity awareness training.

## 10. Conclusion

The investigation identified suspicious DNS activity, confirmed the delivery of a suspicious PowerShell script, and revealed communication patterns consistent with potential Command and Control (C2) activity.

The combination of these findings indicates a likely malware-related incident.

Wireshark was used to examine network traffic, identify indicators of compromise, reconstruct the incident timeline and develop appropriate security recommendations.

Additional endpoint evidence would be required to confirm script execution, persistence and unauthorized remote access.

**Recommended Incident Severity:** High

## 11. Skills Demonstrated

- Network Traffic Analysis
- Network Security
- Digital Forensics
- DNS and HTTP Analysis
- Wireshark Display Filtering
- Malware Traffic Analysis
- IOC Identification
- C2 Beaconing Detection
- Incident Investigation
- Incident Timeline Reconstruction
- Security Risk Assessment
- Technical Documentation

## 12. References

- [Malware Traffic Analysis - Investigation Case](https://www.malware-traffic-analysis.net/2025/01/22/index.html)
- [Wireshark Documentation](https://www.wireshark.org/docs/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)

## Disclaimer

This project is intended for educational and professional development purposes. Findings are based on published training case analyses and are pending independent verification against the original PCAP.

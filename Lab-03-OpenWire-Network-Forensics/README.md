# Lab 03 – OpenWire Network Forensics

## Lab Overview
This hands-on digital forensics lab focuses on network traffic analysis, suspicious network activity, communication protocols, and vulnerability identification using Wireshark.

The investigation involved analyzing a packet capture (PCAP) file to identify compromised systems, command-and-control (C2) servers, and a vulnerability associated with Apache ActiveMQ.

## Lab Objectives
- Analyze captured network traffic.
- Identify suspicious IP addresses and network connections.
- Examine TCP communication and network ports.
- Identify application-layer protocols.
- Investigate suspicious executable activity.
- Research known security vulnerabilities.
- Document technical findings.

## Tools and Technologies
| Tool | Purpose |
|---|---|
| Wireshark | Network traffic analysis |
| CyberDefenders | Digital forensics lab environment |
| NIST NVD | Vulnerability research |
| TCP/IP | Network communication analysis |
| Apache ActiveMQ | Message-oriented middleware |
| OpenWire | Network protocol analysis |

## Investigation Findings
| Indicator | Finding |
|---|---|
| Victim IP Address | 134.209.197.3 |
| Primary C2 Server | 146.190.21.92 |
| Secondary C2 Server | 128.199.52.72 |
| Network Port | 61616 |
| Application | Apache ActiveMQ |
| Protocol | OpenWire |
| Suspicious Executable | docker |
| Java Class | java.lang.ProcessBuilder |
| Java Method | start |
| Vulnerability | CVE-2023-46604 |
| Vulnerable Method | BaseDataStreamMarshaller.createThrowable |

## Investigation Process

### 1. Network Traffic Analysis
Examined the PCAP file using Wireshark to identify network connections and suspicious communication patterns.

### 2. IP Address Identification
Identified the victim system and suspicious external servers by examining source and destination IP addresses.

### 3. Network Port and Protocol Analysis
Investigated TCP port 61616 and identified its association with Apache ActiveMQ and the OpenWire protocol.

### 4. Suspicious Activity Analysis
Examined captured network data to identify suspicious executable activity and Java-related components.

### 5. Vulnerability Research
Researched CVE-2023-46604 using publicly available vulnerability documentation.

This vulnerability affects Apache ActiveMQ and can allow remote code execution on vulnerable systems.

## Skills Demonstrated
- Network troubleshooting and diagnostics
- TCP/IP and network protocol analysis
- Network port and service identification
- Wireshark packet analysis
- Application vulnerability assessment
- Security incident investigation
- Technical research and documentation
- Analytical problem-solving

## Screenshots
Investigation screenshots are available in the screenshots directory.

## References
- https://www.wireshark.org/
- https://cyberdefenders.org/
- https://nvd.nist.gov/vuln/detail/CVE-2023-46604

## Conclusion
This lab strengthened my practical understanding of network communication, packet analysis, application vulnerabilities, and technical investigation.
The skills developed through this lab are applicable to IT Support, Technical Support, Network Support, and Cybersecurity Operations roles.

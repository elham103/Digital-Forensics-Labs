# Lab 02 – OpenWire Network Forensics

## Lab Overview
This hands-on digital forensics lab focuses on network traffic analysis, suspicious network activity, communication protocols, and vulnerability identification using Wireshark.
The investigation involved analyzing a packet capture (PCAP) file to identify compromised systems, command-and-control (C2) servers, suspicious network connections, and a vulnerability associated with Apache ActiveMQ.

## Lab Objectives
- Analyze captured network traffic using Wireshark.
- Identify suspicious IP addresses and network connections.
- Examine TCP communication and network ports.
- Identify application-layer protocols.
- Investigate suspicious executable activity.
- Research known security vulnerabilities.
- Develop network diagnostic and troubleshooting skills.
- Document technical findings.

## Tools and Technologies
| Tool / Technology | Purpose |
|---|---|
| Wireshark | Network traffic and packet analysis |
| CyberDefenders | Digital forensics lab environment |
| NIST NVD | Vulnerability research |
| TCP/IP | Network communication analysis |
| HTTP | Application-layer traffic analysis |
| Apache ActiveMQ | Message-oriented middleware |
| OpenWire | Network protocol analysis |
| XML | Analysis of suspicious application data |

## Investigation Findings
| Indicator | Finding |
|---|---|
| Victim IP Address | 134.209.197.3 |
| Primary C2 Server | 146.190.21.92 |
| Secondary C2 Server | 128.199.52.72 |
| Network Port | TCP 61616 |
| Application | Apache ActiveMQ |
| Protocol | OpenWire |
| Suspicious Executable | docker |
| Java Class | java.lang.ProcessBuilder |
| Java Method | start |
| Vulnerability | CVE-2023-46604 |
| Vulnerable Method | BaseDataStreamMarshaller.createThrowable |

## Investigation Process and Screenshots

### 1. Wireshark PCAP Overview
Opened the provided PCAP file in Wireshark to examine captured network traffic, communication protocols, source and destination IP addresses, and packet information.
![Wireshark PCAP Overview](screenshots/01-Wireshark-PCAP-Overview.png)
*Figure 1: Initial examination of captured network traffic using Wireshark.*

---

### 2. IPv4 Endpoint Identification
Examined IPv4 endpoints to identify systems involved in network communication and investigate potentially suspicious IP addresses.
![IPv4 Endpoints](screenshots/02-IPv4-Endpoints.png)
*Figure 2: Identification of IPv4 endpoints using Wireshark statistics.*

---

### 3. IPv4 Network Conversation Analysis
Analyzed IPv4 conversations to examine communication between systems, packet exchanges, and network traffic patterns.
![IPv4 Conversations](screenshots/03-IPv4-Conversations.png)
*Figure 3: Analysis of network conversations between IPv4 endpoints.*

---

### 4. HTTP Command-and-Control Traffic Analysis
Investigated HTTP traffic to identify suspicious external communication associated with potential command-and-control activity.
![HTTP C2 Traffic Analysis](screenshots/04-HTTP-C2-Traffic-Analysis.png)
*Figure 4: Examination of suspicious HTTP communication.*

---

### 5. TCP Stream and Malicious XML Analysis
Examined TCP stream data to investigate suspicious XML content and its relationship to the Apache ActiveMQ vulnerability.
![TCP Stream Malicious XML](screenshots/05-TCP-Stream-Malicious-XML.png)
*Figure 5: Examination of suspicious XML content within a TCP stream.*

---

### 6. Exploited Network Service and Port Identification
Investigated TCP port 61616 and identified its association with Apache ActiveMQ and the OpenWire communication protocol.
![Exploited Service Port](screenshots/06-Exploited-Service-Port.png)
*Figure 6: Identification of the network service and associated TCP port.*

---

### 7. Secondary C2 Server Investigation
Examined additional network connections to investigate communication associated with a secondary command-and-control server.
![Secondary C2 Investigation](screenshots/07-Second-C2-Investigation.png)
*Figure 7: Investigation of secondary command-and-control communication.*

---

### 8. Reverse Shell Executable Identification
Examined captured network data to identify a suspicious executable associated with reverse shell activity.
![Reverse Shell Executable](screenshots/08-Reverse-Shell-Executable.png)
*Figure 8: Identification of suspicious executable activity during network traffic analysis.*

---

### 9. CVE-2023-46604 Vulnerability Research
Researched CVE-2023-46604 using the National Vulnerability Database (NVD).
This vulnerability affects Apache ActiveMQ and may allow remote code execution on vulnerable systems.
![CVE-2023-46604](screenshots/09-CVE-2023-46604.png)
*Figure 9: Vulnerability research using the NIST National Vulnerability Database.*

---

### 10. Vulnerable Java Method Identification
Investigated the Java components associated with the Apache ActiveMQ vulnerability, including the vulnerable BaseDataStreamMarshaller.createThrowable method.
![Vulnerable Java Method](screenshots/10-Vulnerable-Java-Method.png)
*Figure 10: Identification of the Java method associated with CVE-2023-46604.*

---

## Skills Demonstrated

### IT Support and Technical Support Skills
- Network troubleshooting and diagnostics
- TCP/IP communication analysis
- IP address identification
- Network port and service identification
- Application and network protocol analysis
- Technical problem-solving
- Technical research and documentation
- Identification of application security issues

### Cybersecurity Skills
- Network traffic analysis
- Digital forensics
- Packet capture investigation
- Command-and-control traffic identification
- Indicators of Compromise (IOC) analysis
- Vulnerability identification and research
- Security incident investigation
- Suspicious network activity analysis

## Security Recommendations
- Apply security updates to vulnerable Apache ActiveMQ installations.
- Restrict unnecessary exposure of network services.
- Monitor suspicious inbound and outbound network traffic.
- Review application and system logs regularly.
- Implement appropriate firewall and network access controls.
- Conduct regular vulnerability assessments.

## Key Learning Outcomes
Through this lab, I developed practical experience in analyzing network communication, identifying suspicious activity, investigating application vulnerabilities, and documenting technical findings.
The lab strengthened my understanding of TCP/IP, network ports, application protocols, and network diagnostic tools.
These transferable skills are relevant to IT Support, Technical Support, Network Support, SOC Analyst, and Cybersecurity Analyst positions.

## References
- [Wireshark](https://www.wireshark.org/)
- [CyberDefenders](https://cyberdefenders.org/)
- [NIST NVD – CVE-2023-46604](https://nvd.nist.gov/vuln/detail/CVE-2023-46604)
- [Apache ActiveMQ](https://activemq.apache.org/)

## Conclusion
This lab demonstrated the importance of network traffic analysis in identifying suspicious communication, vulnerable applications, and potential security incidents.

Using Wireshark and vulnerability research resources, I strengthened my technical troubleshooting, analytical problem-solving, network diagnostics, and cybersecurity investigation skills.

Institution: Seneca Polytechnic
Program:Cybersecurity and Threat Management
Category: Digital Forensics and Network Security
Lab Status:Completed

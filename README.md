# ARP Spoofing and Man-in-the-Middle (MITM) Lab

### Practical Network Security, Traffic Analysis and Detection

**Author:** Mycolee SecureTech  
**Focus:** Cybersecurity | Network Security | SOC Analysis  
**Project Status:** Completed — 8 Exercises

---

## 1. Project Overview

This project is a practical cybersecurity laboratory focused on understanding the Address Resolution Protocol (ARP), ARP spoofing, Man-in-the-Middle (MITM) concepts, network traffic analysis, and defensive security techniques.

The laboratory was built using Oracle VirtualBox with Kali Linux and Windows Server 2022 connected through an isolated Host-Only network.

Throughout the project, I explored network discovery, ARP table inspection, Bettercap functionality, packet capture with Wireshark, network restoration, and methods of detecting and preventing ARP spoofing.

The project emphasizes practical learning, evidence collection, security awareness, and accurate technical documentation.

## 2. Project Objectives

- Understand how the Address Resolution Protocol works.
- Learn how ARP spoofing can affect local network communication.
- Understand the principles of Man-in-the-Middle attacks.
- Use Bettercap to explore network discovery and ARP-related functionality.
- Establish and inspect normal ARP address mappings.
- Capture and analyze network packets using Wireshark.
- Observe ICMP and ARP traffic.
- Understand how suspicious ARP changes can be detected.
- Study defensive controls such as Dynamic ARP Inspection and static ARP entries.
- Document practical findings and security recommendations.

## 3. Laboratory Environment

The project used two virtual machines connected through a VirtualBox Host-Only network.

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox 7.2.22 |
| Attacker / Analysis Machine | Kali Linux |
| Victim / Target Machine | Windows Server 2022 |
| Network Mode | Host-Only Adapter |
| Network Range | 192.168.56.0/24 |
| Kali IP Address | 192.168.56.105 |
| Windows Server IP Address | 192.168.56.106 |
| Host Adapter IP | 192.168.56.1 |
| DHCP Endpoint | 192.168.56.100 |
| Kali Interface | eth0 |

### Network Isolation

All practical activities were conducted within the isolated Host-Only laboratory.

Bridged and NAT networking were not used.

## 4. Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing and network analysis |
| Bettercap 2.41.5 | Network discovery and ARP module inspection |
| Wireshark 4.6.6 | Packet capture and traffic analysis |
| Windows Server 2022 | Target machine and ARP table inspection |
| Oracle VirtualBox | Virtual laboratory environment |
| Linux Terminal | Network commands and connectivity testing |
| Windows Command Prompt | Network configuration and ARP inspection |

## 5. Completed Project Exercises

All eight exercises have been documented individually.

| Exercise | Description | Documentation |
|---|---|---|
| 01 | Laboratory Environment Setup | [View Exercise 1](documentation/exercise-01-lab-setup.md) |
| 02 | Bettercap Installation and Preparation | [View Exercise 2](documentation/exercise-02-bettercap-preparation.md) |
| 03 | Network Discovery and ARP Baseline | [View Exercise 3](documentation/exercise-03-network-discovery.md) |
| 04 | Understanding ARP Spoofing | [View Exercise 4](documentation/exercise-04-arp-spoofing.md) |
| 05 | Network Traffic Observation and Analysis | [View Exercise 5](documentation/exercise-05-traffic-analysis.md) |
| 06 | Network Restoration and Verification | [View Exercise 6](documentation/exercise-06-network-restoration.md) |
| 07 | ARP Spoofing Detection and Prevention | [View Exercise 7](documentation/exercise-07-detection-prevention.md) |
| 08 | Final Project Report | [View Exercise 8](documentation/exercise-08-final-report.md) |

## 6. Practical Activities Performed

### Network Discovery

Used Bettercap to explore devices available on the isolated Host-Only network.

Commands included:

```bash
net.probe on
net.show
```

### ARP Table Inspection

Inspected IP-to-MAC address mappings using Kali Linux and Windows Server.

Kali command:

```bash
ip neigh show dev eth0
```

Windows command:

```cmd
arp -a
```

These observations established a baseline for identifying unexpected changes.

### Bettercap Preparation

Verified Bettercap installation and explored its available modules and configuration options.

The ARP spoofing target was configured for the Windows Server address, but active poisoning was not started.

### Network Traffic Analysis

Used Bettercap and Wireshark to observe ICMP traffic between the two virtual machines.

Example command:

```bash
ping -c 4 192.168.56.106
```

Wireshark displayed ICMP Echo Request and Echo Reply packets.

### ARP Traffic Analysis

Applied the Wireshark display filter:

```text
arp
```

Observed normal ARP request and reply traffic between the laboratory machines.

### Detection and Prevention

Compared observed ARP mappings with previously recorded baseline information and studied defensive measures for identifying and preventing ARP spoofing.

## 7. Key Findings and Observations

The practical exercises produced the following findings:

1. Kali Linux and Windows Server communicated successfully over the Host-Only network.
2. Bettercap successfully started and exposed its network discovery and ARP-related modules.
3. Network discovery identified the laboratory devices.
4. ARP tables provided useful information about local IP-to-MAC mappings.
5. Wireshark successfully displayed ARP and ICMP traffic.
6. ICMP connectivity tests completed successfully between both virtual machines.
7. Network restoration checks confirmed that normal connectivity remained available.
8. The DHCP endpoint at `192.168.56.100` displayed different MAC addresses in observations from different exercises. The reason was not established, so this was recorded as an unexplained environmental change, not confirmed ARP spoofing.

## 8. Security Concepts Learned

### ARP Spoofing

ARP spoofing involves sending false ARP information to manipulate the IP-to-MAC mappings maintained by devices on a local network.

### Man-in-the-Middle Attacks

A MITM attack occurs when an attacker positions themselves between communicating systems to potentially observe or manipulate their communication.

### Dynamic ARP Inspection

Dynamic ARP Inspection (DAI) is a security feature supported by certain managed switches. It validates ARP messages against trusted IP-to-MAC bindings to help prevent malicious ARP traffic.

### Static ARP

Static ARP entries are manually configured IP-to-MAC mappings. They can help protect selected devices but require careful management.

### HTTPS Encryption

HTTPS uses TLS encryption to protect data transmitted between communicating systems. Capturing encrypted traffic does not ordinarily reveal its protected application content.

## 9. Laboratory Limitations

The available laboratory contained two virtual machines and did not provide a separate gateway or configured traffic-forwarding path.

Consequently:

- Active ARP poisoning was not performed.
- A complete gateway-based MITM demonstration was not performed.
- HTTP and HTTPS interception was not tested.
- Dynamic ARP Inspection was studied but not configured.
- No successful interception of another machine's communication is claimed.

These limitations are important because they distinguish the concepts studied from the activities actually demonstrated.

## 10. Security Recommendations

Organizations can reduce ARP spoofing risks by:

- Enabling Dynamic ARP Inspection on supported managed switches.
- Using DHCP snooping to maintain trusted address bindings where supported.
- Monitoring ARP traffic for suspicious changes.
- Maintaining accurate network inventories and trusted ARP baselines.
- Using HTTPS and other encrypted communication protocols.
- Investigating unexpected IP-to-MAC address changes.
- Applying appropriate network segmentation and access controls.

## 11. Skills Demonstrated

- Network reconnaissance fundamentals
- ARP protocol analysis
- Bettercap installation verification and configuration
- Wireshark packet capture and analysis
- ICMP traffic analysis
- ARP table inspection
- Network baseline monitoring
- Network security concepts
- ARP spoofing detection and prevention concepts
- Technical documentation and reporting
- Practical cybersecurity laboratory management

## 12. Project Evidence and Documentation

The repository includes practical screenshots and individual exercise documentation.

- [View all project screenshots](screenshots/)
- [View exercise documentation](documentation/)
- [Read the final project report](documentation/exercise-08-final-report.md)

## 13. Conclusion

This project strengthened my understanding of ARP communication, network discovery, packet analysis, and defensive network security.

Working with Bettercap and Wireshark provided practical experience in observing network behaviour and interpreting network traffic.

It also reinforced the importance of establishing trusted baselines, investigating suspicious changes, collecting evidence, and documenting findings accurately.

Although a complete gateway-based MITM demonstration was not possible within the available laboratory configuration, the project provided a valuable foundation in network security monitoring and defensive cybersecurity practices.

---

## Author

**Mycolee SecureTech**

Cybersecurity Student | SOC Analyst in Training

**GitHub:** [mycolee-securetech](https://github.com/mycolee-securetech)

**LinkedIn:** [Abayomi Adehunmeji](https://linkedin.com/in/abayomi-adehunmeji-499174371/)

**Portfolio:** [Mycolee SecureTech Cybersecurity Portfolio](https://app.notion.com/p/Mycolee-SecureTech-Cybersecurity-Portfolio-4310c31b9a7b80eab981d1953b640d9c)

---

*This project was conducted for educational purposes in an isolated and authorized virtual laboratory.*

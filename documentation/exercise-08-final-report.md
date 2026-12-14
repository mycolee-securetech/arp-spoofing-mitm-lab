# Exercise 8: Final Project Report

## ARP Spoofing and Man-in-the-Middle (MITM) Lab
### Practical Network Security, Traffic Analysis and Detection

**Author:** Mycolee SecureTech  
**Project:** ARP Spoofing and Man-in-the-Middle (MITM) Lab  
**Environment:** Oracle VirtualBox, Kali Linux, Windows Server 2022  
**Network Mode:** Host-Only Adapter  
**Status:** Project exercises 1–7 completed

---

## 1. Introduction

This project explores the Address Resolution Protocol (ARP), ARP spoofing, Man-in-the-Middle (MITM) attacks, network traffic observation, and methods of detecting and preventing ARP-related attacks.

The practical work was conducted in an isolated VirtualBox Host-Only network using Kali Linux and Windows Server 2022.

The purpose was to understand how devices communicate within a local network, how ARP resolves IP addresses to MAC addresses, how ARP spoofing can threaten network security, and how defenders can monitor and protect their networks.

## 2. Project Objectives

The main objectives were to:

- Understand how ARP works.
- Prepare an isolated cybersecurity laboratory.
- Identify devices on a local network.
- Use Bettercap to inspect network discovery and ARP-related functionality.
- Establish a normal ARP baseline.
- Observe network traffic using Bettercap and Wireshark.
- Verify network connectivity and ARP table information.
- Understand how ARP spoofing can be detected.
- Learn security controls that help prevent ARP spoofing.
- Document the practical findings and security lessons.

## 3. Laboratory Environment

The laboratory consisted of two virtual machines connected through a VirtualBox Host-Only network.

| Device | Operating System | IP Address |
|---|---|---|
| Attacker / Analysis Machine | Kali Linux | 192.168.56.105 |
| Victim / Target Machine | Windows Server 2022 | 192.168.56.106 |
| Host-Only Adapter | Windows Host | 192.168.56.1 |
| DHCP Endpoint | VirtualBox DHCP | 192.168.56.100 |

**Network:** 192.168.56.0/24

**Kali Network Interface:** eth0

**Tools Used:**
- Kali Linux
- Windows Server 2022
- Oracle VirtualBox
- Bettercap 2.41.5
- Wireshark
- Command Prompt
- Linux terminal

The Host-Only configuration provided an isolated environment for the practical exercises.

## 4. Summary of Exercises Completed

### Exercise 1: Laboratory Environment Setup

Prepared the Kali Linux and Windows Server virtual machines using the VirtualBox Host-Only network.

Verified the IP addresses, network interfaces, routing information, and communication between both machines.

Successful ping tests confirmed that the two virtual machines could communicate.

### Exercise 2: Bettercap Installation and Preparation

Verified that Bettercap was installed and working on Kali Linux.

Confirmed the version:

`Bettercap v2.41.5`

Explored the available modules and commands, including network discovery, ARP spoofing, and network sniffing.

Bettercap displayed a warning indicating that it could not detect a gateway.

### Exercise 3: Network Discovery and ARP Baseline

Used Bettercap network discovery to identify devices on the Host-Only network.

Commands included:

`net.probe on`

`net.show`

Inspected the ARP tables on Kali Linux and Windows Server to record the normal IP-to-MAC address mappings.

This information established a baseline for later comparison.

### Exercise 4: Understanding ARP Spoofing

Explored Bettercap's ARP spoofing module and examined its configuration options.

Configured the target to:

`192.168.56.106`

Verified the ARP spoofing settings, including the full-duplex and internal options.

The ARP spoofing module was inspected and configured, but active poisoning was not started.

### Exercise 5: Network Traffic Observation and Analysis

Used Bettercap and Wireshark to observe ICMP traffic between Kali Linux and Windows Server.

A ping test was performed:

`ping -c 4 192.168.56.106`

All four ping requests were successful.

Wireshark displayed ICMP Echo Request and Echo Reply packets, demonstrating how network traffic can be captured and inspected.

### Exercise 6: Network Restoration and Verification

Verified that Bettercap's sniffing activity was stopped and that no ARP spoofing module had been activated.

Inspected the ARP tables and performed connectivity tests between the two virtual machines.

Both machines continued communicating successfully.

### Exercise 7: Detection and Prevention

Used Wireshark with the ARP display filter:

`arp`

Observed normal ARP request and reply traffic.

Compared current IP-to-MAC mappings with previously recorded baseline information.

Studied security measures such as:

- Dynamic ARP Inspection (DAI)
- Static ARP entries
- Network monitoring
- Encrypted communication using HTTPS
- Monitoring suspicious changes in ARP mappings

## 5. Important Practical Findings

The following observations were recorded during the laboratory exercises:

1. Kali Linux used IP address `192.168.56.105`.
2. Windows Server used IP address `192.168.56.106`.
3. Both machines communicated successfully over the Host-Only network.
4. Bettercap successfully started and exposed its network security modules.
5. Network discovery identified the laboratory devices.
6. ARP tables provided IP-to-MAC address information.
7. Wireshark successfully captured normal ARP and ICMP traffic.
8. Both machines maintained successful connectivity during restoration checks.
9. The DHCP endpoint at `192.168.56.100` displayed different MAC addresses in observations taken at different stages. The reason was not established, so this was recorded as an unexplained environmental change rather than confirmed ARP spoofing.

## 6. Security Lessons Learned

### Understanding ARP

ARP allows devices on a local IPv4 network to discover the MAC address associated with an IP address.

### Understanding ARP Spoofing

ARP spoofing involves sending false ARP information to influence the IP-to-MAC address mappings maintained by devices on a local network.

This can allow an attacker to position themselves between communicating devices.

### Detecting Suspicious Activity

Comparing

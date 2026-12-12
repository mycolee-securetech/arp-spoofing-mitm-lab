# Exercise 1 — Lab Environment Setup

## 1.1 Objective

The objective of this exercise is to prepare an isolated virtual laboratory for studying ARP spoofing and Man-in-the-Middle (MITM) attacks.

The laboratory provides a controlled environment where network communication, ARP behaviour and security weaknesses can be studied without intentionally affecting external networks.

## 1.2 Understanding the Project

### What is ARP?

Address Resolution Protocol (ARP) is a network protocol used to discover the MAC address associated with an IPv4 address on a local network.

For example, when one computer wants to communicate with another computer on the same local network, it may use ARP to discover the destination computer's MAC address.

### What is ARP Spoofing?

ARP spoofing is a technique in which an attacker sends false ARP information to another device. This can cause the victim to associate an incorrect MAC address with an IP address.

### What is a Man-in-the-Middle Attack?

A Man-in-the-Middle (MITM) attack occurs when an attacker positions themselves between two communicating devices and potentially observes or manipulates their communication.

ARP spoofing can be used to facilitate a MITM attack on a local network.

## 1.3 Laboratory Requirements

The following resources are used in this project:

| Component | Purpose |
|---|---|
| Kali Linux | Attacker and security testing machine |
| Windows Server 2022 | Victim machine |
| Oracle VirtualBox | Virtual machine management |
| Host-Only Adapter | Isolated laboratory networking |
| Bettercap | Network discovery and authorized ARP testing |

## 1.4 Laboratory Roles

- **Attacker:** Kali Linux, used to conduct authorized security demonstrations.
- **Victim:** Windows Server 2022, used to observe ARP behaviour and network communication.
- **Gateway:** A network device that forwards traffic between networks. The available two-VM setup does not currently provide a separate gateway.

## 1.5 Network Isolation

The laboratory uses VirtualBox Host-Only networking.

Host-Only networking allows the virtual machines and the host computer to communicate through a private virtual network.

For this project:

- Bridged networking is not used.
- NAT networking is not used.
- Both virtual machines use the same Host-Only network.
- Practical testing is restricted to authorized laboratory devices.

## 1.6 Initial Network Inventory

The following network information was recorded during the initial laboratory preparation:

| Device | IPv4 Address | MAC Address |
|---|---|---|
| Kali Linux | 192.168.56.105 | 08:00:27:23:9b:b2 |
| Windows Server 2022 | 192.168.56.106 | 08-00-27-07-DE-30 |
| Host-Only Adapter | 192.168.56.1 | 0A-00-27-00-00-0C |

**Subnet:** 192.168.56.0/24

These are the previously recorded values and must be checked against the final laboratory configuration before the practical demonstrations.

## 1.7 Gateway Limitation

The current laboratory contains two virtual machines and the host computer. The Host-Only adapter does not automatically act as a router or default gateway.

A complete gateway-based MITM demonstration requires a suitable gateway and a valid traffic-forwarding path.

This limitation will be considered in the later practical exercises. No unsupported gateway or attack result will be claimed.

## 1.8 Exercise Conclusion

This exercise establishes the purpose, components and network arrangement of the ARP spoofing laboratory.

The next exercise will focus on preparing Bettercap on Kali Linux for authorized network discovery and testing.

## 1.9 Screenshot Evidence

Screenshots will be added to the project's `screenshots` directory and referenced here after their configuration and relevance have been verified.

# Exercise 1 — Lab Environment Setup

## 1.1 Objective

The objective of this exercise is to prepare an isolated virtual laboratory for studying ARP spoofing and Man-in-the-Middle (MITM) attacks.

The laboratory provides a controlled environment where network communication, ARP behaviour and security weaknesses can be studied without intentionally affecting external networks.

## 1.2 Understanding the Project

### What is ARP?

Address Resolution Protocol (ARP) is a network protocol used to discover the MAC address associated with an IPv4 address on a local network.

When one computer wants to communicate with another computer on the same local network, it may use ARP to discover the destination computer's MAC address.

### What is ARP Spoofing?

ARP spoofing is a technique in which an attacker sends false ARP information to another device. This can cause the victim to associate an incorrect MAC address with an IP address.

### What is a Man-in-the-Middle Attack?

A Man-in-the-Middle (MITM) attack occurs when an attacker positions themselves between two communicating devices and potentially observes or manipulates their communication.

ARP spoofing can be used to facilitate a MITM attack on a local network.

## 1.3 Laboratory Requirements

| Component | Purpose |
|---|---|
| Kali Linux | Attacker and security testing machine |
| Windows Server 2022 | Victim machine |
| Oracle VirtualBox | Virtual machine management |
| Host-Only Adapter | Isolated laboratory networking |
| Bettercap | Network discovery and authorized ARP testing |

## 1.4 Laboratory Roles

- **Attacker:** Kali Linux, used for authorized security demonstrations.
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

| Device | IPv4 Address | MAC Address |
|---|---|---|
| Kali Linux | 192.168.56.105 | 08:00:27:23:9b:b2 |
| Windows Server 2022 | 192.168.56.106 | 08-00-27-07-DE-30 |
| HP Host-Only Adapter | 192.168.56.1 | 0A-00-27-00-00-0C |

**Subnet:** 192.168.56.0/24

These values were checked against the running virtual machines during this exercise.

## 1.7 Practical Network Verification

### Kali Linux Verification

- Interface: eth0
- IPv4 address: 192.168.56.105/24
- MAC address: 08:00:27:23:9b:b2
- Interface status: UP
- Default route: None displayed

**Screenshot:**

![Kali Linux network verification](../screenshots/kali-network-verification.png)

### Windows Server 2022 Verification

- Hostname: WIN-PD1LKQ4DV9D
- IPv4 address: 192.168.56.106
- Subnet mask: 255.255.255.0
- MAC address: 08-00-27-07-DE-30
- Default gateway: None

**Screenshot:**

![Windows Server network verification](../screenshots/windows-network-verification.png)

### Kali Routing Table

The Kali routing table showed the following connected route:

192.168.56.0/24 through eth0.

No default route was displayed.

**Screenshot:**

![Kali routing table](../screenshots/kali-routing-table.png)

## 1.8 Connectivity Tests

Connectivity was tested in both directions to confirm communication between the virtual machines.

### Test 1: Kali Linux to Windows Server

Command used:

`ping -c 4 192.168.56.106`

Results:

- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 11.666 ms

**Finding:** Kali Linux successfully communicated with Windows Server.

**Screenshot:**

![Kali to Windows Server ping test](../screenshots/kali-to-windows-host-only-ping.png)

### Test 2: Windows Server to Kali Linux

Command used:

`ping 192.168.56.105`

Results:

- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 3 ms

**Finding:** Windows Server successfully communicated with Kali Linux.

**Screenshot:**

![Windows Server to Kali ping test](../screenshots/windows-to-kali-host-only-ping.png)

## 1.9 Gateway Limitation

The current laboratory contains two virtual machines and the host computer. The Host-Only adapter does not automatically act as a router or default gateway.

A complete gateway-based MITM demonstration requires a suitable gateway and a valid traffic-forwarding path.

This limitation will be considered in later practical exercises. No unsupported gateway or attack result will be claimed.

## 1.10 Exercise Findings

The following observations were recorded:

1. Both virtual machines were using the Host-Only network.
2. Kali Linux and Windows Server had the expected IP and MAC addresses.
3. Both machines successfully communicated with each other.
4. Kali's routing table showed no default route.
5. Windows Server had no default gateway configured.
6. The current setup provides local communication but does not establish a separate gateway or a complete MITM traffic-forwarding path.

## 1.11 Exercise Conclusion

Exercise 1 successfully established and verified the virtual laboratory environment.

The network configuration, device addresses and bidirectional connectivity were checked and documented with screenshots.

The next exercise will focus on Bettercap installation and preparation on Kali Linux.

## 1.12 Screenshot Evidence

All five verification screenshots are stored in the repository's `screenshots` directory and embedded above for reference.

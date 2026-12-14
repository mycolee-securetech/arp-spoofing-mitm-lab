# Exercise 7: ARP Spoofing Detection and Prevention

## 1. Objective

The objective of this exercise was to understand how cybersecurity analysts detect ARP spoofing and the security methods used to prevent it.

I used Kali Linux, Windows Server, and Wireshark to inspect ARP information and study network security techniques.

## 2. Lab Environment

| Component | Details |
|---|---|
| Analysis Machine | Kali Linux |
| Victim Machine | Windows Server 2022 |
| Network Mode | VirtualBox Host-Only |
| Kali IP Address | 192.168.56.105 |
| Windows Server IP Address | 192.168.56.106 |
| Network Interface | eth0 |
| Tools | Kali Linux and Wireshark |

## 3. Understanding ARP Spoofing Detection

ARP spoofing is an attack in which an attacker sends false ARP messages to associate an IP address with an incorrect MAC address.

This can allow an attacker on the same local network to redirect or intercept network traffic.

Security analysts can detect suspicious ARP activity by monitoring IP-to-MAC address mappings and comparing them with trusted records.

For example:

**Trusted record:**

```text
192.168.56.105 = 08:00:27:23:9b:b2
```

**Unexpected monitoring result:**

```text
192.168.56.105 = AA:BB:CC:11:22:33
```

An unexpected change may indicate suspicious activity, but it must be investigated before confirming an attack.

## 4. Checking the Kali ARP Table

I used the following command to inspect the ARP neighbour table on Kali Linux:

```bash
ip neigh show dev eth0
```

Initially, the ARP table was empty.

I generated normal network traffic by running:

```bash
ping -c 4 192.168.56.106
```

The ping test completed successfully with four packets received and zero packet loss.

I checked the ARP table again:

```bash
ip neigh show dev eth0
```

The output showed:

| IP Address | MAC Address | State |
|---|---|---|
| 192.168.56.106 | 08:00:27:07:de:30 | REACHABLE |
| 192.168.56.100 | 08:00:27:34:ad:f7 | STALE |

The Windows Server MAC address matched the original baseline recorded in Exercise 3.

The DHCP endpoint at `192.168.56.100` showed a different MAC address from previous observations. This was recorded as an unexplained environmental change, not confirmed ARP spoofing.

## 5. Checking the Windows Server ARP Table

On Windows Server, I used:

```cmd
arp -a
```

The output showed:

| IP Address | Physical Address | Type |
|---|---|---|
| 192.168.56.1 | 0a-00-27-00-00-0c | Dynamic |
| 192.168.56.105 | 08-00-27-23-9b-b2 | Dynamic |

The Kali MAC address matched the original baseline.

This demonstrated how administrators can compare current ARP information with trusted network records.

## 6. Wireshark ARP Traffic Analysis

I opened Wireshark on Kali Linux and selected the `eth0` interface.

I applied the following display filter:

```text
arp
```

I then generated network traffic by running:

```bash
ping -c 4 192.168.56.106
```

Wireshark displayed normal ARP communication between the two virtual machines.

I observed:

- **ARP Request:** Kali asked which device owned the IP address `192.168.56.106`.
- **ARP Reply:** Windows Server responded with its MAC address `08:00:27:07:de:30`.

This demonstrated how Wireshark can help security analysts inspect ARP communication and investigate unexpected IP-to-MAC address changes.

### Screenshot Evidence

![Wireshark ARP request and reply traffic](../screenshots/exercise-07-wireshark-arp-traffic.png)

## 7. Dynamic ARP Inspection (DAI)

Dynamic ARP Inspection is a network security feature supported by certain managed switches.

It checks ARP messages against trusted IP-to-MAC address information, commonly obtained from DHCP snooping bindings.

When an ARP message does not match the trusted information, the switch can reject it.

DAI helps protect networks against ARP spoofing attacks.

**Important:** DAI is configured on supported network switches. It was studied theoretically and was not configured in this two-VM lab.

## 8. Static ARP

Static ARP involves manually configuring an IP-to-MAC address mapping.

Unlike dynamic ARP entries, static entries do not automatically change through normal ARP learning.

For example:

```text
192.168.56.106 = 08:00:27:07:de:30
```

Static ARP can help protect specific device mappings, but it requires careful administration and does not replace other network security controls.

## 9. HTTP and HTTPS Encryption

HTTP and HTTPS are protocols used for communication between web browsers and web servers.

- **HTTP:** Transfers web data without TLS encryption.
- **HTTPS:** Protects web communication using TLS encryption.
- **TLS:** Provides encryption and protection for data in transit.

HTTPS helps prevent attackers who capture network traffic from easily reading sensitive information such as passwords.

HTTPS does not prevent every type of attack, but it provides important protection for data confidentiality.

An HTTP-versus-HTTPS interception test was not performed in this lab.

## 10. Common ARP Spoofing Detection and Prevention Methods

| Security Method | Purpose |
|---|---|
| ARP table monitoring | Identifies unexpected IP-to-MAC address changes |
| Wireshark | Helps inspect ARP packets and network communication |
| arpwatch | Monitors ARP activity and can alert administrators to mapping changes |
| Dynamic ARP Inspection | Validates ARP messages on supported switches |
| Static ARP | Manually maintains trusted IP-to-MAC mappings |
| Network segmentation | Limits the spread of attacks |
| HTTPS/TLS | Protects application data during transmission |

## 11. Security Observations and Findings

During this exercise, I learned and observed the following:

1. ARP tables can be used to monitor IP-to-MAC address mappings.
2. Comparing current mappings with trusted baselines helps identify unexpected changes.
3. Wireshark can display ARP requests and replies.
4. Dynamic ARP Inspection helps prevent invalid ARP messages on supported switches.
5. Static ARP provides manually maintained address mappings.
6. HTTPS uses TLS encryption to protect data in transit.
7. A MAC address change is an indicator that requires investigation, not automatic proof of an attack.

The lab demonstrated normal ARP traffic. No active ARP poisoning or man-in-the-middle attack was performed.

## 12. Conclusion

In this exercise, I learned how cybersecurity analysts identify suspicious ARP activity and the methods used to protect networks against ARP spoofing.

I inspected ARP tables on Kali Linux and Windows Server, captured normal ARP traffic using Wireshark, and studied Dynamic ARP Inspection, Static ARP, and HTTPS encryption.

This exercise improved my understanding of network monitoring, defensive security, and the importance of investigating unexpected changes in network address mappings.

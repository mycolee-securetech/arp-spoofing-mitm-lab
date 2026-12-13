# Exercise 5: Network Traffic Observation and Analysis

## 1. Objective

The objective of this exercise was to observe and analyse network traffic between Kali Linux and Windows Server using Bettercap and Wireshark.

This exercise helped demonstrate how network packets travel between devices and how security analysts can inspect network traffic to understand communication.

## 2. Lab Environment

| Component | Details |
|---|---|
| Attacker / Analysis Machine | Kali Linux |
| Victim Machine | Windows Server 2022 |
| Network Mode | VirtualBox Host-Only |
| Kali IP Address | 192.168.56.105 |
| Windows Server IP Address | 192.168.56.106 |
| Network Interface | eth0 |
| Tools | Bettercap and Wireshark |

Both virtual machines were connected to the isolated Host-Only network.

## 3. Understanding Network Traffic

Network traffic is the data that moves between computers and other devices over a network.

This data is divided into smaller units called packets. Each packet contains information that helps it reach its destination.

In this exercise, I observed ICMP traffic.

**What is ICMP?**

ICMP stands for Internet Control Message Protocol. It is used by network devices to send diagnostic and error messages.

A common example is the `ping` command, which checks whether another device can be reached.

Two important ICMP packet types observed were:

- **Echo Request:** A packet sent to ask another device whether it is reachable.
- **Echo Reply:** The response sent back by the receiving device.

## 4. Bettercap Traffic Capture Preparation

I used Bettercap to prepare and perform a network traffic capture on the Kali Linux network interface.

The following settings were configured:

```bash
set net.sniff.filter icmp
set net.sniff.interface eth0
set net.sniff.verbose true
```

The settings mean:

- `net.sniff.filter icmp` — capture traffic matching the ICMP protocol.
- `net.sniff.interface eth0` — use the eth0 network interface.
- `net.sniff.verbose true` — enable detailed packet information.

I then started the capture:

```bash
net.sniff on
```

Bettercap started its network reconnaissance dependency and detected devices on the Host-Only network.

## 5. Generating Network Traffic

To generate traffic for observation, I opened another Kali terminal and executed:

```bash
ping -c 4 192.168.56.106
```

This sent four ICMP Echo Requests to the Windows Server virtual machine.

The ping test was successful:

- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%

This confirmed that Kali Linux and Windows Server could communicate successfully over the Host-Only network.

## 6. Bettercap Capture Statistics

After generating the ping traffic, I checked Bettercap's capture statistics:

```bash
net.sniff stats
```

The statistics showed:

- Interface: eth0
- BPF Filter: ICMP
- Local Packets: 8
- Dumped Packets: 0
- Matched Packets: 0
- Wrote Packets: 0

Although Bettercap detected local packets, it reported zero matched packets. The reason for this result was not established during the exercise.

I stopped the capture using:

```bash
net.sniff off
```

The Bettercap statistics were saved as evidence.

![Bettercap ICMP capture statistics](../screenshots/bettercap-icmp-capture-statistics.png)

## 7. Wireshark Packet Capture and Analysis

I also used Wireshark to observe the ICMP traffic directly.

I opened Wireshark on Kali Linux, selected the `eth0` interface, and started capturing packets.

While Wireshark was capturing, I ran the following command in another Kali terminal:

```bash
ping -c 4 192.168.56.106
```

I then applied the following Wireshark display filter:

```text
icmp
```

Wireshark displayed ICMP Echo Request and Echo Reply packets.

**What I observed:**

- Echo Request packets were sent from Kali Linux to Windows Server.
- Echo Reply packets were received in response.
- The packets confirmed successful communication between the two virtual machines.

The screenshot below provides evidence of the ICMP packets captured and displayed in Wireshark.

![Wireshark ICMP request and reply packets](../screenshots/wireshark-icmp-request-reply.png)

## 8. Understanding HTTP and HTTPS

HTTP and HTTPS are protocols used for communication between web browsers and web servers.

- **HTTP:** Transfers web data without encryption.
- **HTTPS:** Uses encryption to protect data during transmission.

HTTPS helps protect sensitive information, such as login details and personal data, from being easily read by someone monitoring network traffic.

An HTTP-versus-HTTPS interception test was not performed in this exercise because the current Host-Only lab does not have a separate gateway or traffic-forwarding path.

## 9. Security Observations and Findings

The following observations were made during this exercise:

1. Kali Linux successfully communicated with Windows Server over the Host-Only network.
2. The ping test completed with zero packet loss.
3. Bettercap was configured to monitor ICMP traffic, but its statistics reported zero matched packets.
4. Wireshark successfully displayed ICMP Echo Request and Echo Reply packets.
5. Network packet analysis can help security analysts understand communication between devices and investigate unusual network activity.
6. The current lab does not contain a separate gateway, so gateway-based traffic interception was not demonstrated.

## 10. Security Importance

Network traffic analysis is an important activity in cybersecurity and Security Operations Centre (SOC) monitoring.

Security analysts use tools such as Wireshark and Bettercap to:

- Observe communication between devices.
- Identify suspicious network activity.
- Investigate unusual traffic patterns.
- Troubleshoot network communication problems.
- Support incident investigations.

Understanding normal network traffic makes it easier to recognise unusual or potentially malicious activity.

## 11. Conclusion

In this exercise, I learned how to prepare Bettercap for network traffic observation and use Wireshark to capture and analyse ICMP packets.

I successfully generated ICMP traffic between Kali Linux and Windows Server and observed Echo Request and Echo Reply packets in Wireshark.

I also learned the importance of network traffic analysis in cybersecurity investigations and SOC monitoring.

The exercise was conducted within an isolated VirtualBox Host-Only network. No active ARP poisoning or gateway-based man-in-the-middle interception was performed.

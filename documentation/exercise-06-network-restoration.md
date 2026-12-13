# Exercise 6: Network Restoration and Verification

## 1. Objective

The objective of this exercise was to verify that the lab network remained in its normal operating state after the traffic observation exercise.

I checked the Bettercap status, inspected the ARP tables on Kali Linux and Windows Server, and tested connectivity between both virtual machines.

## 2. Lab Environment

| Component | Details |
|---|---|
| Attacker / Analysis Machine | Kali Linux |
| Victim Machine | Windows Server 2022 |
| Network Mode | VirtualBox Host-Only |
| Kali IP Address | 192.168.56.105 |
| Windows Server IP Address | 192.168.56.106 |
| Network Interface | eth0 |

## 3. Checking Bettercap Status

I returned to the Bettercap terminal and executed:

```bash
active
```

The output showed that only `events.stream` was active.

The network traffic-sniffing module was no longer running.

I then exited Bettercap using:

```bash
quit
```

This returned me to the normal Kali Linux terminal.

## 4. Checking the Kali ARP Table

I inspected the ARP neighbour table on Kali Linux using:

```bash
ip neigh show dev eth0
```

The output showed:

| IP Address | MAC Address | State |
|---|---|---|
| 192.168.56.100 | 08:00:27:1c:a8:6b | STALE |
| 192.168.56.106 | 08:00:27:07:de:30 | STALE |

The Windows Server MAC address matched the original baseline recorded in Exercise 3.

The `STALE` state means that the mapping exists but has not recently been confirmed. It does not mean the device is disconnected.

![Kali ARP table verification](../screenshots/exercise-06-kali-arp-table.png)

## 5. Testing Connectivity from Kali Linux

I tested communication from Kali Linux to Windows Server using:

```bash
ping -c 4 192.168.56.106
```

The result was:

- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%

This confirmed successful communication between Kali Linux and Windows Server.

## 6. Checking the Windows Server ARP Table

On Windows Server, I opened Command Prompt and executed:

```cmd
arp -a
```

The output showed the following relevant entries:

| IP Address | Physical Address | Type |
|---|---|---|
| 192.168.56.1 | 0a-00-27-00-00-0c | Dynamic |
| 192.168.56.100 | 08-00-27-1c-a8-6b | Dynamic |
| 192.168.56.105 | 08-00-27-23-9b-b2 | Dynamic |

The Kali MAC address matched its original baseline.

![Windows Server ARP table verification](../screenshots/exercise-06-windows-arp-table.png)

## 7. Testing Connectivity from Windows Server

I tested communication from Windows Server to Kali Linux using:

```cmd
ping 192.168.56.105
```

The result was:

- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Average response time: 2 ms

This confirmed that Windows Server could successfully communicate with Kali Linux.

![Windows Server to Kali successful ping](../screenshots/exercise-06-windows-to-kali-ping.png)

## 8. Observations and Findings

The following observations were recorded:

1. Bettercap was closed successfully.
2. The network traffic-sniffing module was no longer active.
3. The Windows Server MAC address matched the original Kali ARP baseline.
4. The Kali MAC address matched the original Windows Server ARP baseline.
5. Both virtual machines successfully communicated with each other.
6. The DHCP endpoint at `192.168.56.100` displayed a different MAC address from the Exercise 3 baseline on both machines. The reason for this change was not established, so it was recorded as an unexplained environmental change rather than evidence of ARP poisoning.

## 9. Security Importance

Network restoration and verification are important after security testing.

A security analyst should confirm that:

- Unnecessary testing tools and capture modules are stopped.
- Network devices can communicate normally.
- ARP entries are checked against known baselines.
- Unexpected changes are investigated and documented.
- The lab environment is left in a safe state.

These checks help ensure that security testing does not leave a network in an unintended condition.

## 10. Conclusion

In this exercise, I verified the network state after completing the traffic observation exercise.

I checked Bettercap, inspected the ARP tables on both machines, and successfully tested communication between Kali Linux and Windows Server.

Both machines communicated successfully with zero packet loss.

No active ARP spoofing or man-in-the-middle attack had been performed in this lab, so this exercise verified normal network operation rather than reversing an active ARP poisoning attack.

This exercise improved my understanding of ARP table verification, network connectivity testing, and safe lab practices.

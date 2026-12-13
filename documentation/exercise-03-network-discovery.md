# Exercise 3: Network Discovery and ARP Baseline

**Project:** ARP Spoofing and Man-in-the-Middle (MITM) Lab  
**Author:** Mycolee SecureTech

## 1. Objective

The objective of this exercise was to discover devices connected to the isolated Host-Only network, identify their IP and MAC addresses, and examine the ARP tables on both Kali Linux and Windows Server.

This exercise establishes a baseline that can be used to identify changes in network address mappings during later security testing.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Attacker | Kali Linux |
| Victim | Windows Server 2022 |
| Network mode | VirtualBox Host-Only |
| Network subnet | 192.168.56.0/24 |
| Kali IP | 192.168.56.105 |
| Windows Server IP | 192.168.56.106 |
| Network discovery tool | Bettercap 2.41.5 |

All discovery activities were performed within the isolated Host-Only lab network.

## 3. Starting Bettercap

Bettercap was launched on Kali Linux using:

```bash
sudo bettercap -iface eth0
```

Bettercap started successfully and displayed the warning:

```text
Could not detect gateway.
```

This warning is consistent with the current lab configuration because no default gateway or separate gateway device is configured.

## 4. Network Discovery Using Bettercap

The following command was used:

```text
net.probe on
```

This enabled Bettercap's network probing module. Bettercap also started `net.recon` as a requirement.

The discovery process examined addresses on the `192.168.56.0/24` subnet.

### Discovery results

| IP address | MAC address | Device identification |
|---|---|---|
| 192.168.56.105 | 08:00:27:23:9b:b2 | Kali Linux |
| 192.168.56.1 | 0a:00:27:00:00:0c | VirtualBox host adapter |
| 192.168.56.100 | 08:00:27:16:9e:9c | VirtualBox DHCP-related endpoint |
| 192.168.56.106 | 08:00:27:07:de:30 | Windows Server 2022 |

The Windows hostname was also identified as:

`WIN-PD1LKQ4DV9D.local`

### Screenshot evidence

![Bettercap network discovery probe](../screenshots/network-discovery-probe.png)

## 5. Displaying Discovered Devices

The following command was executed:

```text
net.show
```

This displayed the discovered endpoints, their IP addresses, MAC addresses, vendors, and network activity.

The results confirmed that Kali Linux and Windows Server were visible to each other within the isolated network.

### Screenshot evidence

![Bettercap discovered devices](../screenshots/network-discovered-devices.png)

## 6. Examining the Kali Linux ARP Table

After closing Bettercap, the following command was executed in the Kali terminal:

```bash
ip neigh show
```

### Observed results

| IP address | MAC address | Interface | State |
|---|---|---|---|
| 192.168.56.106 | 08:00:27:07:de:30 | eth0 | STALE |
| 192.168.56.1 | 0a:00:27:00:00:0c | eth0 | STALE |
| 192.168.56.100 | 08:00:27:16:9e:9c | eth0 | STALE |

The `ip neigh` command displays the Linux neighbour table. For IPv4, these entries represent ARP address mappings.

The `STALE` state means that a mapping exists but has not recently been confirmed as reachable. It does not mean the device is disconnected.

### Screenshot evidence

![Kali Linux ARP baseline](../screenshots/arp-baseline-kali.png)

## 7. Examining the Windows Server ARP Table

On Windows Server 2022, the following command was executed in Command Prompt:

```cmd
arp -a
```

### Observed results

| Internet address | Physical address | Type |
|---|---|---|
| 192.168.56.100 | 08-00-27-16-9e-9c | Dynamic |
| 192.168.56.105 | 08-00-27-23-9b-b2 | Dynamic |

The remaining entries included broadcast and multicast addresses used for normal network communication.

These results confirmed that Windows Server had recorded the correct MAC addresses for Kali Linux and the DHCP-related endpoint.

### Screenshot evidence

![Windows Server ARP baseline](../screenshots/arp-baseline-windows.png)

## 8. Comparing Both ARP Tables

The two ARP tables provided a baseline for the lab network.

- Kali Linux recorded the MAC address of Windows Server.
- Windows Server recorded the MAC address of Kali Linux.
- Both machines had an entry for the DHCP-related endpoint.
- The IP-to-MAC mappings matched the network discovery results.

No altered or conflicting IP-to-MAC mappings were observed in the captured baseline.

## 9. Important Network Limitation

Bettercap reported that it could not detect a gateway.

The current Host-Only network has no configured default gateway or separate gateway/forwarding path.

The VirtualBox host adapter at `192.168.56.1` is not being treated as a router.

This limitation will be considered in subsequent exercises. A complete gateway-based Man-in-the-Middle demonstration cannot be claimed without an appropriate gateway and forwarding path.

## 10. Security Significance

ARP allows devices on a local IPv4 network to associate IP addresses with MAC addresses.

An attacker who can manipulate these mappings may attempt to redirect local network traffic. Comparing ARP tables against a trusted baseline can help identify unexpected changes.

This is why recording normal IP-to-MAC relationships is an important step in network security monitoring.

## 11. Conclusion

Exercise 3 was completed successfully.

Bettercap discovered the devices visible on the isolated Host-Only network. The IP and MAC addresses were recorded, and the ARP tables on Kali Linux and Windows Server were examined.

These findings establish the baseline for the next stage of the project: understanding and safely examining ARP spoofing behaviour.

**Author:** Mycolee SecureTech  
**Cybersecurity Student | SOC Analyst in Training**

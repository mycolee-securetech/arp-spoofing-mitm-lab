# Exercise 4: Understanding and Demonstrating ARP Spoofing

## 1. Objective

The objective of this exercise was to understand how Address Resolution Protocol (ARP) spoofing works, inspect Bettercap's ARP spoofing module, and configure a controlled target within an isolated virtual lab.

The exercise also examined the limitations of the current lab environment and why a complete gateway-based Man-in-the-Middle (MITM) demonstration could not be performed.

## 2. What Is ARP?

Address Resolution Protocol (ARP) is used by devices on an IPv4 local network to discover the MAC address associated with another device's IP address.

For example, Kali Linux needs the MAC address of the Windows Server when communicating with it.

- Windows Server IP: `192.168.56.106`
- Windows Server MAC: `08:00:27:07:de:30`

ARP helps Kali discover the MAC address associated with the Windows IP address.

## 3. What Is ARP Spoofing?

ARP spoofing is a technique in which an attacker sends false ARP information to another device.

The intention is to make the victim associate an IP address with an incorrect MAC address.

This can redirect network traffic, interrupt communication, or potentially enable a Man-in-the-Middle attack when the network conditions allow it.

## 4. Tools and Lab Environment

The following tools and devices were used:

| Component | Details |
|---|---|
| Attacker machine | Kali Linux |
| Target machine | Windows Server 2022 |
| ARP testing tool | Bettercap |
| Network mode | VirtualBox Host-Only Adapter |
| Network range | `192.168.56.0/24` |
| Kali IP | `192.168.56.105` |
| Windows Server IP | `192.168.56.106` |

## 5. Inspecting Bettercap's ARP Spoofing Module

Bettercap was started using:

```bash
sudo bettercap -iface eth0
```

The following command displayed the ARP spoofing module's help information:

```text
help arp.spoof
```

The module provides commands and settings for controlling ARP spoofing activities.

Important options examined included:

- `arp.spoof on`: Starts the ARP spoofing module.
- `arp.spoof off`: Stops the ARP spoofing module.
- `arp.spoof.targets`: Specifies the intended target devices.
- `arp.spoof.fullduplex`: Controls whether both sides of a connection are targeted.
- `arp.spoof.internal`: Controls spoofing of local network connections.
- `arp.spoof.skip_restore`: Controls restoration of ARP entries when spoofing stops.

## 6. Restricting the Target

The initial Bettercap configuration showed:

```text
arp.spoof.targets: '<entire subnet>'
```

This meant the default target scope covered the entire subnet.

To restrict the configuration to the Windows Server virtual machine, the following command was entered:

```text
set arp.spoof.targets 192.168.56.106
```

The configuration was checked using:

```text
get arp.spoof.targets
```

Bettercap returned:

```text
arp.spoof.targets: '192.168.56.106'
```

This confirmed that the configured target was restricted to the Windows Server IP address.

## 7. Checking Additional Configuration Settings

The full-duplex setting was checked using:

```text
get arp.spoof.fullduplex
```

Result:

```text
arp.spoof.fullduplex: 'false'
```

The internal spoofing setting was checked using:

```text
get arp.spoof.internal
```

Result:

```text
arp.spoof.internal: 'false'
```

The ARP spoofing module was not activated during this exercise.

## 8. Screenshot Evidence

The following screenshot documents the Bettercap configuration checks:

![Bettercap ARP spoofing module configuration](../screenshots/arp-spoofing-module-configuration.png)

The screenshot shows the target restriction and the inspected configuration settings.

## 9. Lab Limitation

The current Host-Only network contains Kali Linux and Windows Server, together with the host adapter and VirtualBox DHCP endpoint.

However, the network does not have a separate gateway or default route.

A complete gateway-based MITM demonstration requires a suitable gateway and a traffic-forwarding path. These conditions were not available in the current setup.

For this reason, the ARP spoofing module was inspected and configured, but an active gateway-based MITM attack was not performed.

This limitation was documented to ensure that the project accurately represents the practical work completed.

## 10. Security Lessons

This exercise demonstrated several important security principles:

1. ARP is used to associate local IPv4 addresses with MAC addresses.
2. ARP spoofing involves manipulating these IP-to-MAC associations.
3. Unrestricted target settings can expose unintended devices to an attack.
4. Target restrictions are important when conducting authorised security testing.
5. Network isolation helps reduce the risk of affecting external devices.
6. A complete MITM demonstration requires suitable network topology and traffic paths.

## 11. Conclusion

Exercise 4 introduced ARP spoofing and examined the Bettercap ARP spoofing module.

The target configuration was successfully restricted to the Windows Server virtual machine, and the full-duplex and internal spoofing settings were inspected.

Although an active gateway-based MITM demonstration was not performed because the current lab lacked a separate gateway, the exercise provided practical familiarity with Bettercap's configuration and the security risks associated with ARP spoofing.

**Project Author:** Mycolee SecureTech

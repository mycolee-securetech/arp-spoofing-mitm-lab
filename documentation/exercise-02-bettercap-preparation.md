# Exercise 2: Bettercap Installation and Preparation

**Project:** ARP Spoofing and Man-in-the-Middle (MITM) Lab  
**Author:** Mycolee SecureTech

## 1. Objective

The objective of this exercise was to verify Bettercap installation, identify the correct network interface, launch the Bettercap console, inspect its available modules, check active modules, and safely close the session.

## 2. What Is Bettercap?

Bettercap is a network security tool used by cybersecurity professionals to perform network reconnaissance, inspect network activity, and conduct authorized security testing.

In this project, Bettercap will help us understand ARP behaviour and study network security in an isolated virtual environment.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Attacker | Kali Linux |
| Victim | Windows Server 2022 |
| Network interface | eth0 |
| Kali IP address | 192.168.56.105 |
| Network subnet | 192.168.56.0/24 |
| Network mode | VirtualBox Host-Only |
| Tool | Bettercap |
| Version | 2.41.5 |

## 4. Verifying Bettercap Installation

I checked whether Bettercap was installed using:

```bash
bettercap --version
```

**Observed result:**

```text
bettercap v2.41.5 (built for linux amd64 with go1.24.9)
```

This confirmed that Bettercap was already installed, so no additional installation was required.

**Screenshot evidence:**

![Bettercap version](../screenshots/bettercap-version.png)

## 5. Identifying the Network Interface

I used the following command to identify the available network interfaces:

```bash
ip -br addr
```

**Observed result:**

```text
lo    UNKNOWN    127.0.0.1/8 ::1/128
eth0  UP         192.168.56.105/24
```

The `eth0` interface was selected because it was active and connected to the isolated Host-Only network.

**Screenshot evidence:**

![Network interface verification](../screenshots/network-interface-verification.png)

## 6. Starting Bettercap

I launched Bettercap using:

```bash
sudo bettercap -iface eth0
```

The Bettercap console started successfully.

However, it displayed this warning:

```text
Could not detect gateway.
```

### Explanation

This warning occurred because the current Host-Only network has no configured default gateway.

The lab currently contains Kali Linux, Windows Server, and the VirtualBox host adapter. There is no separate gateway or forwarding path in the current setup.

This limitation is important when interpreting the results of later ARP spoofing and MITM exercises.

**Screenshot evidence:**

![Bettercap startup](../screenshots/bettercap-startup.png)

## 7. Inspecting Available Bettercap Modules

I entered the following command inside the Bettercap console:

```text
help
```

This displayed the available commands and modules.

Important modules included:

- `net.probe` — discovers devices on the local network.
- `net.recon` — monitors network discovery information.
- `arp.spoof` — provides ARP spoofing functionality.
- `net.sniff` — captures and observes network traffic.
- `events.stream` — displays events in the Bettercap console.

The modules were available, but they were not automatically activated.

**Screenshot evidence:**

![Bettercap help and available modules](../screenshots/bettercap-help-modules.png)

## 8. Checking Active Modules

I used:

```text
active
```

The output showed:

```text
events.stream (Print events as a continuous stream.)
```

This confirmed that `events.stream` was the only active module.

The following modules remained inactive:

- `net.probe`
- `net.recon`
- `arp.spoof`
- `net.sniff`

No ARP spoofing or packet sniffing was performed during this exercise.

**Screenshot evidence:**

![Bettercap active modules](../screenshots/bettercap-active-modules.png)

## 9. Closing the Bettercap Session

I closed the Bettercap console using:

```text
quit
```

The session was closed safely.

## 10. Findings

The following findings were recorded:

1. Bettercap was already installed on Kali Linux.
2. The installed version was 2.41.5.
3. The correct network interface was `eth0`.
4. Bettercap started successfully.
5. Bettercap could not detect a gateway on the current Host-Only network.
6. Only `events.stream` was active.
7. ARP spoofing and packet sniffing were not activated.

## 11. Security Significance

Before performing network security testing, a cybersecurity analyst should verify installed tools, identify the correct network interface, understand the network configuration, and inspect active modules.

These checks help prevent accidental testing against the wrong network or unauthorized devices.

## 12. Conclusion

Exercise 2 was completed successfully. Bettercap was verified, launched, inspected, and safely closed.

The environment is prepared for Exercise 3: Network Discovery and ARP Baseline.

The absence of a separate gateway remains a documented limitation of the current lab setup.

**Author:** Mycolee SecureTech  
**Cybersecurity Student | SOC Analyst in Training**

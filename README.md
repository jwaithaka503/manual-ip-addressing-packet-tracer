# Manual IP Addressing Packet Tracer Lab

## Project Overview

This project demonstrates the configuration of a basic Local Area Network (LAN) using Cisco Packet Tracer.

Four PCs were connected to a Cisco 2960 switch and configured with manually assigned IPv4 addresses within the same subnet. The lab was designed to practice static IP configuration, subnet masks, local connectivity, and basic network troubleshooting.

## Objectives

- Build a basic LAN using Cisco Packet Tracer.
- Connect four PCs to a Cisco 2960 switch.
- Manually assign IPv4 addresses.
- Configure subnet masks.
- Verify IP configurations.
- Test connectivity between network devices.
- Examine ARP and MAC address tables.
- Practice basic network troubleshooting.

## Network Topology

The network consists of:

- 4 PCs
- 1 Cisco 2960 switch
- 4 Copper Straight-Through Ethernet cables

All four PCs are connected to a single switch and belong to the same IPv4 subnet.

## Network Diagram

Insert a screenshot of the completed network topology here.

![Network Topology](screenshots/Network-Topology.png)

## IP Addressing Scheme

| Device | IPv4 Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 |
| PC1 | 192.168.10.11 | 255.255.255.0 |
| PC2 | 192.168.10.12 | 255.255.255.0 |
| PC3 | 192.168.10.13 | 255.255.255.0 |

**Network Address:** 192.168.10.0/24

**Default Gateway:** Not configured

**DNS Server:** Not configured

All devices were assigned unique static IPv4 addresses within the same subnet. A default gateway was not required because the PCs were communicating within the same local network.

## Equipment and Tools

- Cisco Packet Tracer
- Cisco 2960 Switch
- Four PCs
- Copper Straight-Through Ethernet cables

## Implementation

### Step 1: Create the Network Topology

1. Open Cisco Packet Tracer.
2. Add four PCs to the workspace.
3. Add a Cisco 2960 switch.
4. Arrange the devices to create a basic LAN.

### Step 2: Connect the Devices

Connect each PC to the switch using Copper Straight-Through Ethernet cables.

| Device | PC Interface | Switch Interface |
|---|---|---|
| PC0 | FastEthernet0 | FastEthernet0/1 |
| PC1 | FastEthernet0 | FastEthernet0/2 |
| PC2 | FastEthernet0 | FastEthernet0/3 |
| PC3 | FastEthernet0 | FastEthernet0/4 |

### Step 3: Configure Static IPv4 Addresses

Each PC was manually configured through the Desktop tab and IP Configuration interface.

The following IPv4 addresses were assigned:

- PC0: 192.168.10.10
- PC1: 192.168.10.11
- PC2: 192.168.10.12
- PC3: 192.168.10.13

Each device was configured with the subnet mask:

`255.255.255.0`

No default gateway or DNS server was configured for this lab.

### Step 4: Verify IP Configurations

The IP configurations were verified using the Command Prompt on each PC.

Command used:

```bash
ipconfig
```

The output was checked to confirm the correct IPv4 addresses and subnet masks.

### Step 5: Test Network Connectivity

Connectivity between PCs was tested using the `ping` command.

Examples:

```bash
ping 192.168.10.11
```

```bash
ping 192.168.10.12
```

```bash
ping 192.168.10.13
```

Successful ping responses confirmed connectivity between devices on the LAN.

### Step 6: Examine the ARP Table

The following command was used to examine learned IP-to-MAC address mappings:

```bash
arp -a
```

This provided insight into how devices identify other devices on the local network.

### Step 7: Examine the Switch MAC Address Table

The Cisco switch CLI was accessed to examine learned MAC addresses.

Commands used:

```bash
enable
show mac address-table
```

The output was used to observe the MAC addresses learned by the switch and their associated interfaces.

### Step 8: Perform Troubleshooting Exercises

Troubleshooting exercises included:

- Testing duplicate IP address assignments.
- Modifying subnet masks.
- Assigning an IP address from a different subnet.
- Testing connectivity after changing configurations.

The `ping`, `ipconfig`, and `arp -a` commands were used to investigate connectivity and addressing issues.

## Commands Used

| Command | Purpose |
|---|---|
| `ipconfig` | Displays IP configuration information |
| `ping` | Tests connectivity between devices |
| `arp -a` | Displays the ARP table |
| `show mac address-table` | Displays MAC addresses learned by the switch |

## Key Concepts Learned

- Local Area Networks (LANs)
- Ethernet connectivity
- Cisco switching
- IPv4 addressing
- Static IP address configuration
- Subnet masks
- ARP
- MAC addresses
- ICMP and ping
- Network troubleshooting

## Lessons Learned

This lab provided practical experience manually assigning IPv4 addresses to multiple devices connected to a Cisco switch.

It reinforced the importance of unique IP addresses, subnet masks, and proper addressing configurations when establishing local network connectivity.

The troubleshooting exercises also demonstrated how addressing errors, duplicate IP addresses, and incorrect subnet masks can affect network communication.

## Project Files

- `static-ip-lan.pkt` – Cisco Packet Tracer network simulation.
- `screenshots/` – Screenshots documenting the network topology, configurations, and testing.

## Future Improvements

Future networking labs will expand on this project by introducing:

- DHCP configuration.
- Router configuration.
- Multiple subnets.
- VLANs.
- Inter-VLAN routing.
- Wireless networking.
- Network security.
- Advanced troubleshooting.

---

**Lab Status:** Completed

**Software:** Cisco Packet Tracer

**Lab Status:** Completed

**Software:** Cisco Packet Tracer

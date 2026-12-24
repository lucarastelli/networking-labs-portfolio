
# Enterprise Network Mega Lab

## Project Overview

The Enterprise Network Mega Lab is a comprehensive Cisco Packet Tracer laboratory covering multiple CCNA configuration and networking topics within an integrated enterprise network infrastructure.

The original laboratory was created by **Jeremy's IT Lab** as part of its CCNA training program.

I completed the laboratory independently, implementing the required configurations and documenting the technologies, network architecture and verification procedures.

The simulated infrastructure consists of two interconnected office environments, a redundant core network and centralized Internet connectivity.

## Network Topology

The network is organized into three main architectural layers:

- **Core Layer:** Two multilayer switches providing redundant Layer 3 connectivity.
- **Distribution Layer:** Redundant distribution switches handling inter-VLAN routing, gateway redundancy and routing connectivity.
- **Access Layer:** Access switches connecting end devices, IP phones, wireless access points and servers.

The infrastructure includes two office environments:

- **Office A:** PCs, IP phones and wireless clients.
- **Office B:** PCs, IP phones and server infrastructure.

![Enterprise Network Mega Lab Topology](topology/mega-lab-topology.png)

## Project Navigation

Explore the main components of the project:

| Section | Description |
|---|---|
| [Technical Documentation](documentation/) | Implementation details, configuration procedures and verification results for all nine lab sections. |
| [Device Configurations](configurations/) | Cisco IOS running configurations organized by Core, Distribution and Access layers. |
| [Verification Evidence](evidence/) | Screenshots and command outputs documenting selected configuration and operational checks. |
| [Network Topology](topology/mega-lab-topology.png) | Complete enterprise network topology. |

## Technologies Implemented

### 01. Initial Device Configuration

- Hostname configuration
- Local authentication
- Password encryption
- Console and VTY access configuration

### 02. VLANs and Layer 2 Switching

- VLANs and VLAN segmentation
- VTPv2
- 802.1Q trunking
- Native VLAN configuration
- DTP control
- Layer 2 EtherChannel
- PAgP and LACP
- Access port configuration

### 03. Layer 3 Switching and Redundancy

- IPv4 addressing and subnetting
- Inter-VLAN routing
- Layer 3 EtherChannel
- HSRPv2
- First-hop redundancy

### 04. Spanning Tree Protocol

- Rapid PVST+
- Root Bridge election
- STP priority configuration
- PortFast
- BPDU Guard

### 05. Routing

- OSPFv2
- Single-area OSPF (Area 0)
- Router ID configuration
- Passive interfaces
- Static routing
- Floating static routes
- Default route propagation

### 06. Network Services and Management

- DHCP and DHCP relay
- DNS
- NTP
- SNMP
- Syslog
- FTP
- SSH
- Static NAT
- Dynamic PAT
- LLDP

### 07. Network Security

- Standard ACLs
- Extended ACLs
- Port Security
- DHCP Snooping
- Dynamic ARP Inspection (DAI)

### 08. IPv6

- IPv6 addressing
- IPv6 routing
- EUI-64
- Static IPv6 default routes
- Recursive and fully specified routes

### 09. Wireless Networking

- Wireless LAN Controller (WLC)
- Lightweight Access Points (LWAP)
- Dynamic interfaces
- WLAN configuration
- WPA2-PSK
- AES encryption

## Implementation and Verification

This repository documents my practical implementation of the laboratory.

Each technical section includes relevant implementation details, configuration information and verification procedures.

The documentation covers:

- Configuration objectives.
- Relevant Cisco IOS commands.
- Implementation notes.
- Verification commands and outputs.
- Connectivity and redundancy tests.
- Troubleshooting observations, where applicable.

The documentation distinguishes between configuration activities and successfully verified results.

## Lab Environment

| Component | Description |
|---|---|
| Simulation Platform | Cisco Packet Tracer |
| Laboratory | Jeremy's IT Lab MEGA Lab |
| Network Architecture | Three-tier enterprise network |
| Office Environments | Two |
| Routing Protocol | OSPFv2 |
| Gateway Redundancy | HSRPv2 |
| Layer 2 Redundancy | EtherChannel and Rapid PVST+ |
| Network Security | ACLs and Layer 2 Security |
| Wireless Management | Cisco WLC and LWAP |

## Learning Objectives

This laboratory provides hands-on practice with:

- Configuring an integrated enterprise network.
- Implementing Layer 2 and Layer 3 switching.
- Designing redundant network paths and default gateways.
- Configuring dynamic routing and static route failover.
- Deploying centralized network services.
- Implementing network access security mechanisms.
- Configuring IPv4 and IPv6 connectivity.
- Managing wireless infrastructure.

## Credits and References

**Original Lab Creator:** Jeremy's IT Lab

The original MEGA Lab is part of Jeremy's IT Lab CCNA training materials.

**Original Video:**

[CCNA MEGA Lab – Jeremy's IT Lab](https://www.youtube.com/watch?v=2p7-MluKAgE)

**YouTube Channel:**

[Jeremy's IT Lab](https://www.youtube.com/@JeremysITLab)

Credit for the original laboratory activity, requirements and instructional material belongs to Jeremy's IT Lab.

This repository contains my independent implementation and technical documentation. It is an educational portfolio project and is not affiliated with or endorsed by Jeremy's IT Lab.

## Disclaimer

This laboratory was implemented in a simulated environment using Cisco Packet Tracer.

Some features and behaviors may be subject to Packet Tracer simulation limitations and may differ from real Cisco hardware implementations.

This project is intended for educational and professional portfolio purposes.


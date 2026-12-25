
# 03 – IP Addressing, Layer 3 EtherChannel and HSRP

## Overview

This section documents IPv4 addressing, Layer 3 switching, DHCP relay and first-hop redundancy across the enterprise network.

The Core and Distribution multilayer switches provide Layer 3 forwarding and inter-VLAN routing. A Layer 3 EtherChannel connects CSW1 and CSW2 using PAgP, while HSRPv2 provides redundant default gateways across both office environments.

The Distribution switches also relay DHCP requests to R1, which provides the DHCP services for the network.

## Quick Navigation

| Section | Description |
|---|---|
| [Router R1 IP Configuration](#1-router-r1-ip-configuration) | Router interface addressing |
| [IPv4 Routing on Multilayer Switches](#2-ipv4-routing-on-multilayer-switches) | Layer 3 forwarding configuration |
| [Layer 3 EtherChannel](#3-layer-3-etherchannel--csw1-and-csw2) | Core switch routed EtherChannel |
| [Core Switch IP Addressing](#4-core-switch-ip-addressing) | Core network addressing |
| [Distribution Switch IP Addressing](#5-distribution-switch-ip-addressing) | Distribution network addressing |
| [Server IP Addressing](#6-server-ip-addressing) | Server network configuration |
| [Access Switch Management IP Addressing](#7-access-switch-management-ip-addressing) | Management VLAN addressing |
| [DHCP Relay Configuration](#8-dhcp-relay-configuration) | Centralized DHCP forwarding |
| [HSRP Gateway Redundancy](#9-hsrpv2-gateway-redundancy) | Virtual gateways and redundancy |
| [Unused Interface Shutdown](#10-unused-interface-shutdown) | Administrative shutdown of unused ports |
| [Verification](#11-verification) | Verification commands and objectives |
| [Implementation Notes](#implementation-notes) | Network design and redundancy considerations |
| [Related Documentation](#related-documentation) | Project documentation and configurations |

## Configuration Objectives

The following technologies and configurations are covered:

- IPv4 interface addressing and subnetting.
- Loopback interface configuration.
- IPv4 routing on multilayer switches.
- Layer 3 EtherChannel using PAgP.
- DHCP relay using `ip helper-address`.
- Management VLAN addressing.
- HSRPv2 gateway redundancy.
- HSRP Active and Standby role assignment.
- Interface shutdown for unused ports.

## 1. Router R1 IP Configuration

The following IPv4 addresses are configured on R1:

| Interface | IP Address | Configuration |
|---|---|---|
| GigabitEthernet0/0 | 10.0.0.33/30 | Static |
| GigabitEthernet0/1 | 10.0.0.37/30 | Static |
| GigabitEthernet0/0/0 | DHCP | DHCP client |
| GigabitEthernet0/1/0 | DHCP | DHCP client |
| Loopback0 | 10.0.0.76/32 | Static |

Example configuration:

```cisco
interface GigabitEthernet0/0
 ip address 10.0.0.33 255.255.255.252
 no shutdown

interface GigabitEthernet0/1
 ip address 10.0.0.37 255.255.255.252
 no shutdown

interface Loopback0
 ip address 10.0.0.76 255.255.255.255
```

The two Internet-facing interfaces are configured as DHCP clients.

## 2. IPv4 Routing on Multilayer Switches

IPv4 routing must be enabled on all Core and Distribution switches.

```cisco
ip routing
```

This enables Layer 3 forwarding between VLAN interfaces and routed physical or logical interfaces.

## 3. Layer 3 EtherChannel – CSW1 and CSW2

A Layer 3 EtherChannel connects CSW1 and CSW2.

The implementation uses:

- Port-channel1.
- PAgP (Port Aggregation Protocol).
- `desirable` negotiation mode on both switches.
- Routed physical member interfaces.
- A routed Port-channel interface.

### EtherChannel Addressing

| Device | Interface | IP Address |
|---|---|---|
| CSW1 | Port-channel1 | 10.0.0.41/30 |
| CSW2 | Port-channel1 | 10.0.0.42/30 |

### Configuration Example – CSW1

```cisco
interface range GigabitEthernet1/0/2-3
 no switchport
 channel-group 1 mode desirable

interface Port-channel1
 no switchport
 ip address 10.0.0.41 255.255.255.252
 no shutdown
```

### Configuration Example – CSW2

```cisco
interface range GigabitEthernet1/0/2-3
 no switchport
 channel-group 1 mode desirable

interface Port-channel1
 no switchport
 ip address 10.0.0.42 255.255.255.252
 no shutdown
```

Both switches use PAgP desirable mode to actively negotiate EtherChannel formation.

The physical member interfaces are configured as routed ports using `no switchport`. The IP address is assigned to the logical Port-channel interface.

## 4. Core Switch IP Addressing

The following addresses are configured on the Core switches.

### CSW1

| Interface | IP Address |
|---|---|
| GigabitEthernet1/0/1 | 10.0.0.34/30 |
| Port-channel1 | 10.0.0.41/30 |
| GigabitEthernet1/1/1 | 10.0.0.45/30 |
| GigabitEthernet1/1/2 | 10.0.0.49/30 |
| GigabitEthernet1/1/3 | 10.0.0.53/30 |
| GigabitEthernet1/1/4 | 10.0.0.57/30 |
| Loopback0 | 10.0.0.77/32 |

### CSW2

| Interface | IP Address |
|---|---|
| GigabitEthernet1/0/1 | 10.0.0.38/30 |
| Port-channel1 | 10.0.0.42/30 |
| GigabitEthernet1/1/1 | 10.0.0.61/30 |
| GigabitEthernet1/1/2 | 10.0.0.65/30 |
| GigabitEthernet1/1/3 | 10.0.0.69/30 |
| GigabitEthernet1/1/4 | 10.0.0.73/30 |
| Loopback0 | 10.0.0.78/32 |

## 5. Distribution Switch IP Addressing

The following addresses are configured on the Distribution switches.

### Office A

| Device | Interface | IP Address |
|---|---|---|
| DSW-A1 | GigabitEthernet1/1/1 | 10.0.0.46/30 |
| DSW-A1 | GigabitEthernet1/1/2 | 10.0.0.62/30 |
| DSW-A1 | Loopback0 | 10.0.0.79/32 |
| DSW-A2 | GigabitEthernet1/1/1 | 10.0.0.50/30 |
| DSW-A2 | GigabitEthernet1/1/2 | 10.0.0.66/30 |
| DSW-A2 | Loopback0 | 10.0.0.80/32 |

### Office B

| Device | Interface | IP Address |
|---|---|---|
| DSW-B1 | GigabitEthernet1/1/1 | 10.0.0.54/30 |
| DSW-B1 | GigabitEthernet1/1/2 | 10.0.0.70/30 |
| DSW-B1 | Loopback0 | 10.0.0.81/32 |
| DSW-B2 | GigabitEthernet1/1/1 | 10.0.0.58/30 |
| DSW-B2 | GigabitEthernet1/1/2 | 10.0.0.74/30 |
| DSW-B2 | Loopback0 | 10.0.0.82/32 |

## 6. Server IP Addressing

SRV1 uses the following static IPv4 configuration:

| Parameter | Value |
|---|---|
| IP Address | 10.5.0.4 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.5.0.1 |

The default gateway is the HSRPv2 virtual IP address for Office B's Server VLAN (VLAN 30).

## 7. Access Switch Management IP Addressing

Each Access switch uses a management SVI in VLAN 99.

### Office A

| Device | VLAN | Management IP | Default Gateway |
|---|---:|---|---|
| ASW-A1 | 99 | 10.0.0.4/28 | 10.0.0.1 |
| ASW-A2 | 99 | 10.0.0.5/28 | 10.0.0.1 |
| ASW-A3 | 99 | 10.0.0.6/28 | 10.0.0.1 |

### Office B

| Device | VLAN | Management IP | Default Gateway |
|---|---:|---|---|
| ASW-B1 | 99 | 10.0.0.20/28 | 10.0.0.17 |
| ASW-B2 | 99 | 10.0.0.21/28 | 10.0.0.17 |
| ASW-B3 | 99 | 10.0.0.22/28 | 10.0.0.17 |

The default gateways are the HSRPv2 virtual IP addresses configured on the respective Distribution switches.

## 8. DHCP Relay Configuration

R1 provides DHCP services for the network. The Distribution switches relay DHCP requests from their VLAN interfaces to R1.

The configured DHCP relay destination is R1's Loopback0 address:

```cisco
ip helper-address 10.0.0.76
```

This command is configured on the relevant VLAN interfaces of the Distribution switches.

The relay function allows clients in different VLANs to reach the centralized DHCP server without requiring a separate DHCP server in each subnet.

## 9. HSRPv2 Gateway Redundancy

HSRPv2 provides first-hop redundancy by presenting a virtual IP address to devices in each subnet.

The two Distribution switches in each office share gateway responsibilities. One switch operates as the HSRP Active device, while the other remains Standby.

The Active device is configured with a priority of 105, five points above the default priority of 100, and preemption is enabled. The Standby device retains the default priority of 100.

### Office A – HSRP Configuration

| VLAN | Subnet | HSRP Group | Virtual IP | DSW-A1 | DSW-A2 | Active |
|---|---|---:|---|---|---|---|
| 99 – Management | 10.0.0.0/28 | 1 | 10.0.0.1 | 10.0.0.2 | 10.0.0.3 | DSW-A1 |
| 10 – PCs | 10.1.0.0/24 | 2 | 10.1.0.1 | 10.1.0.2 | 10.1.0.3 | DSW-A1 |
| 20 – Phones | 10.2.0.0/24 | 3 | 10.2.0.1 | 10.2.0.2 | 10.2.0.3 | DSW-A2 |
| 40 – Wi-Fi | 10.6.0.0/24 | 4 | 10.6.0.1 | 10.6.0.2 | 10.6.0.3 | DSW-A2 |

### Office B – HSRP Configuration

| VLAN | Subnet | HSRP Group | Virtual IP | DSW-B1 | DSW-B2 | Active |
|---|---|---:|---|---|---|---|
| 99 – Management | 10.0.0.16/28 | 1 | 10.0.0.17 | 10.0.0.18 | 10.0.0.19 | DSW-B1 |
| 10 – PCs | 10.3.0.0/24 | 2 | 10.3.0.1 | 10.3.0.2 | 10.3.0.3 | DSW-B1 |
| 20 – Phones | 10.4.0.0/24 | 3 | 10.4.0.1 | 10.4.0.2 | 10.4.0.3 | DSW-B2 |
| 30 – Servers | 10.5.0.0/24 | 4 | 10.5.0.1 | 10.5.0.2 | 10.5.0.3 | DSW-B2 |

### HSRP Role Distribution

The Active gateway role is intentionally distributed between the two Distribution switches in each office:

- DSW-A1 and DSW-B1 are Active for Management and PC VLANs.
- DSW-A2 and DSW-B2 are Active for Phone and Wi-Fi/Server VLANs.

This arrangement distributes default-gateway responsibilities across the redundant Distribution switches.

The corresponding Rapid PVST+ Root Bridge placement is documented separately in [04 – Rapid Spanning Tree Protocol](04-rapid-spanning-tree-protocol.md).

## 10. Unused Interface Shutdown

Unused physical interfaces on the Core and Distribution switches are administratively disabled.

```cisco
interface GigabitEthernet1/0/24
 shutdown
```

The actual interfaces selected for shutdown depend on each device's topology and port assignments.

This reduces the risk of unauthorized devices connecting through unused switch ports.

## 11. Verification

The following Cisco IOS commands can be used to verify IPv4 addressing, Layer 3 connectivity, EtherChannel formation and HSRP operation.

### IPv4 Addressing and Routing

```cisco
show ip interface brief
show ip route
show running-config
```

### Layer 3 EtherChannel

```cisco
show etherchannel summary
show pagp neighbor
```

### HSRPv2

```cisco
show standby brief
show standby
```

### Verification Objectives

- Confirm interface IP addressing and operational status.
- Verify Loopback interface configuration.
- Confirm IPv4 routing is enabled.
- Verify Layer 3 EtherChannel formation and PAgP negotiation.
- Check routed connectivity between Core and Distribution switches.
- Verify HSRPv2 group membership.
- Confirm the expected Active and Standby devices.
- Check virtual IP addresses and configured priorities.
- Confirm DHCP relay configuration on the relevant VLAN interfaces.

These commands provide configuration and operational checks. Successful command output should be evaluated separately from the presence of configuration statements in running-config files.

## Implementation Notes

The network uses HSRPv2 to provide redundant default gateways across both office environments.

The Layer 3 EtherChannel between CSW1 and CSW2 aggregates two routed physical links into a single logical interface using PAgP.

DHCP relay is configured on the Distribution switch VLAN interfaces, forwarding client requests to R1 at 10.0.0.76.

HSRP gateway responsibilities are balanced between the Distribution switches. Rapid PVST+ Root Bridge placement is addressed in the following documentation section to align Layer 2 and Layer 3 forwarding paths.

## Related Documentation

- [Project Overview](../README.md)
- [VLANs, Layer 2 Switching and EtherChannel](02-vlans-layer2-etherchannel.md)
- [Rapid Spanning Tree Protocol](04-rapid-spanning-tree-protocol.md)
- [Static and Dynamic Routing](05-ospf-and-static-routing.md)
- [Core Switch Configurations](../configurations/core/README.md)
- [Distribution Switch Configurations](../configurations/distribution/README.md)
- [Network Configuration Index](../configurations/README.md)

## Reference

Original laboratory: Jeremy's IT Lab – CCNA MEGA Lab.

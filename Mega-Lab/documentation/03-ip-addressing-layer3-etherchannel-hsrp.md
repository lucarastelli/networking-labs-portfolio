
# 03 – IP Addressing, Layer 3 EtherChannel and HSRP

## Overview

This section covers IPv4 addressing, Layer 3 switching and first-hop redundancy across the enterprise network.

The infrastructure uses multilayer switches to provide inter-VLAN routing and HSRPv2 to maintain gateway availability in both office environments.

A Layer 3 EtherChannel connects the two core switches, providing redundant connectivity between them.

## Configuration Objectives

The following technologies and configurations are covered:

- IPv4 interface addressing.
- Loopback interface configuration.
- Layer 3 EtherChannel.
- IPv4 routing on multilayer switches.
- Management VLAN addressing.
- HSRPv2 gateway redundancy.
- Active and Standby router configuration.
- Interface shutdown for unused ports.

## 1. Router R1 IP Configuration

Configure the following interfaces on R1:

| Interface | IP Address | Configuration |
|---|---|---|
| G0/0/0 | DHCP | DHCP client |
| G0/1/0 | DHCP | DHCP client |
| G0/0 | 10.0.0.33/30 | Static |
| G0/1 | 10.0.0.37/30 | Static |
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

The two Internet-facing interfaces must be configured as DHCP clients.

## 2. IPv4 Routing on Multilayer Switches

Enable IPv4 routing on all Core and Distribution switches.

```cisco
ip routing
```

This enables Layer 3 forwarding between VLANs and routed interfaces.

## 3. Layer 3 EtherChannel – CSW1 and CSW2

Configure a Layer 3 EtherChannel between the two Core switches.

Requirements:

- PortChannel1.
- Cisco-proprietary PAgP protocol.
- Both switches must actively negotiate EtherChannel formation.
- Configure the PortChannel as a routed interface.

| Device | Interface | IP Address |
|---|---|---|
| CSW1 | PortChannel1 | 10.0.0.41/30 |
| CSW2 | PortChannel1 | 10.0.0.42/30 |

Example configuration:

```cisco
interface range GigabitEthernet1/0/1-2
 no switchport
 channel-group 1 mode desirable

interface Port-channel1
 no switchport
 ip address 10.0.0.41 255.255.255.252
 no shutdown
```

The IP address on CSW2 must be configured as `10.0.0.42/30`.

## 4. Core Switch IP Addressing

Configure the following addresses on the Core switches.

### CSW1

| Interface | IP Address |
|---|---|
| G1/0/1 | 10.0.0.34/30 |
| G1/1/1 | 10.0.0.45/30 |
| G1/1/2 | 10.0.0.49/30 |
| G1/1/3 | 10.0.0.53/30 |
| G1/1/4 | 10.0.0.57/30 |
| Loopback0 | 10.0.0.77/32 |

### CSW2

| Interface | IP Address |
|---|---|
| G1/0/1 | 10.0.0.38/30 |
| G1/1/1 | 10.0.0.61/30 |
| G1/1/2 | 10.0.0.65/30 |
| G1/1/3 | 10.0.0.69/30 |
| G1/1/4 | 10.0.0.73/30 |
| Loopback0 | 10.0.0.78/32 |

Disable all unused interfaces on both Core switches.

## 5. Distribution Switch IP Addressing

Configure the following routed interface addresses and loopbacks.

### Office A

| Device | Interface | IP Address |
|---|---|---|
| DSW-A1 | G1/1/1 | 10.0.0.46/30 |
| DSW-A1 | G1/1/2 | 10.0.0.62/30 |
| DSW-A1 | Loopback0 | 10.0.0.79/32 |
| DSW-A2 | G1/1/1 | 10.0.0.50/30 |
| DSW-A2 | G1/1/2 | 10.0.0.66/30 |
| DSW-A2 | Loopback0 | 10.0.0.80/32 |

### Office B

| Device | Interface | IP Address |
|---|---|---|
| DSW-B1 | G1/1/1 | 10.0.0.54/30 |
| DSW-B1 | G1/1/2 | 10.0.0.70/30 |
| DSW-B1 | Loopback0 | 10.0.0.81/32 |
| DSW-B2 | G1/1/1 | 10.0.0.58/30 |
| DSW-B2 | G1/1/2 | 10.0.0.74/30 |
| DSW-B2 | Loopback0 | 10.0.0.82/32 |

Disable all unused interfaces on Distribution switches.

## 6. Server IP Configuration

Configure SRV1 with the following static IPv4 settings:

| Parameter | Value |
|---|---|
| IPv4 Address | 10.5.0.4 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.5.0.1 |

## 7. Access Switch Management IP Configuration

Configure the management SVI on VLAN 99 for each Access switch.

| Device | Management IP | Subnet |
|---|---|---|
| ASW-A1 | 10.0.0.4 | 10.0.0.0/28 |
| ASW-A2 | 10.0.0.5 | 10.0.0.0/28 |
| ASW-A3 | 10.0.0.6 | 10.0.0.0/28 |
| ASW-B1 | 10.0.0.20 | 10.0.0.16/28 |
| ASW-B2 | 10.0.0.21 | 10.0.0.16/28 |
| ASW-B3 | 10.0.0.22 | 10.0.0.16/28 |

Configure the appropriate subnet's first usable address as the default gateway.

## 8. HSRPv2 Configuration

Configure HSRPv2 on the Distribution switches to provide redundant default gateways for the VLANs in both offices.

The HSRP Active router must have its priority increased by 5 above the default priority, and preemption must be enabled.

### Office A

| VLAN | Subnet | VIP | DSW-A1 | DSW-A2 | Active |
|---|---|---|---|---|---|
| 99 – Management | 10.0.0.0/28 | 10.0.0.1 | 10.0.0.2 | 10.0.0.3 | DSW-A1 |
| 10 – PCs | 10.1.0.0/24 | 10.1.0.1 | 10.1.0.2 | 10.1.0.3 | DSW-A1 |
| 20 – Phones | 10.2.0.0/24 | 10.2.0.1 | 10.2.0.2 | 10.2.0.3 | DSW-A2 |
| 40 – Wi-Fi | 10.6.0.0/24 | 10.6.0.1 | 10.6.0.2 | 10.6.0.3 | DSW-A2 |

HSRP groups:

- VLAN 99: Group 1.
- VLAN 10: Group 2.
- VLAN 20: Group 3.
- VLAN 40: Group 4.

### Office B

| VLAN | Subnet | VIP | DSW-B1 | DSW-B2 | Active |
|---|---|---|---|---|---|
| 99 – Management | 10.0.0.16/28 | 10.0.0.17 | 10.0.0.18 | 10.0.0.19 | DSW-B1 |
| 10 – PCs | 10.3.0.0/24 | 10.3.0.1 | 10.3.0.2 | 10.3.0.3 | DSW-B1 |
| 20 – Phones | 10.4.0.0/24 | 10.4.0.1 | 10.4.0.2 | 10.4.0.3 | DSW-B2 |
| 30 – Servers | 10.5.0.0/24 | 10.5.0.1 | 10.5.0.2 | 10.5.0.3 | DSW-B2 |

HSRP groups:

- VLAN 99: Group 1.
- VLAN 10: Group 2.
- VLAN 20: Group 3.
- VLAN 30: Group 4.

## Verification

The following commands can be used to verify IPv4 addressing, Layer 3 connectivity and HSRP operation:

```cisco
show ip interface brief
show ip route
show etherchannel summary
show standby brief
show standby
show running-config
```

Verification objectives:

- Confirm interface IP addressing and operational status.
- Verify loopback interface configuration.
- Confirm Layer 3 EtherChannel formation.
- Check routed connectivity between Core and Distribution switches.
- Verify HSRPv2 group membership.
- Confirm the expected Active and Standby routers.
- Check virtual IP addresses and configured priorities.

## Implementation Notes

The network uses HSRPv2 to provide redundant default gateways across both office environments.

The Active gateway distribution is intentionally balanced between the two Distribution switches:

- DSW-A1 and DSW-B1 are Active for Management and PC VLANs.
- DSW-A2 and DSW-B2 are Active for Phone and Wi-Fi/Server VLANs.

This arrangement distributes gateway responsibilities across the redundant Distribution switches.

## Reference

Original laboratory: Jeremy's IT Lab – CCNA MEGA Lab.



# 02 – VLANs and Layer 2 EtherChannel

## Overview

This section covers Layer 2 network segmentation, switching redundancy and VLAN distribution across the two office environments of the Enterprise Network Mega Lab.

VLANs provide logical network segmentation based on device roles and services. Layer 2 EtherChannel aggregates physical links between Distribution switches to provide increased bandwidth and link redundancy.

VTPv2 is used to distribute VLAN information within each office, while 802.1Q trunks carry the required VLAN traffic between Access and Distribution switches.

## Quick Navigation

| Section | Description |
|---|---|
| [Layer 2 EtherChannel](#1-layer-2-etherchannel) | PAgP and LACP configuration |
| [Trunk Configuration](#2-trunk-configuration) | 802.1Q trunks and VLAN settings |
| [VTPv2 Configuration](#3-vtpv2-configuration) | VTP domains and operating modes |
| [VLAN Creation and Distribution](#4-vlan-creation-and-distribution) | VLAN segmentation and propagation |
| [Access Port Configuration](#5-access-port-configuration) | End-device port assignments |
| [WLC1 Connectivity](#6-wlc1-connectivity) | Wireless controller trunk configuration |
| [Unused Interface Shutdown](#7-unused-interface-shutdown) | Administrative shutdown of unused ports |
| [Verification](#8-verification) | Verification commands and objectives |
| [Implementation Notes](#implementation-notes) | Design considerations and configuration notes |
| [Related Documentation](#related-documentation) | Project documentation and configurations |

## Configuration Objectives

The following technologies and configurations were implemented:

- Layer 2 EtherChannel using PAgP and LACP.
- 802.1Q trunk configuration.
- Native VLAN configuration.
- Dynamic Trunking Protocol (DTP) disabled on relevant interfaces.
- VTP version 2 and domain configuration.
- VLAN creation and propagation.
- Access port assignment.
- Wireless LAN Controller connectivity.
- Administrative shutdown of unused interfaces.

## 1. Layer 2 EtherChannel

Layer 2 EtherChannel was configured between the Distribution switches in each office.

Both physical interfaces participating in each channel were configured to actively negotiate EtherChannel formation.

### Office A – PAgP

A Layer 2 EtherChannel named `Port-channel1` connects DSW-A1 and DSW-A2.

Configuration details:

- Protocol: PAgP (Cisco proprietary).
- Negotiation mode: `desirable` on both switches.
- Member interfaces: `GigabitEthernet1/0/4-5`.

Example configuration:

```cisco
interface range GigabitEthernet1/0/4-5
 channel-group 1 mode desirable
```

### Office B – LACP

A Layer 2 EtherChannel named `Port-channel1` connects DSW-B1 and DSW-B2.

Configuration details:

- Protocol: LACP (open standard).
- Negotiation mode: `active` on both switches.
- Member interfaces: `GigabitEthernet1/0/4-5`.

Example configuration:

```cisco
interface range GigabitEthernet1/0/4-5
 channel-group 1 mode active
```

The logical Port-channel interface is configured as a trunk, carrying the VLANs required by the corresponding office.

## 2. Trunk Configuration

All Access-to-Distribution links, including the logical EtherChannel interfaces, are configured as 802.1Q trunks.

The following settings apply:

- Trunk mode explicitly configured.
- DTP negotiation disabled using `switchport nonegotiate`.
- Native VLAN set to VLAN 1000.
- Allowed VLANs restricted to the VLANs required by each office.

### Office A

Allowed VLANs:

| VLAN ID | Purpose |
|---|---|
| 10 | PCs |
| 20 | Phones |
| 40 | Wi-Fi |
| 99 | Management |

Trunk configuration:

```cisco
switchport mode trunk
switchport trunk native vlan 1000
switchport trunk allowed vlan 10,20,40,99
switchport nonegotiate
```

### Office B

Allowed VLANs:

| VLAN ID | Purpose |
|---|---|
| 10 | PCs |
| 20 | Phones |
| 30 | Servers |
| 99 | Management |

Trunk configuration:

```cisco
switchport mode trunk
switchport trunk native vlan 1000
switchport trunk allowed vlan 10,20,30,99
switchport nonegotiate
```

The allowed VLAN list is applied according to the office in which each trunk operates.

## 3. VTPv2 Configuration

VTP version 2 is used to distribute VLAN information within each office.

The VTP domain name is:

```text
JeremysITLab
```

Both Distribution switches in each office operate in VTP Server mode. The Access switches operate in VTP Client mode and participate in the corresponding VTP domain.

### Office A

- VTP Servers: DSW-A1 and DSW-A2.
- VTP Clients: ASW-A1, ASW-A2 and ASW-A3.

### Office B

- VTP Servers: DSW-B1 and DSW-B2.
- VTP Clients: ASW-B1, ASW-B2 and ASW-B3.

The Access switches were verified using:

```cisco
show vtp status
```

The verification covers:

- VTP version 2.
- Domain name `JeremysITLab`.
- VTP operating mode Client.
- VLAN database and configuration revision.

**VTP Verification Evidence**

Operational verification screenshots for all six Access switches are available in the [Access Switch Verification Evidence](../evidence/access/README.md).

The exported running-configuration files do not display the VTP client command. The operational `show vtp status` outputs provide separate evidence of the observed VTP version, domain and operating mode.

## 4. VLAN Creation and Distribution

VLANs were created on the Distribution switches and distributed through VTP within each office.

### Office A VLANs

| VLAN ID | VLAN Name | Purpose |
|---|---|---|
| 10 | PCs | User workstations |
| 20 | Phones | IP phones |
| 40 | Wi-Fi | Wireless network |
| 99 | Management | Network device management |

### Office B VLANs

| VLAN ID | VLAN Name | Purpose |
|---|---|---|
| 10 | PCs | User workstations |
| 20 | Phones | IP phones |
| 30 | Servers | Server network |
| 99 | Management | Network device management |

VLAN creation and propagation can be inspected using:

```cisco
show vlan brief
show vtp status
```

## 5. Access Port Configuration

Access switch interfaces were manually configured according to the connected end devices.

Access mode was explicitly configured, and DTP was disabled on the relevant access interfaces.

### Port Assignments

| Device | Switch | Interface | Configuration |
|---|---|---|---|
| LWAP1 | ASW-A1 | Fa0/1 | Access VLAN 99 |
| LWAP2 | ASW-B1 | Fa0/1 | Access VLAN 99 |
| IP Phone1 | ASW-A2 | Fa0/1 | Data VLAN 10, Voice VLAN 20 |
| IP Phone2 | ASW-A3 | Fa0/1 | Data VLAN 10, Voice VLAN 20 |
| IP Phone3 | ASW-B2 | Fa0/1 | Data VLAN 10, Voice VLAN 20 |
| SRV1 | ASW-B3 | Fa0/1 | Access VLAN 30 |

Example access port configuration:

```cisco
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport nonegotiate
```

For IP phone connections, the voice VLAN is additionally configured:

```cisco
switchport voice vlan 20
```

The Lightweight Access Points operate without FlexConnect, as required by the original laboratory instructions.

## 6. WLC1 Connectivity

The WLC1 connection is configured on ASW-A1, interface `FastEthernet0/2`.

The interface operates as a trunk and supports the Wi-Fi and Management VLANs.

Configuration:

```cisco
interface FastEthernet0/2
 switchport trunk native vlan 99
 switchport trunk allowed vlan 40,99
 switchport mode trunk
 switchport nonegotiate
```

VLAN configuration:

- VLAN 99 – Management, native and untagged.
- VLAN 40 – Wi-Fi, tagged.

DTP is explicitly disabled on the interface.

## 7. Unused Interface Shutdown

Unused interfaces on the Access and Distribution switches were administratively disabled.

On the Access switches, unused FastEthernet interfaces were shut down.

On the Distribution switches, unused GigabitEthernet interfaces were also administratively disabled.

Example:

```cisco
interface range GigabitEthernet1/0/6-24
 shutdown
```

Interface ranges must correspond to the actual unused ports on each device.

This configuration prevents unused interfaces from remaining operational.

## 8. Verification

The following commands can be used to verify the Layer 2 configuration.

### VLAN and VTP Verification

```cisco
show vlan brief
show vtp status
```

### Trunk Verification

```cisco
show interfaces trunk
show interfaces switchport
```

### EtherChannel Verification

```cisco
show etherchannel summary
```

### Interface Status

```cisco
show interfaces status
```

Verification objectives:

- Confirm VLAN creation and propagation.
- Verify VTP version, domain membership and operating modes.
- Confirm trunk operation and allowed VLAN lists.
- Verify native VLAN configuration.
- Confirm EtherChannel formation and negotiation.
- Check access port VLAN assignments.
- Verify that unused interfaces are administratively disabled.

## Implementation Notes

The laboratory uses different EtherChannel negotiation protocols in the two office environments:

- Office A: PAgP, with both switches configured in desirable mode.
- Office B: LACP, with both switches configured in active mode.

Both EtherChannel interfaces are configured as Layer 2 trunks.

VLAN 1000 is used as the native VLAN on the Access-to-Distribution trunks and EtherChannel interfaces. The WLC1 connection is a separate trunk with VLAN 99 as its native VLAN, as required by the wireless controller connectivity design.

Both Distribution switches in each office operate in VTP Server mode. The Access switches operate in VTP Client mode. VTP operational verification screenshots are maintained separately from the exported running configurations.

## Related Documentation

- [Main Project README](../README.md)
- [Device Configurations](../configurations/README.md)
- [Distribution Switch Configurations](../configurations/distribution/README.md)
- [Access Switch Configurations](../configurations/access/README.md)
- [Verification Evidence Index](../evidence/README.md)
- [Access Switch Verification Evidence](../evidence/access/README.md)

## Reference

Original laboratory: Jeremy's IT Lab – CCNA MEGA Lab.

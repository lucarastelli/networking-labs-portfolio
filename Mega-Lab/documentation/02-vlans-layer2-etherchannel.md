
# 02 – VLANs and Layer 2 EtherChannel

## Overview

This section covers Layer 2 network segmentation and switching redundancy across the two office environments.

VLANs are used to separate network traffic according to device roles, while EtherChannel provides aggregated links between distribution switches.

VTPv2 is used to distribute VLAN information across the switching infrastructure.

## Configuration Objectives

The following technologies and configurations are covered:

- VLAN creation and segmentation.
- Layer 2 EtherChannel configuration.
- PAgP and LACP negotiation.
- 802.1Q trunk configuration.
- Native VLAN configuration.
- DTP control.
- VTPv2 domain configuration.
- Access port assignment.
- Wireless LAN Controller connectivity.
- Unused port shutdown.

## 1. Layer 2 EtherChannel

### Office A – PAgP

Configure a Layer 2 EtherChannel named PortChannel1 between DSW-A1 and DSW-A2.

Requirements:

- Use Cisco-proprietary PAgP.
- Configure both switches to actively negotiate EtherChannel formation using the desirable mode.

Example configuration:

```cisco
interface range GigabitEthernet1/0/1-2
 channel-group 1 mode desirable
```

### Office B – LACP

Configure a Layer 2 EtherChannel named PortChannel1 between DSW-B1 and DSW-B2.

Requirements:

- Use the open-standard LACP protocol.
- Configure both switches to actively negotiate EtherChannel formation using the active mode.

Example configuration:

```cisco
interface range GigabitEthernet1/0/1-2
 channel-group 1 mode active
```

The physical interface ranges must match the actual connections in the topology.

## 2. Trunk Configuration

Configure all links between Access and Distribution switches, including EtherChannels, as 802.1Q trunk links.

Requirements:

- Explicitly disable DTP.
- Configure VLAN 1000 as the native VLAN.
- Allow only the required VLANs on each trunk.

### Office A

Allowed VLANs:

- VLAN 10 – PCs
- VLAN 20 – Phones
- VLAN 40 – Wi-Fi
- VLAN 99 – Management

### Office B

Allowed VLANs:

- VLAN 10 – PCs
- VLAN 20 – Phones
- VLAN 30 – Servers
- VLAN 99 – Management

Example configuration:

```cisco
interface GigabitEthernet1/0/1
 switchport mode trunk
 switchport trunk native vlan 1000
 switchport trunk allowed vlan 10,20,40,99
 switchport nonegotiate
```

The allowed VLAN list must be adapted to the relevant office.

## 3. VTPv2 Configuration

Configure one Distribution switch in each office as a VTPv2 server.

Requirements:

- VTP version 2.
- Domain name: `JeremysITLab`.
- Configure all Access switches as VTP clients.
- Verify that the remaining switches join the correct VTP domain.

Office A:
- VTP Server: One Distribution switch.
- VTP Clients: ASW-A1, ASW-A2 and ASW-A3.

Office B:
- VTP Server: One Distribution switch.
- VTP Clients: ASW-B1, ASW-B2 and ASW-B3.

## 4. VLAN Creation and Assignment

Create the following VLANs on one Distribution switch in each office.

### Office A VLANs

| VLAN ID | Name |
|---|---|
| 10 | PCs |
| 20 | Phones |
| 40 | Wi-Fi |
| 99 | Management |

### Office B VLANs

| VLAN ID | Name |
|---|---|
| 10 | PCs |
| 20 | Phones |
| 30 | Servers |
| 99 | Management |

VLAN information must propagate through VTP.

## 5. Access Port Configuration

Configure the Access switch ports according to the connected devices.

| Device | VLAN |
|---|---|
| PCs | 10 |
| IP Phones | 20 |
| SRV1 | 30 |
| LWAPs | Configuration according to the WLC connectivity requirements |

Requirements:

- Manually configure access mode.
- Explicitly disable DTP.
- LWAPs must not use FlexConnect.

Example:

```cisco
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport nonegotiate
```

Adapt the VLAN assignment to each connected device.

## 6. WLC1 Connection

Configure the ASW-A1 connection to WLC1.

Requirements:

- Support the Wi-Fi and Management VLANs.
- Management VLAN 99 must be untagged.
- Wi-Fi VLAN 40 must be supported.
- Disable DTP.

## 7. Unused Interfaces

Administratively disable all unused ports on Access and Distribution switches.

Example:

```cisco
interface range FastEthernet0/10-24
 shutdown
```

Interface ranges must be adapted to the actual unused ports on each device.

## Verification

The following commands can be used to verify the Layer 2 configuration:

```cisco
show vlan brief
show interfaces trunk
show interfaces switchport
show etherchannel summary
show pagp neighbor
show lacp neighbor
show vtp status
show interfaces status
```

Verification objectives:

- Confirm VLAN creation and propagation.
- Verify VTP domain membership and switch roles.
- Confirm trunk operation and allowed VLAN lists.
- Verify native VLAN configuration.
- Confirm EtherChannel formation and negotiation.
- Check access port VLAN assignments.
- Verify that unused interfaces are administratively disabled.

## Implementation Notes

The laboratory uses different EtherChannel negotiation protocols in the two office environments:

- Office A: PAgP (desirable/desirable).
- Office B: LACP (active/active).

VTPv2 provides centralized VLAN distribution within each office, while trunk configuration enables the required VLANs to traverse the switching infrastructure.

## Reference

Original laboratory: Jeremy's IT Lab – CCNA MEGA Lab.


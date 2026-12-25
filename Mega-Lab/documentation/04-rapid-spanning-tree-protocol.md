
# 04 – Rapid Spanning Tree Protocol

## Overview

This section documents the implementation of Rapid Per-VLAN Spanning Tree Plus (Rapid PVST+) across the Access and Distribution layers of the enterprise network.

Rapid PVST+ provides Layer 2 loop prevention and rapid spanning-tree convergence while maintaining an independent spanning-tree instance for each VLAN.

The STP Root Bridge placement is aligned with the HSRP Active gateway distribution. This design helps keep Layer 2 forwarding paths consistent with the Layer 3 default-gateway paths.

PortFast and BPDU Guard are configured on end-host interfaces, including the connection between ASW-A1 and WLC1.

## Quick Navigation

| Section | Description |
|---|---|
| [Rapid PVST+ Configuration](#1-rapid-pvst-configuration) | Spanning-tree mode configuration |
| [Root Bridge Priority Configuration](#2-root-bridge-priority-configuration) | Root Bridge election and priority assignments |
| [PortFast Configuration](#3-portfast-configuration) | Edge-port configuration |
| [BPDU Guard Configuration](#4-bpdu-guard-configuration) | Layer 2 edge-port protection |
| [WLC1 Connection](#5-wlc1-connection) | PortFast and BPDU Guard on the WLC trunk |
| [Verification](#6-verification) | Verification commands and objectives |
| [Implementation Notes](#implementation-notes) | STP and HSRP design alignment |
| [Related Documentation](#related-documentation) | Project documentation and configurations |
| [Reference](#reference) | Original laboratory source |

## Configuration Objectives

The following requirements are covered:

- Enable Rapid PVST+ on all Access and Distribution switches.
- Configure STP Root Bridge priorities for the required VLANs.
- Align Root Bridge placement with HSRP Active gateway placement.
- Configure the HSRP Standby Distribution Switch as the secondary Root Bridge.
- Configure PortFast on ports connected to end devices.
- Enable BPDU Guard on end-host interfaces.
- Apply PortFast and BPDU Guard to the WLC1 connection.

## 1. Rapid PVST+ Configuration

Rapid PVST+ is enabled on all Access and Distribution switches.

```cisco
configure terminal
spanning-tree mode rapid-pvst
```

This enables Rapid PVST+ as the spanning-tree mode across the switching infrastructure.

The configuration is present on all six Access Switches and all four Distribution Switches.

## 2. Root Bridge Priority Configuration

The Root Bridge for each VLAN is configured to match the Distribution Switch operating as the HSRP Active gateway for that VLAN.

The corresponding HSRP Standby switch is configured with the next higher STP priority.

### STP Priority Assignment

| Role | STP Priority |
|---|---:|
| Root Bridge (HSRP Active) | 0 |
| Secondary Root Bridge (HSRP Standby) | 4096 |

Lower STP priority values are preferred during the Root Bridge election. Priority 0 is the lowest configurable value, while 4096 is the next available priority increment.

### Office A

| VLAN | Purpose | HSRP Active | Root Bridge | HSRP Standby | Standby Priority |
|---|---|---|---|---|---:|
| 99 | Management | DSW-A1 | DSW-A1 | DSW-A2 | 4096 |
| 10 | PCs | DSW-A1 | DSW-A1 | DSW-A2 | 4096 |
| 20 | Phones | DSW-A2 | DSW-A2 | DSW-A1 | 4096 |
| 40 | Wi-Fi | DSW-A2 | DSW-A2 | DSW-A1 | 4096 |

### Office B

| VLAN | Purpose | HSRP Active | Root Bridge | HSRP Standby | Standby Priority |
|---|---|---|---|---|---:|
| 99 | Management | DSW-B1 | DSW-B1 | DSW-B2 | 4096 |
| 10 | PCs | DSW-B1 | DSW-B1 | DSW-B2 | 4096 |
| 20 | Phones | DSW-B2 | DSW-B2 | DSW-B1 | 4096 |
| 30 | Servers | DSW-B2 | DSW-B2 | DSW-B1 | 4096 |

### Distribution Switch Priority Configuration

The following table summarizes the configured STP priorities on each Distribution Switch.

| Device | Priority 0 – Root Bridge VLANs | Priority 4096 – Secondary VLANs |
|---|---|---|
| DSW-A1 | 10, 99 | 20, 40 |
| DSW-A2 | 20, 40 | 10, 99 |
| DSW-B1 | 10, 99 | 20, 30 |
| DSW-B2 | 20, 30 | 10, 99 |

### Configuration Examples

On the Root Bridge switch:

```cisco
spanning-tree vlan 10,99 priority 0
```

On the corresponding Standby switch:

```cisco
spanning-tree vlan 10,99 priority 4096
```

The VLAN list must be adapted to the intended Root Bridge placement on each Distribution Switch.

## 3. PortFast Configuration

PortFast is enabled on Access Switch interfaces connected to end devices.

It allows edge ports to transition directly to the forwarding state without waiting for the normal spanning-tree listening and learning process.

Example:

```cisco
interface FastEthernet0/1
 spanning-tree portfast
```

PortFast is configured on the appropriate end-device interfaces across the six Access Switches.

## 4. BPDU Guard Configuration

BPDU Guard is enabled on end-host interfaces to protect the Layer 2 topology.

If an interface configured with BPDU Guard receives a BPDU, the switch places the interface into an error-disabled state.

Example:

```cisco
interface FastEthernet0/1
 spanning-tree bpduguard enable
```

BPDU Guard is applied to the required end-device interfaces.

## 5. WLC1 Connection

The interface connecting ASW-A1 to WLC1 also uses PortFast and BPDU Guard, as required by the laboratory.

The connection is configured as a trunk, so PortFast is enabled in trunk mode.

```cisco
interface FastEthernet0/2
 spanning-tree portfast trunk
 spanning-tree bpduguard enable
```

This configuration applies edge-port behavior to the WLC1 trunk connection.

## 6. Verification

The following Cisco IOS commands can be used to verify Rapid PVST+, Root Bridge election, STP priorities and edge-port protections.

### Rapid PVST+ Status

```cisco
show spanning-tree summary
show running-config
```

### Root Bridge and VLAN Information

```cisco
show spanning-tree
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree vlan 30
show spanning-tree vlan 40
show spanning-tree vlan 99
```

### PortFast and BPDU Guard

```cisco
show spanning-tree interface FastEthernet0/1 detail
show running-config
```

Use the appropriate interface identifier for the device being inspected.

### Verification Objectives

- Confirm Rapid PVST+ is enabled.
- Verify the Root Bridge for each required VLAN.
- Confirm the expected STP priority values.
- Check that Root Bridge placement matches the HSRP Active gateway.
- Verify PortFast configuration on end-host interfaces.
- Confirm BPDU Guard is enabled on the required interfaces.
- Verify PortFast trunk and BPDU Guard on the WLC1 connection.

The configuration files document the configured settings. Operational command output should be used to confirm the actual spanning-tree state and Root Bridge election.

## Implementation Notes

The STP Root Bridge placement follows the HSRP Active gateway distribution.

This alignment helps maintain consistent Layer 2 and Layer 3 forwarding paths and reduces unnecessary traffic traversal between Distribution Switches.

The HSRP Active Distribution Switch is configured with STP priority 0, while the corresponding Standby switch uses priority 4096.

PortFast and BPDU Guard provide faster edge-port connectivity and additional Layer 2 protection.

## Related Documentation

- [Project Overview](../README.md)
- [VLANs and Layer 2 EtherChannel](02-vlans-layer2-etherchannel.md)
- [IP Addressing, Layer 3 EtherChannel and HSRP](03-ip-addressing-layer3-etherchannel-hsrp.md)
- [Network Configuration Index](../configurations/README.md)
- [Distribution Switch Configurations](../configurations/distribution/README.md)
- [Access Switch Configurations](../configurations/access/README.md)

### Distribution Switch Running Configurations

- [DSW-A1](../configurations/distribution/DSW-A1-running-config.txt)
- [DSW-A2](../configurations/distribution/DSW-A2-running-config.txt)
- [DSW-B1](../configurations/distribution/DSW-B1-running-config.txt)
- [DSW-B2](../configurations/distribution/DSW-B2-running-config.txt)

### Access Switch Running Configurations

- [ASW-A1](../configurations/access/ASW-A1-running-config.txt)
- [ASW-A2](../configurations/access/ASW-A2-running-config.txt)
- [ASW-A3](../configurations/access/ASW-A3-running-config.txt)
- [ASW-B1](../configurations/access/ASW-B1-running-config.txt)
- [ASW-B2](../configurations/access/ASW-B2-running-config.txt)
- [ASW-B3](../configurations/access/ASW-B3-running-config.txt)

## Reference

Original laboratory: Jeremy's IT Lab – CCNA MEGA Lab.

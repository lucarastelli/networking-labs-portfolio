
# 04 – Rapid Spanning Tree Protocol

## Overview

This section covers the implementation of Rapid Per-VLAN Spanning Tree Plus (Rapid PVST+) across the enterprise switching infrastructure.

Rapid PVST+ provides Layer 2 loop prevention and rapid spanning-tree convergence while maintaining an independent spanning-tree instance for each VLAN.

The Root Bridge placement is aligned with the HSRP Active gateway distribution to optimize Layer 2 and Layer 3 traffic paths.

## Configuration Objectives

The following requirements are covered:

- Enable Rapid PVST+ on all Access and Distribution switches.
- Configure STP Root Bridge priorities for the required VLANs.
- Align Root Bridge placement with HSRP Active gateway placement.
- Configure PortFast on all ports connected to end hosts.
- Enable BPDU Guard on all end-host access ports.
- Apply PortFast and BPDU Guard to the WLC1 connection.

## 1. Rapid PVST+ Configuration

Enable Rapid PVST+ on all Access and Distribution switches.

```cisco
configure terminal
spanning-tree mode rapid-pvst
```

This enables Rapid PVST+ as the spanning-tree mode across the switching infrastructure.

## 2. Root Bridge Priority Configuration

The Root Bridge for each VLAN must be the same Distribution switch that operates as the HSRP Active gateway for that VLAN.

The HSRP Standby switch must have the next higher STP priority.

Lower STP priority values are preferred during Root Bridge election.

### STP Priority Assignment

| Role | STP Priority |
|---|---:|
| Root Bridge (HSRP Active) | 0 |
| Secondary Root Bridge (HSRP Standby) | 4096 |

### Office A

| VLAN | HSRP Active | Root Bridge | HSRP Standby |
|---|---|---|---|
| 99 – Management | DSW-A1 | DSW-A1 | DSW-A2 |
| 10 – PCs | DSW-A1 | DSW-A1 | DSW-A2 |
| 20 – Phones | DSW-A2 | DSW-A2 | DSW-A1 |
| 40 – Wi-Fi | DSW-A2 | DSW-A2 | DSW-A1 |

### Office B

| VLAN | HSRP Active | Root Bridge | HSRP Standby |
|---|---|---|---|
| 99 – Management | DSW-B1 | DSW-B1 | DSW-B2 |
| 10 – PCs | DSW-B1 | DSW-B1 | DSW-B2 |
| 20 – Phones | DSW-B2 | DSW-B2 | DSW-B1 |
| 30 – Servers | DSW-B2 | DSW-B2 | DSW-B1 |

### Configuration Examples

On the Root Bridge switch:

```cisco
spanning-tree vlan 10,99 priority 0
```

On the corresponding Standby switch:

```cisco
spanning-tree vlan 10,99 priority 4096
```

Adapt the VLAN list according to the required Root Bridge placement on each Distribution switch.

Apply the same priority assignment consistently across both office environments.

## 3. PortFast Configuration

Enable PortFast on all Access switch ports connected to end hosts.

This allows edge ports to transition rapidly to the forwarding state without waiting for the normal spanning-tree convergence process.

Example:

```cisco
interface FastEthernet0/1
 spanning-tree portfast
```

PortFast must be configured on the appropriate end-host access interfaces.

## 4. BPDU Guard Configuration

Enable BPDU Guard on all Access switch ports connected to end hosts.

This protects the Layer 2 topology by placing a port into an error-disabled state if it receives a BPDU.

Example:

```cisco
interface FastEthernet0/1
 spanning-tree bpduguard enable
```

BPDU Guard must be enabled on the required end-host access interfaces.

## 5. WLC1 Connection

The switch interface connecting ASW-A1 to WLC1 must also have PortFast and BPDU Guard enabled, as required by the laboratory.

Apply the configuration directly under the relevant interface:

```cisco
interface GigabitEthernet1/0/1
 spanning-tree portfast
 spanning-tree bpduguard enable
```

Use the actual interface connected to WLC1.

## Verification

The following commands can be used to verify the spanning-tree configuration:

```cisco
show spanning-tree
show spanning-tree summary
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree vlan 30
show spanning-tree vlan 40
show spanning-tree vlan 99
show running-config
```

Verification objectives:

- Confirm Rapid PVST+ is enabled.
- Verify the Root Bridge for each VLAN.
- Confirm the expected Root Bridge priorities.
- Check that Root Bridge placement matches the HSRP Active gateway.
- Verify PortFast configuration on end-host ports.
- Confirm BPDU Guard is enabled on the required interfaces.

## Implementation Notes

The STP Root Bridge placement follows the HSRP Active gateway distribution.

This design helps maintain consistent Layer 2 and Layer 3 forwarding paths and reduces unnecessary traffic traversal between Distribution switches.

PortFast and BPDU Guard provide faster edge-port connectivity and additional Layer 2 protection.

## Reference

Original laboratory: Jeremy's IT Lab – CCNA MEGA Lab.


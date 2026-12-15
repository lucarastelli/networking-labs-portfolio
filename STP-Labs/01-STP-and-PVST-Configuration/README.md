
# STP and PVST+ Configuration

## Overview

This lab focuses on Spanning Tree Protocol (STP) and Per-VLAN Spanning Tree Plus (PVST+) configuration and verification in a switched network environment.

The objective was to understand how STP prevents Layer 2 loops, elects Root Bridges, assigns port roles, and maintains a loop-free topology while providing redundant paths.

## Network Topology

The lab consists of three interconnected switches arranged in a triangle topology, with one PC connected to each switch.

- SwitchA
- SwitchB
- SwitchC
- PC1, PC2 and PC3

![Network Topology](screenshots/network-topology.png)

## Technologies and Concepts

- Spanning Tree Protocol (STP)
- Per-VLAN Spanning Tree Plus (PVST+)
- Root Bridge election
- Bridge ID and priority
- Root, Designated and Alternate port roles
- Forwarding and Blocking states
- STP path cost
- STP convergence
- PortFast
- BPDU Guard
- VLAN-specific STP configuration

## 1. STP Root Bridge Election

The initial STP election was verified using:

`show spanning-tree vlan 1`

SwitchA was elected as the Root Bridge for VLAN 1.

![SwitchA Root Bridge](screenshots/stp-root-bridge-switchA.png)

![SwitchB STP](screenshots/stp-root-bridge-switchB.png)

![SwitchC STP](screenshots/stp-root-bridge-switchC.png)

## 2. STP Port Roles and States

The lab examined Root, Designated and Alternate port roles, as well as Forwarding and Blocking states.

The topology was also tested after changing STP priorities and path costs to observe the resulting behavior.

## 3. PortFast and BPDU Guard

PortFast and BPDU Guard were configured on SwitchB FastEthernet0/4.

```cisco
interface FastEthernet0/4
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
```

Verification commands:

```cisco
show running-config interface fastEthernet 0/4
show spanning-tree interface fastEthernet 0/4
show interfaces status
```

![PortFast and BPDU Guard Configuration](screenshots/stp-portfast-bpduguard-switchB.png)

![STP Interface Details](screenshots/stp-portfast-bpduguard-detail-switchB.png)

![SwitchB Interface Status](screenshots/stp-interface-status-switchB.png)

## 4. PVST+ and Multiple VLANs

PVST+ maintains a separate spanning-tree instance for each VLAN.

The following Root Bridge distribution was configured and verified:

| VLAN | Root Bridge | Configured Priority |
|---|---|---:|
| VLAN 1 | SwitchA | Default |
| VLAN 10 | SwitchB | 4096 |
| VLAN 20 | SwitchC | 4096 |

SwitchB configuration:

```cisco
spanning-tree vlan 10 priority 4096
```

SwitchC configuration:

```cisco
spanning-tree vlan 20 priority 4096
```

### PVST+ Summary

![PVST Summary](screenshots/stp-pvst-summary-switchA.png.png)

### VLAN 10 Verification

![VLAN 10 SwitchA](screenshots/stp-pvst-vlan10-switchA.png)

![VLAN 10 SwitchB](screenshots/stp-pvst-vlan10-switchB.png)

![VLAN 10 SwitchC](screenshots/stp-pvst-vlan10-switchC.png)

### VLAN 20 Verification

![VLAN 20 SwitchA](screenshots/stp-pvst-vlan20-switchA.png.png)

![VLAN 20 SwitchB](screenshots/stp-pvst-vlan20-switchB.png)

![VLAN 20 SwitchC](screenshots/stp-pvst-vlan20-switchC.png)

## 5. Verification Commands

```cisco
show spanning-tree vlan 1
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree summary
show spanning-tree interface fastEthernet 0/4
show interfaces status
show running-config
```

## Key Learnings

- Understood how STP elects a Root Bridge using Bridge ID.
- Learned how bridge priority influences Root Bridge election.
- Identified Root, Designated and Alternate port roles.
- Observed how STP prevents Layer 2 switching loops.
- Examined the impact of changing STP path costs.
- Configured PortFast and BPDU Guard on an access port.
- Understood how PVST+ maintains independent STP instances for different VLANs.
- Configured different Root Bridges for VLAN 10 and VLAN 20.

## Tools

- Boson NetSim
- Cisco IOS CLI

## Project Files

- `configurations/` – SwitchA, SwitchB and SwitchC configurations.
- `screenshots/` – Network topology, STP verification and PVST+ results.


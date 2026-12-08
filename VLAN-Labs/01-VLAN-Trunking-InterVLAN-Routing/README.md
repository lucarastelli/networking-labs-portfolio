
# VLAN Trunking and Inter-VLAN Routing

## 1. Project Overview

This project demonstrates the configuration of VLAN segmentation, IEEE 802.1Q trunk links, and Inter-VLAN Routing using a Cisco Router-on-a-Stick architecture.

The lab was implemented using Boson NetSim.

## 2. Objectives

- Create and configure VLANs.
- Assign switch access ports to the appropriate VLANs.
- Configure 802.1Q trunk links.
- Implement Router-on-a-Stick.
- Configure router subinterfaces.
- Verify connectivity between different VLANs.
- Disable unused switch interfaces.

## 3. Network Topology


![Network Topology](screenshots/network-topology.png)

The network consists of:

- 1 Cisco Router (Router1)
- 2 Layer 2 Switches (Switch1 and Switch2)
- 4 End devices (PC1, PC2, PC3 and PC4)

### Network Connections

| Connection | Interface |
|---|---|
| Router1 - Switch1 | Fa0/0 - Fa0/1 |
| Switch1 - Switch2 | Fa0/2 - Fa0/1 |
| PC1 - Switch1 | Fa0/3 |
| PC2 - Switch1 | Fa0/4 |
| PC3 - Switch2 | Fa0/3 |
| PC4 - Switch2 | Fa0/4 |

## 4. VLAN Configuration

Two VLANs were created:

| VLAN ID | VLAN Name | Network |
|---|---|---|
| 10 | Accounting | 192.168.10.0/24 |
| 20 | Marketing | 192.168.20.0/24 |

### Switch Port Assignment

| Switch | Interface | Mode | VLAN |
|---|---|---|---|
| Switch1 | Fa0/3 | Access | 10 |
| Switch1 | Fa0/4 | Access | 20 |
| Switch2 | Fa0/3 | Access | 10 |
| Switch2 | Fa0/4 | Access | 20 |

## 5. IP Addressing

| Device | IP Address | Default Gateway |
|---|---|---|
| PC1 | 192.168.10.10/24 | 192.168.10.1 |
| PC2 | 192.168.20.10/24 | 192.168.20.1 |
| PC3 | 192.168.10.20/24 | 192.168.10.1 |
| PC4 | 192.168.20.20/24 | 192.168.20.1 |

### Router Subinterfaces

| Interface | Encapsulation | IP Address |
|---|---|---|
| Fa0/0.10 | 802.1Q VLAN 10 | 192.168.10.1/24 |
| Fa0/0.20 | 802.1Q VLAN 20 | 192.168.20.1/24 |

## 6. Trunk Configuration

802.1Q trunk links were configured between:

- Router1 and Switch1.
- Switch1 and Switch2.

The trunk links carry traffic belonging to VLAN 10 and VLAN 20.

## 7. Verification and Testing

The following commands were used to verify the configuration:

**Switches**
- `show vlan brief`
- `show interfaces trunk`

**Router**
- `show ip interface brief`

**Connectivity**

ICMP connectivity was tested from PC1 to the other end devices.

| Destination | Result |
|---|---|
| PC2 - 192.168.20.10 | Successful |
| PC3 - 192.168.10.20 | Successful |
| PC4 - 192.168.20.20 | Successful |

All ping tests completed successfully with 0% packet loss.

### Verification Screenshots

**Switch1 - VLAN and Trunk Verification**

![Switch1 Verification](screenshots/vlan-trunk-verification-switch1.png)

**Switch2 - VLAN and Trunk Verification**

![Switch2 Verification](screenshots/vlan-trunk-verification-switch2.png)

**Router1 - Inter-VLAN Routing Verification**

![Router1 Verification](screenshots/router-intervlan-verification.png)

**PC1 - Connectivity Tests**

![Connectivity Tests](screenshots/connectivity-tests.png)

## 8. Security and Best Practices

- Unused switch interfaces were administratively disabled.
- Access ports were assigned to specific VLANs.
- Trunk links were explicitly configured.
- Network segmentation was implemented to separate broadcast domains.

## 9. Key Learnings

- VLAN creation and management.
- Access and trunk port configuration.
- IEEE 802.1Q encapsulation.
- Router-on-a-Stick implementation.
- Inter-VLAN communication.
- Network verification and troubleshooting.

## 10. Tools Used

- Boson NetSim
- Cisco IOS CLI

## 11. Project Files

- `configurations/` - Device configurations.
- `screenshots/` - Network topology and verification results.

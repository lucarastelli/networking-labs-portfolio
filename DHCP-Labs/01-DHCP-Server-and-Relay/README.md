
# DHCP Server and DHCP Relay Across Multiple Networks

## Project Overview

This lab demonstrates the implementation of a centralized DHCP infrastructure serving multiple IPv4 networks.

A centralized DHCP server is configured on Router1 to dynamically assign IP addresses and network parameters to clients across three different VLANs.

DHCP Relay is implemented on Router2 and Router3 using the `ip helper-address` command, allowing DHCP requests from remote networks to reach the centralized server.

OSPF is used to provide dynamic routing between the routers.

## Objectives

- Configure a centralized DHCP server.
- Create multiple DHCP pools for different IPv4 networks.
- Configure excluded IP address ranges.
- Implement DHCP Relay on remote routers.
- Configure PCs as DHCP clients.
- Verify DHCP address allocation and network parameters.
- Understand how DHCP broadcasts are forwarded across different networks.

## Network Topology

![Network Topology](screenshots/network-topology.png)

The topology consists of:

- 3 Cisco routers
- 3 Cisco switches
- 3 PCs
- 3 separate VLANs (100, 200 and 300)
- 1 centralized DHCP server hosted on Router1

## IP Addressing

| Device | Interface | IP Address |
|---|---|---|
| Router1 | Loopback0 | 1.1.1.1/32 |
| Router1 | Fa0/0 | 10.10.10.1/24 |
| Router1 | Fa0/1 | 203.0.113.1/30 |
| Router1 | S0/0 | 203.0.113.5/30 |
| Router2 | Loopback0 | 2.2.2.2/32 |
| Router2 | Fa0/0 | 203.0.113.2/30 |
| Router2 | Fa0/1 | 10.10.20.1/24 |
| Router3 | Loopback0 | 3.3.3.3/32 |
| Router3 | S0/0 | 203.0.113.6/30 |
| Router3 | Fa0/1 | 10.10.30.1/24 |
| Switch1 | VLAN 100 SVI | 10.10.10.2/24 |
| Switch2 | VLAN 200 SVI | 10.10.20.2/24 |
| Switch3 | VLAN 300 SVI | 10.10.30.2/24 |

### VLAN and DHCP Addressing

| VLAN | Network | Default Gateway | DHCP Client |
|---|---|---|---|
| VLAN 100 | 10.10.10.0/24 | 10.10.10.1 | PC1: 10.10.10.3 |
| VLAN 200 | 10.10.20.0/24 | 10.10.20.1 | PC2: 10.10.20.3 |
| VLAN 300 | 10.10.30.0/24 | 10.10.30.1 | PC3: 10.10.30.3 |

## DHCP Server Configuration

Router1 acts as the centralized DHCP server.

Three DHCP pools were configured:

- `vlan100`
- `vlan200`
- `vlan300`

Each pool provides:
- Network address and subnet mask
- Default gateway
- DNS server
- Domain name
- DHCP lease duration

Static addresses assigned to router interfaces and switch management interfaces were excluded from DHCP allocation.

### DHCP Verification

**DHCP Bindings**

![DHCP Bindings](screenshots/dhcp-bindings.png)

**DHCP Pools**

![DHCP Pools](screenshots/dhcp-pools.png)

## DHCP Relay Configuration

DHCP clients initially communicate using broadcast messages. Since routers do not forward DHCP broadcasts by default, DHCP Relay is required for remote networks.

Router2 forwards DHCP requests to Router1:

```cisco
interface FastEthernet0/1
 ip address 10.10.20.1 255.255.255.0
 ip helper-address 203.0.113.1
```

![Router2 DHCP Relay](screenshots/router2-dhcp-relay.png)

Router3 forwards DHCP requests to Router1:

```cisco
interface FastEthernet0/1
 ip address 10.10.30.1 255.255.255.0
 ip helper-address 203.0.113.5
```

![Router3 DHCP Relay](screenshots/router3-dhcp-relay.png)

## DHCP Client Verification

All three PCs successfully obtained their network configuration dynamically.

**PC1 – VLAN 100**

![PC1 DHCP Verification](screenshots/pc1-dhcp-verification.png)

**PC2 – VLAN 200**

![PC2 DHCP Verification](screenshots/pc2-dhcp-verification.png)

**PC3 – VLAN 300**

![PC3 DHCP Verification](screenshots/pc3-dhcp-verification.png)

## Routing

OSPF process 100 was configured on all three routers in Area 0 to provide dynamic routing between the different network segments.

## Key Learnings

- Configuring a centralized DHCP server.
- Managing multiple DHCP pools.
- Excluding static IP addresses from DHCP allocation.
- Understanding DHCP broadcast behavior.
- Configuring DHCP Relay using `ip helper-address`.
- Distributing IP addressing information across remote networks.
- Verifying DHCP leases and client configuration.
- Integrating DHCP services with OSPF routing.

## Technologies and Tools

- Cisco IOS
- Boson NetSim
- DHCP
- DHCP Relay
- IPv4
- VLANs
- OSPF

## Project Files

- [Device Configurations](configurations/)
- [Screenshots](screenshots/)


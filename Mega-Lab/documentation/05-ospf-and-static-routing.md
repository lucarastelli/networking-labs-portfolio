
# 05 – Static and Dynamic Routing

## Overview

This section covers the implementation of OSPFv2 and static routing across the enterprise network.

OSPF is deployed as the dynamic routing protocol between R1 and all Core and Distribution switches.

The infrastructure uses a single OSPF area (Area 0), with manually configured Router IDs matching the Loopback0 interface addresses.

Passive interfaces are configured on Loopback0 and the appropriate Distribution switch SVIs to prevent unnecessary OSPF neighbor relationships.

All physical routed links between OSPF neighbors use the point-to-point network type to eliminate DR/BDR elections.

The Layer 3 EtherChannel between CSW1 and CSW2 retains its default OSPF network type, as required by the laboratory.

Static default routes provide Internet connectivity through R1, including a floating static route for WAN redundancy.

## Configuration Objectives

The following requirements are covered:

- Configure OSPFv2 using Process ID 1.
- Use Area 0 across the OSPF domain.
- Manually configure Router IDs to match Loopback0 addresses.
- Enable OSPF on all required Layer 3 interfaces.
- Use exact interface IP addresses in OSPF network statements on Core and Distribution switches.
- Configure OSPF directly under the interfaces on R1.
- Advertise Loopback0 interfaces through OSPF.
- Configure Loopback0 as a passive interface.
- Configure Distribution switch user VLAN SVIs as passive interfaces, excluding Management VLAN 99.
- Configure physical OSPF links as point-to-point.
- Retain the default OSPF network type on the Layer 3 EtherChannel between CSW1 and CSW2.
- Configure primary and floating IPv4 static default routes on R1.
- Advertise the default route into the OSPF domain.

## 1. OSPF Process and Router ID Configuration

OSPF Process ID 1 is configured on all seven routing devices.

Each device uses its Loopback0 IP address as its manually configured OSPF Router ID.

### Router ID Assignment

| Device | Loopback0 IP Address | OSPF Area |
|---|---|---|
| R1 | 10.0.0.76 | 0 |
| CSW1 | 10.0.0.77 | 0 |
| CSW2 | 10.0.0.78 | 0 |
| DSW-A1 | 10.0.0.79 | 0 |
| DSW-A2 | 10.0.0.80 | 0 |
| DSW-B1 | 10.0.0.81 | 0 |
| DSW-B2 | 10.0.0.82 | 0 |

### Core and Distribution Switches

On Core and Distribution switches, OSPF is configured using the routing process configuration mode.

Example – CSW1:

```cisco
router ospf 1
 router-id 10.0.0.77
 log-adjacency-changes
 passive-interface Loopback0
```

The corresponding Router ID is configured on each device according to its Loopback0 address.

### R1

On R1, OSPF is configured using interface configuration mode.

```cisco
interface Loopback0
 ip ospf 1 area 0

interface GigabitEthernet0/0
 ip ospf 1 area 0

interface GigabitEthernet0/1
 ip ospf 1 area 0
```

The OSPF process is configured with the following Router ID:

```cisco
router ospf 1
 router-id 10.0.0.76
 passive-interface Loopback0
```

This enables OSPF on the required LAN-facing interfaces and advertises the Loopback0 address.

## 2. OSPF Network Advertisement

### Core Switches

CSW1 and CSW2 use OSPF network statements with a wildcard mask of 0.0.0.0.

This ensures that each network statement matches only the exact IP address assigned to the corresponding Layer 3 interface.

Example – CSW1:

```cisco
router ospf 1
 router-id 10.0.0.77
 passive-interface Loopback0
 network 10.0.0.34 0.0.0.0 area 0
 network 10.0.0.41 0.0.0.0 area 0
 network 10.0.0.45 0.0.0.0 area 0
 network 10.0.0.49 0.0.0.0 area 0
 network 10.0.0.53 0.0.0.0 area 0
 network 10.0.0.57 0.0.0.0 area 0
 network 10.0.0.77 0.0.0.0 area 0
```

CSW2 uses the same approach with its own interface addresses and Router ID.

### Distribution Switches

All four Distribution switches use exact-match OSPF network statements for their routed interfaces, Loopback0 and VLAN interfaces.

Example – DSW-A1:

```cisco
router ospf 1
 router-id 10.0.0.79
 log-adjacency-changes
 passive-interface Loopback0
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan40
 network 10.0.0.46 0.0.0.0 area 0
 network 10.0.0.62 0.0.0.0 area 0
 network 10.0.0.79 0.0.0.0 area 0
 network 10.1.0.2 0.0.0.0 area 0
 network 10.2.0.2 0.0.0.0 area 0
 network 10.6.0.2 0.0.0.0 area 0
 network 10.0.0.2 0.0.0.0 area 0
```

The same configuration principle is applied to DSW-A2, DSW-B1 and DSW-B2, using their respective interface addresses.

## 3. Passive Interface Configuration

Passive interfaces allow OSPF to advertise connected networks without forming OSPF neighbor relationships on those interfaces.

### Loopback Interfaces

Loopback0 is configured as a passive interface on all Core and Distribution switches and on R1.

### Distribution Switch SVIs

The user VLAN interfaces are configured as passive interfaces to prevent OSPF neighbor formation with end devices.

Management VLAN 99 is intentionally excluded from the passive-interface configuration, following the laboratory requirements.

| Device | Passive SVIs |
|---|---|
| DSW-A1 | VLAN 10, 20, 40 |
| DSW-A2 | VLAN 10, 20, 40 |
| DSW-B1 | VLAN 10, 20, 30 |
| DSW-B2 | VLAN 10, 20, 30 |

Example:

```cisco
router ospf 1
 passive-interface Loopback0
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan40
```

The Management VLAN SVI remains non-passive.

## 4. OSPF Point-to-Point Network Type

All physical routed links between OSPF neighbors are configured with the point-to-point network type.

This eliminates DR/BDR elections on these links.

Example:

```cisco
interface GigabitEthernet1/1/1
 no switchport
 ip address 10.0.0.46 255.255.255.252
 ip ospf network point-to-point
```

The configuration is applied to the appropriate physical routed interfaces on:

- R1
- CSW1
- CSW2
- DSW-A1
- DSW-A2
- DSW-B1
- DSW-B2

### Layer 3 EtherChannel Exception

The Layer 3 EtherChannel between CSW1 and CSW2 uses the default OSPF network type.

The Port-channel interfaces retain their default network type, as explicitly required by the laboratory.

OSPF is enabled on both Port-channel interfaces through their exact IP addresses in the OSPF network statements.

## 5. Static Default Routes on R1

R1 is configured with two IPv4 static default routes to provide Internet connectivity and WAN redundancy.

### Primary Default Route

The primary default route uses the next-hop address 203.0.113.1.

```cisco
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

### Floating Static Default Route

The secondary route uses the next-hop address 203.0.113.5.

It is configured with an administrative distance of 2, making it a floating static route.

```cisco
ip route 0.0.0.0 0.0.0.0 203.0.113.5 2
```

Both routes use next-hop IP addresses rather than exit interfaces, making them recursive static routes.

The primary route has the default administrative distance of 1, while the floating route has an administrative distance of 2.

Under normal conditions, the primary route is preferred. The floating route provides an alternative when the primary route is removed from the routing table.

## 6. OSPF Default Route Advertisement

R1 operates as an OSPF Autonomous System Boundary Router (ASBR) by injecting its static default route into the OSPF domain.

The following configuration enables default route advertisement:

```cisco
router ospf 1
 default-information originate
```

This allows the Core and Distribution switches to learn the default route through OSPF.

The default route is advertised when R1 has an active default route in its routing table.

## Verification

The following commands can be used to verify the OSPF and static routing configuration.

### OSPF Verification

```cisco
show ip ospf
show ip ospf neighbor
show ip ospf interface brief
show ip protocols
show ip route ospf
```

### Router ID and Interface Verification

```cisco
show ip interface brief
show running-config
```

### Static Route Verification

```cisco
show ip route static
show ip route 0.0.0.0
show ip route
```

### Verification Objectives

- Confirm OSPF Process ID 1 is active.
- Confirm all devices use Area 0.
- Verify Router IDs match their Loopback0 addresses.
- Confirm OSPF neighbor relationships on the routed links.
- Verify point-to-point network types on physical routed links.
- Confirm the Layer 3 EtherChannel retains its default network type.
- Verify passive-interface configuration.
- Confirm OSPF routes are present in the routing table.
- Verify the primary and floating static default routes on R1.
- Confirm default route advertisement throughout the OSPF domain.

## Implementation Notes

The enterprise network uses a centralized OSPF routing design with R1 providing Internet connectivity and default route advertisement.

The Core and Distribution switches participate in the same OSPF area, providing dynamic routing between the two office environments.

Loopback interfaces provide stable Router IDs, while passive-interface configuration prevents unnecessary neighbor relationships.

Point-to-point network types simplify OSPF operation on physical routed links by eliminating DR/BDR elections.

The Layer 3 EtherChannel between the Core switches retains its default OSPF network type, following the original laboratory requirements.

Static default routes on R1 provide primary and backup Internet paths, while OSPF distributes the default route to the internal network.

## Reference

Original laboratory: Jeremy's IT Lab – CCNA MEGA Lab.


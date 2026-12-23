
# 08 – IPv6 Addressing and Static Routing

## Overview

This section covers the implementation of IPv6 addressing and static routing across the enterprise core infrastructure.

IPv6 is enabled on R1, CSW1 and CSW2 to prepare the network for future IPv6 connectivity.

The configuration includes IPv6 addressing on WAN and LAN interfaces, automatic interface ID generation using EUI-64, and IPv6 support on the Layer 3 EtherChannel connecting the two Core switches.

Two IPv6 default static routes are configured on R1 to provide primary and backup Internet connectivity.

## Configuration Objectives

The following requirements are covered:

- Enable IPv6 routing on R1, CSW1 and CSW2.
- Configure IPv6 addresses on R1's Internet-facing interfaces.
- Configure EUI-64 addressing on the routed links between R1 and the Core switches.
- Enable IPv6 on the Layer 3 EtherChannel between CSW1 and CSW2.
- Configure a primary recursive IPv6 default route.
- Configure a secondary fully specified floating IPv6 default route.

## 1. Enable IPv6 Routing

IPv6 routing must be enabled globally on R1, CSW1 and CSW2.

### Configuration

```cisco
configure terminal
ipv6 unicast-routing
```

This command enables IPv6 packet forwarding between Layer 3 interfaces.

## 2. IPv6 Address Configuration

The IPv6 addressing scheme uses separate /64 prefixes for the Internet connections and the internal routed links.

### IPv6 Addressing Plan

| Device | Interface | IPv6 Address / Prefix |
|---|---|---|
| R1 | G0/0/0 | 2001:DB8:A::2/64 |
| R1 | G0/1/0 | 2001:DB8:B::2/64 |
| R1 | G0/0 | 2001:DB8:A1::/64 – EUI-64 |
| CSW1 | G1/0/1 | 2001:DB8:A1::/64 – EUI-64 |
| R1 | G0/1 | 2001:DB8:A2::/64 – EUI-64 |
| CSW2 | G1/0/1 | 2001:DB8:A2::/64 – EUI-64 |

### 2.1 R1 – Internet-Facing Interfaces

Configure the IPv6 addresses on R1's two Internet-facing interfaces.

```cisco
interface GigabitEthernet0/0/0
 ipv6 address 2001:DB8:A::2/64
!
interface GigabitEthernet0/1/0
 ipv6 address 2001:DB8:B::2/64
```

These interfaces provide IPv6 connectivity towards the two Internet connections.

### 2.2 R1 – Internal Routed Interfaces

Configure EUI-64 addressing on R1's LAN-facing interfaces.

```cisco
interface GigabitEthernet0/0
 ipv6 address 2001:DB8:A1::/64 eui-64
!
interface GigabitEthernet0/1
 ipv6 address 2001:DB8:A2::/64 eui-64
```

The EUI-64 method automatically generates the interface identifier using the interface MAC address.

### 2.3 CSW1 – Internal Routed Interface

Configure EUI-64 addressing on CSW1's connection to R1.

```cisco
interface GigabitEthernet1/0/1
 ipv6 address 2001:DB8:A1::/64 eui-64
```

This interface shares the same IPv6 subnet as R1 GigabitEthernet0/0.

### 2.4 CSW2 – Internal Routed Interface

Configure EUI-64 addressing on CSW2's connection to R1.

```cisco
interface GigabitEthernet1/0/1
 ipv6 address 2001:DB8:A2::/64 eui-64
```

This interface shares the same IPv6 subnet as R1 GigabitEthernet0/1.

## 3. IPv6 on Layer 3 EtherChannel

The Layer 3 EtherChannel between CSW1 and CSW2 must support IPv6.

IPv6 must be enabled without manually assigning an IPv6 address.

### CSW1

```cisco
interface Port-channel1
 ipv6 enable
```

### CSW2

```cisco
interface Port-channel1
 ipv6 enable
```

The `ipv6 enable` command activates IPv6 processing and automatically configures a link-local IPv6 address on the interface.

No global unicast IPv6 address is assigned to this EtherChannel.

## 4. IPv6 Default Static Routing

Two IPv6 default static routes are configured on R1.

The primary route uses the first Internet connection and a recursive next-hop lookup.

The secondary route uses the second Internet connection and is configured as a fully specified floating static route.

### 4.1 Primary Recursive Default Route

Configure the primary default route using the next-hop IPv6 address.

```cisco
ipv6 route ::/0 2001:DB8:A::1
```

This route forwards IPv6 traffic towards the primary Internet gateway.

The router performs a recursive lookup to determine the outgoing interface.

### 4.2 Secondary Fully Specified Floating Default Route

Configure the backup route using both the outgoing interface and next-hop address.

```cisco
ipv6 route ::/0 GigabitEthernet0/1/0 2001:DB8:B::1 2
```

The administrative distance is set to 2, making this route less preferred than the primary route.

It becomes active when the primary default route is unavailable.

### Default Route Summary

| Route | Next Hop | Outgoing Interface | Administrative Distance |
|---|---|---|---|
| Primary | 2001:DB8:A::1 | Recursive lookup | 1 |
| Secondary | 2001:DB8:B::1 | G0/1/0 | 2 |

## Verification

The following commands are used to verify IPv6 configuration and routing.

### IPv6 Interface Verification

```cisco
show ipv6 interface brief
show ipv6 interface
show running-config
```

### IPv6 Routing Verification

```cisco
show ipv6 route
show ipv6 route static
```

### IPv6 Connectivity Tests

Test connectivity between R1 and the Core switches using their IPv6 addresses.

```cisco
ping ipv6 <destination-ipv6-address>
```

Verify connectivity across the internal IPv6 links.

### Verification Objectives

- Confirm IPv6 routing is enabled on all three devices.
- Verify the configured global IPv6 addresses.
- Confirm EUI-64 interface identifiers have been generated.
- Verify IPv6 is enabled on both Port-channel1 interfaces.
- Confirm the primary and secondary default routes.
- Verify the administrative distance of the floating static route.
- Test IPv6 connectivity between the directly connected devices.

## Implementation Notes

The IPv6 implementation introduces dual-stack capabilities at the Core and Router layers while preserving the existing IPv4 infrastructure.

EUI-64 simplifies interface identifier generation and reduces the need for manually assigning complete IPv6 addresses.

The Layer 3 EtherChannel uses automatically generated link-local IPv6 addressing rather than a manually assigned global unicast address.

The two default static routes provide primary and backup routing paths towards the Internet.

### Cisco Packet Tracer Limitations

This laboratory was implemented using Cisco Packet Tracer.

Some IPv6 features and verification outputs may behave differently compared with physical Cisco hardware.

Configuration verification will include running configurations, IPv6-specific show commands and supporting screenshots where necessary.

## Reference

Original laboratory: Jeremy's IT Lab – CCNA MEGA Lab.



# IPv6 Verification Evidence

This directory contains operational verification evidence for the IPv6 addressing and static routing implementation in the Mega Lab.

The screenshots document IPv6 interface addressing, WAN next-hop connectivity, default route selection, floating route activation and primary route restoration.

## Evidence Files

| File | Description |
|---|---|
| ![R1 IPv6 Interface Verification](01-r1-ipv6-interface-verification.png) | IPv6 interface addresses and operational states on R1. |
| ![CSW1 IPv6 Interface Verification](02-csw1-ipv6-interface-verification.png) | IPv6 interface addresses and operational states on CSW1. |
| ![CSW2 IPv6 Interface Verification](03-csw2-ipv6-interface-verification.png) | IPv6 interface addresses and operational states on CSW2. |
| ![Primary IPv6 Default Route](04-r1-ipv6-primary-default-route.png) | Verification of the primary IPv6 default route via `2001:DB8:A::1` with AD 1. |
| ![IPv6 WAN Connectivity](05-r1-ipv6-wan-connectivity.png) | Successful IPv6 connectivity tests to both WAN next-hop addresses. |
| ![Floating IPv6 Default Route](06-r1-ipv6-floating-route-active.png) | Verification of the floating IPv6 default route via `2001:DB8:B::1` with AD 2. |
| ![IPv6 Backup Connectivity](07-r1-ipv6-backup-connectivity.png) | Successful IPv6 connectivity test to the secondary WAN gateway during failover. |
| ![Restored IPv6 Primary Route](08-r1-ipv6-primary-route-restored.png) | Verification of primary IPv6 default route restoration after re-enabling the primary WAN interface. |

## Verification Summary

The operational tests on R1 confirmed:

- IPv6 addressing and interface states on R1, CSW1 and CSW2.
- Reachability of both IPv6 WAN next-hop addresses before failover.
- Installation of the primary IPv6 default route with administrative distance 1.
- Activation of the floating IPv6 default route with administrative distance 2 after disabling the primary WAN interface.
- Successful IPv6 connectivity to the secondary WAN gateway during failover.
- Automatic restoration of the primary IPv6 default route after re-enabling the primary WAN interface.

## Verification Scope and Limitations

The tests demonstrate IPv6 interface configuration and static default route failover on R1.

They do not independently demonstrate end-to-end IPv6 connectivity to an external destination or IPv6 default route propagation across the entire Core and Distribution network.

## Related Documentation

- [IPv6 Addressing and Static Routing](../../documentation/08-ipv6.md)
- [Network Evidence Index](../README.md)
- [R1 Running Configuration](../../configurations/routers/R1-running-config.txt)
- [Core Switch Configurations](../../configurations/core/README.md)
- [Main Project README](../../README.md)

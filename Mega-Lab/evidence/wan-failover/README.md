
# WAN Failover Verification Evidence

This directory contains operational screenshots documenting the WAN failover test performed on router R1 in the Enterprise Network Mega Lab.

The test verifies the transition from the primary WAN path to the secondary floating static route and the restoration of the primary path.

## Test Environment

- **Device:** R1
- **Primary WAN interface:** GigabitEthernet0/0/0
- **Secondary WAN interface:** GigabitEthernet0/1/0
- **Primary next hop:** 203.0.113.1
- **Secondary next hop:** 203.0.113.5
- **Primary administrative distance:** 1
- **Secondary administrative distance:** 2

## Verification Evidence

### 1. Primary Default Route Before Failover

The initial routing table confirms that the primary default route via `203.0.113.1` is active with an administrative distance of 1.

![Primary Default Route Before Failover](01-primary-route-before-failover.png)

### 2. Secondary Default Route During Failover

After shutting down the primary WAN interface, R1 removes the primary route and installs the floating static route via `203.0.113.5`, with an administrative distance of 2.

![Secondary Default Route During Failover](02-secondary-route-during-failover.png)

### 3. Backup WAN Connectivity Test

Connectivity is verified while the primary WAN interface is disabled.

The following tests completed successfully:

- Ping to the secondary next-hop address `203.0.113.5`: 5/5 successful.
- DNS resolution of `jeremysitlab.com`.
- Ping to `jeremysitlab.com`: 5/5 successful.

![Backup WAN Connectivity Test](03-backup-connectivity-test.png)

### 4. Primary WAN Route Restoration

After restoring the primary WAN interface, R1 reinstalls the primary default route via `203.0.113.1`, with an administrative distance of 1.

![Primary Default Route Restored](04-primary-route-restored.png)

## Verification Results

The operational test confirmed:

- The primary default route was active before the test.
- The floating static route became active after disabling the primary WAN interface.
- Connectivity was maintained through the secondary WAN path.
- The primary WAN interface returned to the `up/up` state.
- The primary default route was restored after the interface was re-enabled.

**Result:** WAN failover and primary route restoration were successfully verified on R1.

## Environment and Limitations

All tests were performed in a Cisco Packet Tracer simulation environment.

The results document the observed routing and connectivity behaviour within the simulated lab. They should not be interpreted as validation of a production WAN infrastructure.

## Related Documentation

- [Main Project README](../../README.md)
- [Evidence Index](../README.md)
- [Network Services and Management](../../documentation/06-network-services-and-management.md)
- [R1 Running Configuration](../../configurations/routers/R1-running-config.txt)

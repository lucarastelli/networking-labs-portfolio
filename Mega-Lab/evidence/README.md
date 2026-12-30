
# Verification Evidence

This directory contains screenshots and verification outputs documenting selected configuration and operational checks performed during the Enterprise Network Mega Lab.

The evidence is organized by technology and network device role.

## Directory Structure

```text
evidence/
├── README.md
├── access/
│   └── README.md
├── distribution/
│   └── README.md
├── ipv6/
│   └── README.md
├── ntp/
│   └── README.md
├── security/
│   ├── README.md
│   ├── access/
│   │   └── README.md
│   ├── distribution/
│   │   └── README.md
│   └── port-security/
│       └── README.md
├── ssh/
│   └── README.md
├── wan-failover/
│   └── README.md
└── wireless/
    └── README.md
```

## Evidence Categories

### NTP Verification

Operational evidence documenting NTP status and associations on R1 and ASW-A1.

- [NTP Verification Evidence](ntp/README.md)

### Distribution Layer Verification

Syslog verification screenshots collected from all four Distribution switches.

- [Distribution Switch Evidence](distribution/README.md)

### Access Layer Verification

VTP and Syslog verification screenshots collected from all six Access switches.

- [Access Switch Evidence](access/README.md)

### SSH Verification

Evidence documenting SSH and RSA key verification activities across the network infrastructure.

- [SSH Verification Evidence](ssh/README.md)

### WAN Failover Verification

Operational evidence documenting primary and secondary WAN route transitions, backup connectivity and primary route restoration on R1.

- [WAN Failover Verification Evidence](wan-failover/README.md)

### IPv6 Verification

Operational evidence documenting IPv6 interface addressing, WAN connectivity, primary and floating default routes, failover and primary route restoration on R1.

- [IPv6 Verification Evidence](ipv6/README.md)

### Wireless Verification

Configuration and operational evidence documenting WLC1, WLAN settings, wireless security and Lightweight Access Point status.

- [Wireless Verification Evidence](wireless/README.md)

### Network Security Verification

Evidence related to the security technologies implemented in Part 7 of the laboratory.

- [Network Security Evidence](security/README.md)

The security evidence is organized into the following categories:

- [Access Layer Security](security/access/README.md) – DHCP Snooping and Dynamic ARP Inspection (DAI) verification on ASW-A1 and ASW-B1.
- [Distribution Layer Security](security/distribution/README.md) – Extended ACL verification on DSW-A1 and DSW-A2.
- [Port Security](security/port-security/README.md) – Port Security verification screenshots for all six Access switches.

## Evidence and Verification Approach

The screenshots and command outputs document selected verification activities performed on the simulated network devices.

Evidence is intended to support the technical documentation and demonstrate observed configuration and operational states.

Where a verification result differs from the expected behaviour, the observation is documented rather than presented as a successful result.

Configuration exports and operational verification outputs are retained as separate evidence sources where applicable.

## Environment

All evidence was collected from a Cisco Packet Tracer simulation environment.

Some features may behave differently in Packet Tracer compared with real Cisco hardware. Relevant simulation limitations and observed discrepancies are documented in the corresponding lab sections.

## Related Documentation

- [Main Project README](../README.md)
- [Network Configurations](../configurations/README.md)
- [Core Switch Configurations](../configurations/core/README.md)
- [Distribution Switch Configurations](../configurations/distribution/README.md)
- [Access Switch Configurations](../configurations/access/README.md)

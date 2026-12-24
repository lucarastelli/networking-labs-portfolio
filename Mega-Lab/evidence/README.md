
# Verification Evidence

This directory contains screenshots and verification outputs documenting selected configuration and operational checks performed during the Enterprise Network Mega Lab.

The evidence is organized by technology and network device role.

## Directory Structure

```text
evidence/
├── README.md
├── ntp/
├── distribution/
├── access/
└── security/
    ├── access/
    ├── distribution/
    └── port-security/
```

## Evidence Categories

### NTP Verification

Contains operational outputs documenting NTP status and associations.

- [NTP Verification Evidence](ntp/README.md)

### Distribution Layer Verification

Contains Syslog verification screenshots collected from all four Distribution switches.

- [Distribution Switch Evidence](distribution/README.md)

### Access Layer Verification

Contains VTP and Syslog verification screenshots collected from all six Access switches.

- [Access Switch Evidence](access/README.md)

### Network Security Verification

Contains evidence related to the security technologies implemented in Part 7 of the laboratory.

- [Network Security Evidence](security/README.md)

The security evidence is organized into the following categories:

- [Access Layer Security](security/access/README.md) – DHCP Snooping and Dynamic ARP Inspection (DAI) verification on ASW-A1 and ASW-B1.
- [Distribution Layer Security](security/distribution/README.md) – Extended ACL verification on DSW-A1 and DSW-A2.
- [Port Security](security/port-security/README.md) – Port Security verification screenshots for all six Access switches.

## Evidence and Verification Approach

The screenshots and command outputs document selected verification activities performed on the simulated network devices.

Evidence is intended to support the technical documentation and demonstrate observed configuration and operational states.

Where a verification result differs from the expected behaviour, the observation is documented rather than presented as a successful result.

## Environment

All evidence was collected from a Cisco Packet Tracer simulation environment.

Some features may behave differently in Packet Tracer compared with real Cisco hardware. Relevant simulation limitations and observed discrepancies are documented in the corresponding lab sections.

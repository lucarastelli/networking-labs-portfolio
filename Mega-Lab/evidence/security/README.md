
# Network Security Evidence

This directory contains verification evidence for Part 7 – Network Security of the Enterprise Network Mega Lab.

The evidence is organized by network layer and security technology.

## Evidence Categories

### Access Layer Security

Contains verification screenshots documenting DHCP Snooping and Dynamic ARP Inspection (DAI) on selected Access switches.

- [Access Switch Security Evidence](access/README.md)

### Distribution Layer Security

Contains verification screenshots documenting the extended ACL `OfficeA_to_OfficeB` on the Office A Distribution switches.

- [Distribution Switch Security Evidence](distribution/README.md)

### Port Security

Contains verification screenshots documenting Port Security configuration and operational status on all six Access switches.

- [Port Security Evidence](port-security/README.md)

## Technologies Covered

- Extended Access Control Lists (ACLs)
- Port Security
- DHCP Snooping
- Dynamic ARP Inspection (DAI)

## Verification Notes

The evidence documents selected operational checks performed in Cisco Packet Tracer.

Screenshots are provided for all six Access switches for Port Security, while DHCP Snooping and DAI evidence is available for ASW-A1 and ASW-B1.

ACL verification evidence is available for DSW-A1 and DSW-A2.

Observed discrepancies and simulation-specific behaviour are documented in the corresponding technical documentation.

## Environment

- Cisco Packet Tracer
- Cisco IOS command-line interface

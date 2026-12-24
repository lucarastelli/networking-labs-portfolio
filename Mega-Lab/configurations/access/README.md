
# Access Switch Configurations

This directory contains the Cisco IOS running configurations for the six access layer switches in the Enterprise Network Mega Lab.

## Network Devices

| Device | Office | Role | Configuration |
|---|---|---|---|
| ASW-A1 | Office A | Access switch | [ASW-A1 Running Configuration](ASW-A1-running-config.txt) |
| ASW-A2 | Office A | Access switch | [ASW-A2 Running Configuration](ASW-A2-running-config.txt) |
| ASW-A3 | Office A | Access switch | [ASW-A3 Running Configuration](ASW-A3-running-config.txt) |
| ASW-B1 | Office B | Access switch | [ASW-B1 Running Configuration](ASW-B1-running-config.txt) |
| ASW-B2 | Office B | Access switch | [ASW-B2 Running Configuration](ASW-B2-running-config.txt) |
| ASW-B3 | Office B | Access switch | [ASW-B3 Running Configuration](ASW-B3-running-config.txt) |

## Configuration Scope

The configurations cover the following technologies:

- VLAN access port configuration
- 802.1Q trunking
- VTPv2
- Layer 2 EtherChannel
- Rapid PVST+
- PortFast and BPDU Guard
- Port Security
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- SSH remote management
- SNMP, NTP and Syslog
- LLDP

## Notes

- Configurations are derived from the completed Cisco Packet Tracer laboratory.
- These files represent the lab configuration and should not be interpreted as production-ready configurations.
- Packet Tracer simulation behavior may differ from physical Cisco hardware implementations.

## Navigation

- [Back to Device Configurations](../README.md)
- [Core Switch Configurations](../core/README.md)
- [Distribution Switch Configurations](../distribution/README.md)

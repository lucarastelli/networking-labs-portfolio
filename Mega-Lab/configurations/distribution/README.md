
# Distribution Switch Configurations

This directory contains the Cisco IOS running configurations for the four distribution layer switches in the Enterprise Network Mega Lab.

## Network Devices

| Device | Office | Role | Configuration |
|---|---|---|---|
| DSW-A1 | Office A | Distribution multilayer switch | [DSW-A1 Running Configuration](DSW-A1-running-config.txt) |
| DSW-A2 | Office A | Distribution multilayer switch | [DSW-A2 Running Configuration](DSW-A2-running-config.txt) |
| DSW-B1 | Office B | Distribution multilayer switch | [DSW-B1 Running Configuration](DSW-B1-running-config.txt) |
| DSW-B2 | Office B | Distribution multilayer switch | [DSW-B2 Running Configuration](DSW-B2-running-config.txt) |

## Configuration Scope

The configurations cover the following technologies:

- Inter-VLAN routing
- HSRPv2 gateway redundancy
- Layer 3 EtherChannel
- OSPF dynamic routing
- Rapid PVST+
- VLAN and trunk configuration
- DHCP relay
- SSH remote management
- SNMP, NTP and Syslog
- Access Control Lists (ACLs)
- Layer 2 security mechanisms

## Notes

- Configurations are derived from the completed Cisco Packet Tracer laboratory.
- These files represent the lab configuration and should not be interpreted as production-ready configurations.
- Packet Tracer simulation behavior may differ from physical Cisco hardware implementations.

## Navigation

- [Back to Device Configurations](../README.md)
- [Core Switch Configurations](../core/README.md)
- [Access Switch Configurations](../access/README.md)

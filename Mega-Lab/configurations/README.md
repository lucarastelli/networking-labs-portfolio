
# Device Configurations

This directory contains selected device configurations from the Enterprise Network Mega Lab.

The configurations are organized by network device role to provide a clear overview of the implemented network infrastructure and its technologies.

## Directory Structure

```text
configurations/
├── README.md
├── core/
├── distribution/
└── access/
```

## Network Devices

| Category | Devices | Role |
|---|---|---|
| Core | CSW1, CSW2 | Layer 3 switching, routing and core connectivity |
| Distribution | DSW-A1, DSW-A2, DSW-B1, DSW-B2 | Inter-VLAN routing, HSRP, OSPF and network redundancy |
| Access | ASW-A1, ASW-A2, ASW-A3, ASW-B1, ASW-B2, ASW-B3 | End-device connectivity and Layer 2 security |

## Configuration Scope

The configurations cover the following technologies:

- VLANs and 802.1Q trunking
- Layer 2 and Layer 3 EtherChannel
- Inter-VLAN routing
- HSRPv2 gateway redundancy
- Rapid PVST+
- OSPF dynamic routing
- DHCP relay
- SSH remote management
- SNMP, NTP and Syslog
- DHCP Snooping and Dynamic ARP Inspection
- Port Security
- LLDP

## Notes

- Configurations are derived from the completed Packet Tracer lab.
- Sensitive information, including passwords, password hashes and community strings, must be removed or sanitized before publication.
- These files represent the lab configuration and should not be interpreted as production-ready configurations.
- Packet Tracer simulation behavior may differ from physical Cisco hardware.


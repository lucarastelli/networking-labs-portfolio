
# Device Configurations

This directory contains selected Cisco IOS running configurations from the Enterprise Network Mega Lab.

The configurations are organized by network device role, reflecting the enterprise network architecture.

## Directory Structure

```text
configurations/
├── README.md
├── routers/
│   ├── README.md
│   └── R1-running-config.txt
├── core/
│   ├── README.md
│   ├── CSW1-running-config.txt
│   └── CSW2-running-config.txt
├── distribution/
│   ├── README.md
│   ├── DSW-A1-running-config.txt
│   ├── DSW-A2-running-config.txt
│   ├── DSW-B1-running-config.txt
│   └── DSW-B2-running-config.txt
└── access/
    ├── README.md
    ├── ASW-A1-running-config.txt
    ├── ASW-A2-running-config.txt
    ├── ASW-A3-running-config.txt
    ├── ASW-B1-running-config.txt
    ├── ASW-B2-running-config.txt
    └── ASW-B3-running-config.txt
```

## Network Devices

| Category | Devices | Role |
|---|---|---|
| Routers | R1 | Enterprise edge routing, Internet connectivity and centralized network services |
| Core | CSW1, CSW2 | Layer 3 switching, routing and core connectivity |
| Distribution | DSW-A1, DSW-A2, DSW-B1, DSW-B2 | Inter-VLAN routing, HSRP, OSPF and network redundancy |
| Access | ASW-A1, ASW-A2, ASW-A3, ASW-B1, ASW-B2, ASW-B3 | End-device connectivity and Layer 2 security |

## Configuration Directories

### Router

Contains the running configuration for the enterprise edge router.

- [Router Configurations](routers/README.md)
- [R1 Running Configuration](routers/R1-running-config.txt)

### Core Layer

Contains the running configurations for the two core multilayer switches.

- [Core Switch Configurations](core/README.md)
- [CSW1 Running Configuration](core/CSW1-running-config.txt)
- [CSW2 Running Configuration](core/CSW2-running-config.txt)

### Distribution Layer

Contains the running configurations for the four distribution switches.

- [Distribution Switch Configurations](distribution/README.md)
- [DSW-A1 Running Configuration](distribution/DSW-A1-running-config.txt)
- [DSW-A2 Running Configuration](distribution/DSW-A2-running-config.txt)
- [DSW-B1 Running Configuration](distribution/DSW-B1-running-config.txt)
- [DSW-B2 Running Configuration](distribution/DSW-B2-running-config.txt)

### Access Layer

Contains the running configurations for the six access switches.

- [Access Switch Configurations](access/README.md)
- [ASW-A1 Running Configuration](access/ASW-A1-running-config.txt)
- [ASW-A2 Running Configuration](access/ASW-A2-running-config.txt)
- [ASW-A3 Running Configuration](access/ASW-A3-running-config.txt)
- [ASW-B1 Running Configuration](access/ASW-B1-running-config.txt)
- [ASW-B2 Running Configuration](access/ASW-B2-running-config.txt)
- [ASW-B3 Running Configuration](access/ASW-B3-running-config.txt)

## Configuration Scope

The configurations cover the following technologies:

- IPv4 and IPv6 addressing and routing
- Static and dynamic routing
- OSPF dynamic routing
- VLANs and 802.1Q trunking
- Layer 2 and Layer 3 EtherChannel
- Inter-VLAN routing
- HSRPv2 gateway redundancy
- Rapid PVST+
- DHCP server and DHCP relay
- Network Address Translation (NAT) and PAT
- SSH remote management
- SNMP, NTP and Syslog
- DHCP Snooping and Dynamic ARP Inspection
- Port Security
- LLDP
- Wireless network infrastructure connectivity

## Notes

- Configurations are derived from the completed Cisco Packet Tracer lab.
- These files represent the lab configuration and should not be interpreted as production-ready configurations.
- Credentials and authentication values are intended exclusively for this educational simulation.
- Packet Tracer simulation behavior may differ from physical Cisco hardware implementations.

## Navigation

- [Main Project README](../README.md)
- [Technical Documentation](../documentation/README.md)
- [Verification Evidence](../evidence/README.md)


# Router Configurations

This directory contains the Cisco IOS running configuration for the router in the Enterprise Network Mega Lab.

## Network Devices

| Device | Role | Configuration |
|---|---|---|
| R1 | Enterprise edge router | [R1 Running Configuration](R1-running-config.txt) |

## Configuration Scope

The configuration covers the following technologies:

- IPv4 and IPv6 addressing
- OSPF dynamic routing
- Static and floating static routes
- DHCP server and DHCP pools
- DHCP relay support
- Network Address Translation (NAT)
- Dynamic Port Address Translation (PAT)
- IPv6 static routing
- NTP server configuration
- SSH remote management
- SNMP monitoring
- Centralized Syslog
- FTP and IOS image management
- LLDP

## Notes

- The configuration is derived from the completed Cisco Packet Tracer laboratory.
- R1 provides centralized network services and routing connectivity between the internal enterprise network and the simulated Internet.
- The configured credentials and authentication values are intended exclusively for this educational Packet Tracer environment.
- These files represent the lab configuration and should not be interpreted as production-ready configurations.
- Packet Tracer simulation behavior may differ from physical Cisco hardware implementations.

## Navigation

- [Back to Device Configurations](../README.md)
- [Core Switch Configurations](../core/README.md)
- [Distribution Switch Configurations](../distribution/README.md)
- [Access Switch Configurations](../access/README.md)

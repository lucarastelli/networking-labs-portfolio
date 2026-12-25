

# 07 – Network Security: ACLs and Layer 2 Security

## Overview

This section covers the implementation of network security mechanisms across the enterprise infrastructure.

The configuration focuses on traffic filtering, access-layer protection and mitigation of common Layer 2 network attacks.

The following security technologies are implemented:

- Extended Access Control Lists (ACLs).
- Port Security.
- DHCP Snooping.
- Dynamic ARP Inspection (DAI).

These mechanisms provide traffic control, protection against unauthorized devices and mitigation of DHCP-based and ARP-based attacks.

## Quick Navigation

| Section | Description |
|---|---|
| [Extended ACL](#1-extended-access-control-list) | Inter-office traffic filtering |
| [Port Security](#2-port-security) | MAC address restrictions on Access switches |
| [DHCP Snooping](#3-dhcp-snooping) | Protection against rogue DHCP servers |
| [Dynamic ARP Inspection](#4-dynamic-arp-inspection-dai) | ARP spoofing and poisoning protection |
| [Verification](#verification) | Verification commands and objectives |
| [Implementation Notes](#implementation-notes) | Deployment scope and Packet Tracer observations |
| [Evidence](#related-evidence) | Operational screenshots |
| [Related Documentation](#related-documentation) | Configuration files and project documentation |

## Configuration Objectives

The following requirements are covered:

- Configure an extended ACL to control traffic between Office A and Office B.
- Allow ICMP traffic from Office A PCs to Office B PCs.
- Block all other traffic between these two PC subnets.
- Permit all other network traffic.
- Configure Port Security on all Access switch F0/1 interfaces.
- Enable sticky MAC address learning.
- Configure the appropriate security violation mode.
- Enable DHCP Snooping on all active VLANs.
- Configure trusted and untrusted interfaces.
- Disable DHCP Option 82 insertion.
- Apply DHCP rate limiting.
- Enable Dynamic ARP Inspection on all active VLANs.
- Configure DAI trusted interfaces and ARP validation checks.

## 1. Extended Access Control List

An extended ACL named `OfficeA_to_OfficeB` controls traffic between the Office A and Office B PC networks.

### Traffic Requirements

| Source Network | Destination Network | Action |
|---|---|---|
| Office A PCs – 10.1.0.0/24 | Office B PCs – 10.3.0.0/24 | Permit ICMP |
| Office A PCs – 10.1.0.0/24 | Office B PCs – 10.3.0.0/24 | Deny all other IP traffic |
| All other traffic | All other destinations | Permit |

### ACL Configuration

```cisco
ip access-list extended OfficeA_to_OfficeB
 permit icmp 10.1.0.0 0.0.0.255 10.3.0.0 0.0.0.255
 deny ip 10.1.0.0 0.0.0.255 10.3.0.0 0.0.0.255
 permit ip any any
```

### ACL Application

The ACL is applied inbound on the Office A PCs VLAN 10 SVI of both Distribution switches.

```cisco
interface Vlan10
 ip access-group OfficeA_to_OfficeB in
```

Applying the ACL inbound filters traffic as it enters the Layer 3 routing interface from the Office A PCs network.

The ACL allows ICMP communication between the specified subnets while blocking other IP traffic between them.

All other traffic is explicitly permitted.

### ACL Verification: Observed Behaviour and Configuration Discrepancy

During operational verification, a discrepancy was observed between the running configuration and the output of the interface verification command.

The command below is present under `interface Vlan10` in the running configuration of both DSW-A1 and DSW-A2:

```cisco
ip access-group OfficeA_to_OfficeB in
```

However, executing:

```cisco
show ip interface vlan 10
```

reported:

```text
Inbound access list is not set
```

This result does not match the ACL application shown in the running configuration.

Additional verification produced the following observations:

- `show access-lists` on DSW-A1 displayed match counters for the ACL entries.
- ICMP communication from Office A to Office B was successful during the functional test.
- A Telnet connection attempt to the tested Office B destination timed out. This result was consistent with the ACL deny rule, although the timeout alone does not establish that the ACL caused the failure.
- DSW-A2 did not show corresponding counter increments during the test, as it was the HSRP standby switch for VLAN 10 and traffic was handled by DSW-A1.

The observed results are consistent with the intended ACL filtering behaviour. However, the discrepancy reported by `show ip interface vlan 10` remains unresolved.

This behaviour is documented as an observed Cisco Packet Tracer laboratory result and is not assumed to be a confirmed software limitation or defect.

## 2. Port Security

Port Security is configured on the F0/1 interface of each Access switch.

The objective is to restrict unauthorized MAC addresses and control which devices can access the network through the designated access ports.

### Configuration Objectives

- Enable Port Security.
- Allow the minimum necessary number of MAC addresses for each connected device configuration.
- Enable sticky MAC address learning.
- Automatically add learned secure MAC addresses to the running configuration.
- Configure the `restrict` violation mode.

### Configuration Example

```cisco
interface FastEthernet0/1
 switchport port-security
 switchport port-security mac-address sticky
 switchport port-security violation restrict
```

The maximum number of secure MAC addresses depends on the connected device:

- Single-device connections use a maximum of one MAC address.
- Phone connections with a PC connected through the phone use a maximum of two MAC addresses.
- SRV1 uses a single MAC address because it does not use virtualization.

The `restrict` violation mode drops traffic from unauthorized MAC addresses while maintaining connectivity for valid secure MAC addresses.

It also increments the security violation counter and generates notifications.

Sticky MAC learning allows dynamically learned secure MAC addresses to be retained in the running configuration.

### Port Security Verification

Port Security was inspected on all six Access switches using:

```cisco
show port-security interface FastEthernet0/1
show running-config
```

The verification confirmed:

- Port Security enabled on all six F0/1 interfaces.
- Correct maximum MAC address limits.
- Sticky secure MAC addresses present in the running configuration.
- `restrict` violation mode configured.
- Secure interfaces operational with zero recorded violations at the time of inspection.

## 3. DHCP Snooping

DHCP Snooping is enabled on all Access switches to protect the network against unauthorized DHCP servers.

It distinguishes between trusted and untrusted interfaces and controls DHCP messages accordingly.

### Configuration Objectives

- Enable DHCP Snooping globally.
- Enable DHCP Snooping on all active VLANs.
- Configure appropriate trusted interfaces.
- Disable DHCP Option 82 insertion.
- Apply DHCP rate limiting to untrusted interfaces.

### Global Configuration

```cisco
ip dhcp snooping
ip dhcp snooping vlan 10,20,40,99
no ip dhcp snooping information option
```

The VLAN list must match the active VLANs in each office.

**Office A:**
- VLAN 10 – PCs
- VLAN 20 – Phones
- VLAN 40 – Wi-Fi
- VLAN 99 – Management

**Office B:**
- VLAN 10 – PCs
- VLAN 20 – Phones
- VLAN 30 – Servers
- VLAN 99 – Management

### Trusted Interfaces

The appropriate uplinks connecting Access switches to the Distribution layer are configured as trusted DHCP Snooping interfaces.

Example:

```cisco
interface GigabitEthernet0/1
 ip dhcp snooping trust
```

The same configuration is applied to the other appropriate trusted uplinks.

### DHCP Rate Limiting

Untrusted interfaces use a DHCP rate limit of 15 packets per second.

```cisco
interface FastEthernet0/1
 ip dhcp snooping limit rate 15
```

The ASW-A1 connection to WLC1 uses a higher rate limit of 100 packets per second.

```cisco
interface FastEthernet0/2
 ip dhcp snooping limit rate 100
```

### DHCP Snooping Verification

Operational verification was performed on ASW-A1 and ASW-B1 using:

```cisco
show ip dhcp snooping
```

The outputs confirmed:

- DHCP Snooping globally enabled.
- Correct active VLANs on both switches.
- DHCP Option 82 insertion disabled.
- G0/1 and G0/2 configured as trusted interfaces.
- F0/1 configured with a 15 pps rate limit.
- ASW-A1 F0/2 configured with a 100 pps rate limit for the WLC1 connection.

## 4. Dynamic ARP Inspection (DAI)

Dynamic ARP Inspection is enabled on all Access switches to protect against ARP spoofing and ARP poisoning attacks.

DAI validates ARP packets using information obtained from the DHCP Snooping binding database.

### Configuration Objectives

- Enable DAI on all active VLANs.
- Configure appropriate trusted interfaces.
- Enable all optional ARP validation checks.

### Global Configuration

**Office A:**

```cisco
ip arp inspection vlan 10,20,40,99
ip arp inspection validate src-mac dst-mac ip
```

**Office B:**

```cisco
ip arp inspection vlan 10,20,30,99
ip arp inspection validate src-mac dst-mac ip
```

The validation options check:

- Source MAC address consistency.
- Destination MAC address consistency.
- IP address consistency.

### Trusted Interfaces

The appropriate uplinks connecting Access switches to the Distribution layer are configured as trusted DAI interfaces.

Example:

```cisco
interface GigabitEthernet0/1
 ip arp inspection trust
```

Trusted interfaces bypass the normal DAI validation process.

### DAI Verification

Operational verification was performed on ASW-A1 and ASW-B1 using:

```cisco
show ip arp inspection
show ip arp inspection interfaces
```

The outputs confirmed:

- DAI enabled and active on all required VLANs.
- Source MAC, destination MAC and IP address validation enabled.
- G0/1 and G0/2 configured as trusted interfaces.
- Access interfaces configured as untrusted.
- No dropped ARP packets or validation failures recorded at the time of inspection.

## Verification

The following commands are used to inspect and verify the security configuration.

### Extended ACL

```cisco
show access-lists
show ip interface vlan 10
show running-config
```

### Port Security

```cisco
show port-security
show port-security interface FastEthernet0/1
show port-security address
```

### DHCP Snooping

```cisco
show ip dhcp snooping
show ip dhcp snooping binding
```

### Dynamic ARP Inspection

```cisco
show ip arp inspection
show ip arp inspection interfaces
show ip arp inspection statistics
```

### Verification Objectives

- Confirm the extended ACL entries and their sequence.
- Verify that the ACL is applied to the appropriate VLAN interface.
- Confirm secure MAC address learning and violation settings.
- Verify DHCP Snooping activation on the required VLANs.
- Confirm trusted and untrusted interface assignments.
- Verify DHCP rate limits.
- Confirm DAI activation and ARP validation settings.

## Implementation Notes

The security configuration is distributed across the Layer 3 Distribution switches and Layer 2 Access switches according to their respective responsibilities.

Extended ACLs provide traffic filtering at the routing layer.

Port Security, DHCP Snooping and Dynamic ARP Inspection provide additional protection at the access layer.

DHCP Snooping and DAI work together to reduce the risk of unauthorized DHCP services and ARP-based attacks.

Operational verification outputs were collected from representative Access switches ASW-A1 and ASW-B1. Port Security configuration and operational status were inspected across all six Access switches.

### Cisco Packet Tracer Limitations

This laboratory was implemented using Cisco Packet Tracer.

Some commands, configuration behaviors and verification outputs may differ from those available on physical Cisco hardware.

Packet Tracer may not reproduce every feature or behavior of a real Cisco IOS implementation.

Configuration and operational verification are therefore documented using the available running configurations, relevant `show` commands and supporting screenshots where necessary.

## Related Evidence

The following directories contain the operational verification screenshots associated with this section.

### Access Layer Security

DHCP Snooping and Dynamic ARP Inspection verification on ASW-A1 and ASW-B1.

- [Access Switch Security Evidence](../evidence/security/access/README.md)

### Distribution Layer Security

Extended ACL verification on DSW-A1 and DSW-A2.

- [Distribution Switch Security Evidence](../evidence/security/distribution/README.md)

### Port Security

Port Security verification screenshots for all six Access switches.

- [Port Security Evidence](../evidence/security/port-security/README.md)

### Complete Security Evidence Index

- [Network Security Evidence](../evidence/security/README.md)
- [Complete Evidence Index](../evidence/README.md)

## Related Documentation

- [Main Project README](../README.md)
- [Network Configurations](../configurations/README.md)
- [Distribution Switch Configurations](../configurations/distribution/README.md)
- [Access Switch Configurations](../configurations/access/README.md)
- [VLANs, Layer 2 and EtherChannel](02-vlans-layer2-etherchannel.md)
- [IP Addressing, Layer 3 EtherChannel and HSRP](03-ip-addressing-layer3-etherchannel-hsrp.md)
- [Rapid Spanning Tree Protocol](04-rapid-spanning-tree-protocol.md)
- [Network Services and Management](06-network-services-and-management.md)

## Reference

Original laboratory: Jeremy's IT Lab – CCNA MEGA Lab.


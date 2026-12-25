

# 06 – Network Services and Management

## Overview

This section documents the implementation of centralized network services and management protocols across the enterprise network.

R1 provides centralized DHCP and NTP services, while SRV1 hosts DNS, FTP and Syslog services.

The network infrastructure also implements SNMPv2c for monitoring, SSH for secure remote administration, NAT/PAT for Internet connectivity and LLDP for neighbor discovery.

## Quick Navigation

| Section | Description |
|---|---|
| [DHCP Server](#1-dhcp-server-configuration) | Centralized DHCP pools and options |
| [DHCP Relay](#2-dhcp-relay-configuration) | DHCP forwarding from Distribution switches |
| [DNS](#3-dns-configuration) | DNS records and client configuration |
| [NTP](#4-ntp-configuration) | NTP server, authentication and verification |
| [SNMP](#5-snmp-configuration) | SNMPv2c monitoring |
| [Syslog](#6-syslog-configuration) | Centralized and local logging |
| [FTP and IOS Upgrade](#7-ftp-and-ios-image-upgrade) | IOS image transfer and boot configuration |
| [SSH](#8-ssh-configuration) | Secure remote administration and RSA keys |
| [Static NAT](#9-static-nat-configuration) | External access to SRV1 |
| [Dynamic PAT](#10-dynamic-pat-configuration) | Internet connectivity and WAN failover |
| [LLDP](#11-lldp-configuration) | Neighbor discovery |
| [Verification](#verification) | Verification commands |
| [Implementation Notes](#implementation-notes) | Technical notes and limitations |
| [Reference](#reference) | Original laboratory source |

## Configuration Objectives

The following technologies and configurations are covered:

- Centralized DHCP server configuration on R1.
- DHCP relay configuration on Distribution switches.
- DNS records and client configuration.
- NTP server and authenticated NTP clients.
- SNMPv2c read-only community configuration.
- Centralized Syslog logging.
- FTP-based IOS image transfer and boot configuration.
- Secure SSH remote management.
- Static NAT for external access to SRV1.
- Dynamic PAT using a NAT address pool.
- LLDP configuration and CDP deactivation.

## 1. DHCP Server Configuration

R1 operates as the centralized DHCP server for both office environments.

Seven DHCP pools are configured to provide dynamic addressing to the Management, PC, Phone and Wi-Fi networks.

The first ten usable IP addresses of each subnet are excluded from DHCP allocation.

### DHCP Pool Configuration

| Pool | Subnet | Default Gateway | DNS Server |
|---|---|---|---|
| A-Mgmt | 10.0.0.0/28 | 10.0.0.1 | 10.5.0.4 |
| A-PC | 10.1.0.0/24 | 10.1.0.1 | 10.5.0.4 |
| A-Phone | 10.2.0.0/24 | 10.2.0.1 | 10.5.0.4 |
| B-Mgmt | 10.0.0.16/28 | 10.0.0.17 | 10.5.0.4 |
| B-PC | 10.3.0.0/24 | 10.3.0.1 | 10.5.0.4 |
| B-Phone | 10.4.0.0/24 | 10.4.0.1 | 10.5.0.4 |
| Wi-Fi | 10.6.0.0/24 | 10.6.0.1 | 10.5.0.4 |

All DHCP pools use the domain name:

`jeremysitlab.com`

The Management pools also include DHCP Option 43 to provide the Wireless LAN Controller address:

`10.0.0.7`

### Configuration Example

Exclude the first ten usable addresses:

```cisco
ip dhcp excluded-address 10.0.0.1 10.0.0.10
ip dhcp excluded-address 10.1.0.1 10.1.0.10
ip dhcp excluded-address 10.2.0.1 10.2.0.10
ip dhcp excluded-address 10.0.0.17 10.0.0.26
ip dhcp excluded-address 10.3.0.1 10.3.0.10
ip dhcp excluded-address 10.4.0.1 10.4.0.10
ip dhcp excluded-address 10.6.0.1 10.6.0.10
```

Example DHCP pool:

```cisco
ip dhcp pool A-PC
 network 10.1.0.0 255.255.255.0
 default-router 10.1.0.1
 dns-server 10.5.0.4
 domain-name jeremysitlab.com
```

Management pool Option 43 example:

```cisco
ip dhcp pool A-Mgmt
 network 10.0.0.0 255.255.255.240
 default-router 10.0.0.1
 option 43 ip 10.0.0.7
 dns-server 10.5.0.4
 domain-name jeremysitlab.com
```

## 2. DHCP Relay Configuration

The Distribution switches forward DHCP broadcast requests from clients to R1.

The DHCP server is reached through R1's Loopback0 interface:

`10.0.0.76`

Configure the DHCP relay on the appropriate Distribution switch SVIs:

```cisco
interface Vlan10
 ip helper-address 10.0.0.76
```

The relay configuration is applied to the Management, PC, Phone and Servers VLANs where DHCP relay is required.

This allows clients in different VLANs and office environments to obtain IP addresses from the centralized DHCP server.

## 3. DNS Configuration

SRV1 operates as the centralized DNS server.

Its IP address is:

`10.5.0.4/24`

The following DNS records are configured on SRV1:

| Domain Name | IPv4 Address / Target |
|---|---|
| google.com | 172.253.62.100 |
| youtube.com | 152.250.31.93 |
| jeremysitlab.com | 66.235.200.145 |
| www.jeremysitlab.com | jeremysitlab.com |

All routers and switches use the following DNS configuration:

- Domain name: `jeremysitlab.com`
- DNS server: `10.5.0.4`

Example Cisco IOS configuration:

```cisco
ip domain-name jeremysitlab.com
ip name-server 10.5.0.4
```

## 4. NTP Configuration

R1 operates as the centralized Network Time Protocol server.

The configuration uses an external NTP server as its upstream time source.

### R1 Configuration

```cisco
ntp authentication-key 1 md5 ccna
ntp authenticate
ntp server 216.239.35.0
ntp master 5
```

R1 is configured as a Stratum 5 NTP server for the internal network.

### NTP Authentication

Core, Distribution and Access switches are configured to use R1's Loopback0 address as their NTP server.

The configuration uses authenticated NTP communication with:

- Authentication key: 1
- Authentication password: `ccna`
- Authentication algorithm: MD5

Example client configuration:

```cisco
ntp authentication-key 1 md5 ccna
ntp authenticate
ntp trusted-key 1
ntp server 10.0.0.76 key 1
```

### Packet Tracer Verification Notes

NTP synchronization can take considerable time in Cisco Packet Tracer. The configured settings and the observed operational state must be considered separately.

During verification on ASW-A1, `show ntp associations` showed responses from 10.0.0.33 and 10.0.0.37. The association with 10.0.0.33 was marked as the selected peer (`*`).

The association with R1's Loopback0 address, 10.0.0.76, showed a reach value of 0 at the time of verification.

R1's `show ntp status` output also reported that the device was unsynchronized, while its configured external NTP peer showed an `.INIT.` state and a reach value of 0.

These observations document the NTP behaviour in the Packet Tracer simulation at the time of testing. They do not establish successful end-to-end synchronization.

The configured NTP settings were retained in accordance with the laboratory requirements.

**Related evidence:**

- [NTP Verification Evidence](../evidence/ntp/README.md)

## 5. SNMP Configuration

SNMPv2c is configured on the routers and switches to support network monitoring.

The community string is:

`SNMPSTRING`

The community is configured with read-only permissions:

```cisco
snmp-server community SNMPSTRING RO
```

This permits SNMP GET operations while preventing SNMP SET operations.

## 6. Syslog Configuration

The routers and switches forward their Syslog messages to SRV1.

Syslog server address:

`10.5.0.4`

The configuration uses the debugging severity level to forward messages of all severity levels.

```cisco
logging trap debugging
logging 10.5.0.4
```

Local logging is also configured on the Distribution and Access switches, with 8192 bytes reserved for buffered messages:

```cisco
logging buffered 8192
```

This provides centralized event collection and local logging for network troubleshooting.

### Syslog Verification

The `show logging` command was executed on all four Distribution switches and all six Access switches.

The verification output showed:

- Local logging buffer size: 8192 bytes.
- Logging threshold: debugging.
- Remote Syslog server: 10.5.0.4.

The exported running-configuration files do not display the `logging buffered 8192` command, although the operational `show logging` output reports an 8192-byte local buffer.

Both the configuration exports and operational verification outputs are retained as evidence. This difference is documented without manually modifying the exported configuration files.

**Related evidence:**

- [Distribution Switch Syslog Evidence](../evidence/distribution/README.md)
- [Access Switch Syslog Evidence](../evidence/access/README.md)

## 7. FTP and IOS Image Upgrade

FTP is used to transfer a Cisco IOS image from SRV1 to R1.

The FTP server is SRV1, and the required image is:

`c2900-universalk9-mz.SPA.155-3.M4a.bin`

### FTP Configuration

Configure the default FTP credentials on R1:

```cisco
ip ftp username cisco
ip ftp password cisco
```

### IOS Image Transfer

Transfer the IOS image from SRV1 to R1's flash storage:

```cisco
copy ftp://10.5.0.4/c2900-universalk9-mz.SPA.155-3.M4a.bin flash:
```

Configure R1 to boot using the new IOS image:

```cisco
configure terminal
boot system flash c2900-universalk9-mz.SPA.155-3.M4a.bin
end
```

The running configuration contains the boot system statement referencing the specified IOS image.

After configuring the boot image, reload R1 and verify the running IOS version.

The previous IOS image can then be removed from flash storage if it is no longer required.

## 8. SSH Configuration

Secure Shell (SSH) is configured on the routers and switches to provide encrypted remote management access.

The configuration includes:

- SSH version 2 only.
- Local user authentication.
- Restriction of remote management access using Standard ACL 1.
- SSH-only access to VTY lines.
- Synchronous logging on VTY lines.
- RSA key generation using the largest modulus supported by the platform.

### Domain and SSH Configuration

```cisco
ip domain-name jeremysitlab.com
ip ssh version 2
```

### RSA Key Generation

RSA keys must be generated on each device using the largest modulus supported by the Packet Tracer device and IOS implementation.

The Cisco IOS command syntax is:

```cisco
crypto key generate rsa modulus 4096
```

Verify the generated RSA key and its modulus with:

```cisco
show crypto key mypubkey rsa
```

### Management Access ACL

Standard ACL 1 permits SSH access only from Office A's PC subnet:

```cisco
access-list 1 permit 10.1.0.0 0.0.0.255
```

### VTY Configuration

Apply the ACL and restrict remote access to SSH:

```cisco
line vty 0 15
 access-class 1 in
 login local
 transport input ssh
 logging synchronous
```

This restricts remote management access to the permitted source network and requires authentication against the local user database.

### SSH Verification

Use the following commands to verify the SSH configuration:

```cisco
show ip ssh
show crypto key mypubkey rsa
show access-lists 1
show running-config
```

**Evidence status:** SSH and RSA key verification evidence has been added for R1. The screenshot documents RSA key presence, SSH version 2.0 and the configured authentication parameters. Verification evidence for the remaining network devices is not included in this screenshot.

**Related evidence:** [R1 SSH and RSA Verification](../evidence/ssh/README.md)

## 9. Static NAT Configuration

Static NAT is configured on R1 to allow external hosts to access SRV1 using a public IP address.

### NAT Address Mapping

| Inside Local | Inside Global |
|---|---|
| 10.5.0.4 | 203.0.113.113 |

Configuration:

```cisco
ip nat inside source static 10.5.0.4 203.0.113.113
```

The LAN-facing interfaces are configured as NAT inside interfaces, while the Internet-facing interfaces are configured as NAT outside interfaces.

This provides a permanent public-to-private address mapping for SRV1.

## 10. Dynamic PAT Configuration

Pool-based Dynamic PAT is configured to allow internal users to access the Internet using a shared pool of public IP addresses.

The following networks are included:

| Network | Subnet |
|---|---|
| Office A PCs | 10.1.0.0/24 |
| Office A Phones | 10.2.0.0/24 |
| Office B PCs | 10.3.0.0/24 |
| Office B Phones | 10.4.0.0/24 |
| Wi-Fi | 10.6.0.0/24 |

### Standard ACL 2

Define the inside local networks:

```cisco
access-list 2 permit 10.1.0.0 0.0.0.255
access-list 2 permit 10.2.0.0 0.0.0.255
access-list 2 permit 10.3.0.0 0.0.0.255
access-list 2 permit 10.4.0.0 0.0.0.255
access-list 2 permit 10.6.0.0 0.0.0.255
```

### NAT Pool Configuration

The configured public address pool is:

```cisco
ip nat pool POOL1 203.0.113.200 203.0.113.207 netmask 255.255.255.248
```

Associate ACL 2 with POOL1 and enable PAT:

```cisco
ip nat inside source list 2 pool POOL1 overload
```

The `overload` keyword enables multiple internal hosts to share the configured public address pool through port translation.

**Configuration note:** The configured pool range includes the network and broadcast addresses of the specified /29 subnet. The command above reflects the running configuration and is documented as configured, not as a corrected address allocation.

### Internet Connectivity Verification

Test Internet connectivity from internal clients by pinging:

`jeremysitlab.com`

Verify the NAT translations on R1:

```cisco
show ip nat translations
show ip nat statistics
```

### WAN Failover Configuration and Testing

R1 is configured with a primary static default route and a floating static default route to provide WAN redundancy.

The configured routes are:

```cisco
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip route 0.0.0.0 0.0.0.0 203.0.113.5 2
```

The primary route has an administrative distance of 1. The floating route has an administrative distance of 2 and becomes active when the primary route is no longer available.

OSPF is configured with `default-information originate` to advertise the default route to the internal network.

#### Operational Failover Test

The WAN failover test was performed on R1 in Cisco Packet Tracer by temporarily disabling the primary WAN interface:

`GigabitEthernet0/0/0`

The following checks were performed:

1. **Initial state:** Verified that the primary default route via `203.0.113.1` was active with an administrative distance of 1.
2. **Failover:** Disabled the primary WAN interface and verified that the floating static route via `203.0.113.5` became active with an administrative distance of 2.
3. **Backup connectivity:** Verified connectivity through the secondary WAN path by successfully pinging `203.0.113.5` and `jeremysitlab.com`.
4. **Primary route restoration:** Re-enabled the primary WAN interface and verified that the primary default route via `203.0.113.1` was restored.

The following commands were used during verification:

```cisco
show ip route 0.0.0.0
show ip interface brief
ping 203.0.113.5
ping jeremysitlab.com
```

**Verification Result:** WAN failover and primary route restoration were successfully verified on R1 within the simulated environment.

#### OSPF Default Route Propagation

Although OSPF is configured with `default-information originate`, propagation of the default route to internal Core and Distribution switches was not independently verified during the WAN failover test.

Therefore, the test results confirm static route failover and connectivity on R1, but do not establish end-to-end OSPF default route propagation during the failover event.

### WAN Failover Evidence

Screenshots documenting the operational test are available in the following evidence directory:

[WAN Failover Verification Evidence](../evidence/wan-failover/README.md)

The evidence includes:

- Primary default route before failover.
- Secondary default route active during failover.
- Successful connectivity through the backup WAN path.
- Primary default route restored after re-enabling the primary interface.

## 11. LLDP Configuration

Link Layer Discovery Protocol (LLDP) is used for network neighbor discovery, while Cisco Discovery Protocol (CDP) is disabled.

Enable LLDP on the routers and switches:

```cisco
lldp run
```

Disable CDP globally:

```cisco
no cdp run
```

On each Access switch, LLDP transmission is disabled on the end-device access port FastEthernet0/1:

```cisco
interface FastEthernet0/1
 no lldp transmit
```

This maintains LLDP neighbor discovery while preventing unnecessary advertisements on the specified access ports.

## Verification

The following commands can be used to verify the network services and management configuration.

### DHCP

```cisco
show ip dhcp pool
show ip dhcp binding
show running-config
```

### DHCP Relay

```cisco
show running-config interface vlan 10
show ip interface vlan 10
```

### DNS

```cisco
nslookup google.com
nslookup youtube.com
ping jeremysitlab.com
```

### NTP

```cisco
show ntp status
show ntp associations
show running-config
```

### SNMP

```cisco
show running-config | include snmp-server
```

### Syslog

```cisco
show logging
```

### FTP and IOS

```cisco
show version
show boot
dir flash:
```

### SSH

```cisco
show ip ssh
show crypto key mypubkey rsa
show access-lists 1
show running-config
```

### NAT and PAT

```cisco
show ip nat translations
show ip nat statistics
show access-lists 2
```

### WAN Failover

```cisco
show ip route 0.0.0.0
show ip route
ping jeremysitlab.com
```

### LLDP

```cisco
show lldp
show lldp neighbors
show lldp neighbors detail
```

## Related Documentation

- [Initial Device Configuration](01-initial-device-configuration.md)
- [VLANs, Layer 2 and EtherChannel](02-vlans-layer2-etherchannel.md)
- [IP Addressing, Layer 3 EtherChannel and HSRP](03-ip-addressing-layer3-etherchannel-hsrp.md)
- [Rapid Spanning Tree Protocol](04-rapid-spanning-tree-protocol.md)
- [OSPF and Static Routing](05-ospf-and-static-routing.md)
- [Network Evidence Index](../evidence/README.md)
- [Network Configuration Index](../configurations/README.md)

## Implementation Notes

The laboratory uses R1 as the centralized DHCP and NTP server, while SRV1 provides DNS, FTP and Syslog services.

DHCP relay allows clients in multiple VLANs and office environments to obtain their addressing information from a single server.

NTP authentication is configured across the network infrastructure. Packet Tracer synchronization behaviour and the observed NTP association states are documented separately from the intended configuration.

Syslog forwarding is configured towards SRV1. Local buffer size, logging severity and remote server information were verified using `show logging` on all Distribution and Access switches.

NAT and PAT provide the configured address translation mechanisms for Internet connectivity and external access to SRV1.

SSH, SNMPv2c and Syslog provide remote administration, network monitoring and centralized event logging.

The WAN redundancy configuration uses primary and floating static default routes, with OSPF distributing the default route to the internal network. The WAN redundancy configuration uses primary and floating static default routes, with OSPF distributing the default route to the internal network. Static route failover and primary route restoration were successfully verified on R1. OSPF default route propagation during the failover event was not independently verified.

## Reference

Original laboratory: Jeremy's IT Lab – CCNA MEGA Lab.


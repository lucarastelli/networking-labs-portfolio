
# 06 – Network Services and Management

## Overview

This section covers the implementation of centralized network services and management protocols across the enterprise network.

R1 provides DHCP and NTP services, while SRV1 hosts DNS, FTP and Syslog services.

The network infrastructure also implements SNMPv2c for monitoring, SSH for secure remote administration, NAT/PAT for Internet connectivity and LLDP for neighbor discovery.

## Configuration Objectives

The following technologies and configurations are covered:

- Centralized DHCP server configuration on R1.
- DHCP relay configuration on Distribution switches.
- DNS records and client configuration.
- NTP server and authenticated NTP clients.
- SNMPv2c read-only community configuration.
- Centralized Syslog logging.
- FTP-based IOS image transfer and upgrade.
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

The DHCP pools use the domain name:

`jeremysitlab.com`

The Management pools also include DHCP Option 43 to provide the Wireless LAN Controller address:

`10.0.0.7`

### Configuration Example

Exclude the first ten usable addresses:

```cisco
ip dhcp excluded-address 10.0.0.1 10.0.0.10
ip dhcp excluded-address 10.1.0.1 10.1.0.10
ip dhcp excluded-address 10.2.0.1 10.2.0.10
```

Example DHCP pool:

```cisco
ip dhcp pool A-PC
 network 10.1.0.0 255.255.255.0
 default-router 10.1.0.1
 dns-server 10.5.0.4
 domain-name jeremysitlab.com
```

## 2. DHCP Relay Configuration

The Distribution switches forward DHCP broadcast requests from wired clients to R1.

The DHCP server is reached through R1's Loopback0 interface:

`10.0.0.76`

Configure the DHCP relay on the appropriate Distribution switch SVIs:

```cisco
interface Vlan10
 ip helper-address 10.0.0.76
```

The relay configuration is applied to the Management, PC, Phone and Servers VLANs where DHCP relay is required.

This allows clients in different VLANs to obtain IP addresses from the centralized DHCP server.

## 3. DNS Configuration

SRV1 operates as the centralized DNS server.

Its IP address is:

`10.5.0.4/24`

The following DNS records are configured on SRV1:

| Domain Name | IPv4 Address |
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
ntp server 216.239.35.0
ntp master 5
```

R1 is configured as a Stratum 5 NTP server for the internal network.

### NTP Authentication

All Core, Distribution and Access switches use R1's Loopback0 address as their NTP server.

The configuration uses authenticated NTP communication with:

- Authentication key: 1
- Authentication password: ccna
- Authentication algorithm: MD5

Example client configuration:

```cisco
ntp authentication-key 1 md5 ccna
ntp authenticate
ntp trusted-key 1
ntp server 10.0.0.76 key 1
```

### Packet Tracer Verification Notes

NTP synchronization can take considerable time in Cisco Packet Tracer. Immediate synchronization is not required to continue the laboratory.

During verification on ASW-A1, `show ntp associations` showed responses from 10.0.0.33 and 10.0.0.37. The association with 10.0.0.33 was marked as the selected peer (`*`).

The association with R1's Loopback0 address, 10.0.0.76, showed a reach value of 0 at the time of verification.

R1's `show ntp status` output also reported that the device was unsynchronized, while its configured external NTP peer showed an `.INIT.` state and a reach value of 0.

These observations document the NTP behaviour in the Packet Tracer simulation at the time of testing. They do not, by themselves, establish a configuration failure. The configured NTP settings were retained in accordance with the laboratory requirements.

## 5. SNMP Configuration

SNMPv2c is configured on all routers and switches to support network monitoring.

The community string is:

`SNMPSTRING`

The community is configured with read-only permissions.

```cisco
snmp-server community SNMPSTRING RO
```

This permits SNMP GET operations while preventing SNMP SET operations.

## 6. Syslog Configuration

All routers and switches forward their Syslog messages to SRV1.

Syslog server address:

`10.5.0.4`

The configuration uses the debugging severity level to forward messages of all severity levels.

```cisco
logging trap debugging
logging 10.5.0.4
```

Logging to the local buffer is also required, with 8192 bytes reserved for buffered messages:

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

## 7. FTP and IOS Image Upgrade

FTP is used to transfer a new Cisco IOS image from SRV1 to R1.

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

After configuring the boot image, reload R1 and verify that the new IOS version is running.

The previous IOS image can then be removed from flash storage.

## 8. SSH Configuration

Secure Shell (SSH) is configured on all routers and switches to provide encrypted remote management access.

The configuration includes:

- RSA key generation using the largest supported modulus.
- SSH version 2 only.
- Local user authentication.
- Restriction of remote management access using Standard ACL 1.
- SSH-only access to VTY lines.
- Synchronous logging on VTY lines.

### Domain and SSH Configuration

```cisco
ip domain-name jeremysitlab.com
ip ssh version 2
```

Generate the RSA keys using the largest modulus supported by the device.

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

This restricts remote management access to authorized source networks and requires authentication against the local user database.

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

Configure the public address pool:

```cisco
ip nat pool POOL1 203.0.113.200 203.0.113.207 netmask 255.255.255.248
```

Associate ACL 2 with POOL1 and enable PAT:

```cisco
ip nat inside source list 2 pool POOL1 overload
```

The `overload` keyword enables multiple internal hosts to share the public address pool through port translation.

### Internet Connectivity Verification

Test Internet connectivity from internal clients by pinging:

`jeremysitlab.com`

Verify the NAT translations on R1:

```cisco
show ip nat translations
show ip nat statistics
```

### WAN Failover Testing

Verify Internet link redundancy by temporarily disabling R1's primary Internet interface:

```cisco
interface GigabitEthernet0/0/0
 shutdown
```

Test connectivity again using:

```cisco
ping jeremysitlab.com
```

In Packet Tracer, the OSPF `default-information originate` command must be removed and reconfigured during the failover test to update the advertised default route.

Restore the primary interface after testing:

```cisco
interface GigabitEthernet0/0/0
 no shutdown
```

Reapply the OSPF default route advertisement as required.

## 11. LLDP Configuration

Link Layer Discovery Protocol (LLDP) replaces Cisco Discovery Protocol (CDP) as the network neighbor discovery protocol.

Enable LLDP on all routers and switches:

```cisco
lldp run
```

Disable CDP globally:

```cisco
no cdp run
```

On each Access switch, disable LLDP transmission on the end-device access port FastEthernet0/1:

```cisco
interface FastEthernet0/1
 no lldp transmit
```

This maintains LLDP neighbor discovery while preventing unnecessary advertisements on the specified access ports.

## Verification

The following commands are used to verify the network services and management configuration.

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

### LLDP

```cisco
show lldp
show lldp neighbors
show lldp neighbors detail
```

## Implementation Notes

The laboratory uses R1 as the centralized DHCP and NTP server, while SRV1 provides DNS, FTP and Syslog services.

DHCP relay allows clients in multiple VLANs and office environments to obtain their addressing information from a single server.

NTP authentication is configured across the Core, Distribution and Access layers. Packet Tracer synchronization behaviour and the observed NTP association states are documented separately from the intended configuration.

Syslog forwarding is configured towards SRV1. Local buffer size, logging severity and remote server information were verified using `show logging` on all Distribution and Access switches.

NAT and PAT provide Internet connectivity and external access to the internal server infrastructure.

SSH, SNMPv2c and Syslog provide remote administration, network monitoring and centralized event logging.

The WAN redundancy configuration provides an opportunity to test Internet failover using floating static routes and OSPF default route propagation.

## Reference

Original laboratory: Jeremy's IT Lab – CCNA MEGA Lab.


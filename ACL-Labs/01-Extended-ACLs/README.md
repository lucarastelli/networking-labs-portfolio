
# Extended ACLs – Configuration and Troubleshooting

## Objectives

This lab focuses on configuring and verifying numbered and named Extended Access Control Lists (ACLs) on Cisco routers.

The main objectives were:

- Configure extended numbered ACLs.
- Configure extended named ACLs.
- Filter traffic based on source IP, destination IP and protocol.
- Control ICMP and Telnet traffic.
- Apply ACLs to router interfaces in the inbound direction.
- Verify ACL behavior using connectivity tests and ACL match counters.

## Network Topology

The lab topology consists of:

- Router1 connected to Switch1 and Host1.
- Router2 connected to Switch2 and Host2.
- Router1 and Router2 connected through a routed link.

### IP Addressing

| Device | Interface / Network | IP Address |
|---|---|---|
| Router1 | FastEthernet 0/0 | 192.168.100.1/24 |
| Router2 | FastEthernet 0/0 | 192.168.200.1/24 |
| Router1 | Loopback 0 | 172.16.1.1/32 |
| Router2 | Loopback 0 | 172.16.1.2/32 |
| Host1 | LAN | 192.168.100.0/24 |
| Host2 | LAN | 192.168.200.0/24 |

## Task 1 – Extended Numbered ACL on Router1

Configured extended ACL 101 on Router1 to control traffic originating from the 192.168.100.0/24 network.

### ACL Configuration

```cisco
access-list 101 deny icmp 192.168.100.0 0.0.0.255 host 172.16.1.2
access-list 101 permit icmp 192.168.100.0 0.0.0.255 any
access-list 101 permit tcp 192.168.100.0 0.0.0.255 172.16.1.0 0.0.0.3 eq telnet
```

### Interface Application

ACL 101 was applied inbound on Router1 FastEthernet 0/0.

```cisco
interface FastEthernet 0/0
 ip access-group 101 in
```

### Expected Behavior

- ICMP traffic from Host1 to Router2 Loopback 0 (172.16.1.2) is denied.
- Other ICMP traffic from the source network is permitted.
- Telnet traffic to the specified loopback addresses is permitted.

## Task 2 – Extended Named ACL on Router2

Configured the named extended ACL `vtyaccess` on Router2 to control traffic originating from the 192.168.200.0/24 network.

### ACL Configuration

```cisco
ip access-list extended vtyaccess
 5 deny icmp 192.168.200.0 0.0.0.255 192.168.100.0 0.0.0.255
 10 permit tcp 192.168.200.0 0.0.0.255 172.16.1.0 0.0.0.3 eq telnet
 20 permit icmp 192.168.200.0 0.0.0.255 any
```

### Interface Application

ACL `vtyaccess` was applied inbound on Router2 FastEthernet 0/0.

```cisco
interface FastEthernet 0/0
 ip access-group vtyaccess in
```

### Expected Behavior

- ICMP traffic from the 192.168.200.0/24 network to the 192.168.100.0/24 network is denied.
- Telnet traffic to the specified loopback addresses is permitted.
- Other ICMP traffic from the source network is permitted.

## Verification and Results

Connectivity tests were performed from both hosts using ping and Telnet.

### Host1 Verification

| Destination | Test | Result |
|---|---|---|
| 172.16.1.1 – Router1 Loopback 0 | Ping | Successful |
| 192.168.200.1 – Router2 LAN interface | Ping | Successful |
| 172.16.1.2 – Router2 Loopback 0 | Ping | Blocked |
| 172.16.1.1 – Router1 Loopback 0 | Telnet | Successful |
| 172.16.1.2 – Router2 Loopback 0 | Telnet | Successful |

### Host2 Verification

| Destination | Test | Result |
|---|---|---|
| 172.16.1.1 – Router1 Loopback 0 | Ping | Successful |
| 172.16.1.2 – Router2 Loopback 0 | Ping | Successful |
| 172.16.1.1 – Router1 Loopback 0 | Telnet | Successful |
| 172.16.1.2 – Router2 Loopback 0 | Telnet | Successful |

### ACL Verification

The following commands were used to inspect the ACL configurations and their application:

```cisco
show access-lists
show ip interface FastEthernet 0/0
```

The ACL match counters confirmed that the configured rules were matching traffic.

**Router1 – ACL 101**

| Sequence | Action | Matches |
|---|---|---:|
| 10 | Deny ICMP to 172.16.1.2 | 10 |
| 20 | Permit ICMP to any destination | 15 |
| 30 | Permit Telnet to specified loopbacks | 2 |

**Router2 – ACL vtyaccess**

| Sequence | Action | Matches |
|---|---|---:|
| 5 | Deny ICMP to 192.168.100.0/24 | 15 |
| 10 | Permit Telnet to specified loopbacks | 3 |
| 20 | Permit ICMP to any destination | 5 |

## Key Learnings

- Extended ACLs can filter traffic using source addresses, destination addresses and protocols.
- Standard and extended ACLs have different filtering capabilities.
- Extended ACLs are generally placed close to the source network.
- Inbound ACLs filter packets as they enter an interface.
- ACL statements are processed sequentially, and the first matching statement determines the action.
- Sequence numbers allow ACL rules to be inserted in a specific order.
- The implicit deny rule blocks traffic that does not match an explicit permit statement.
- ACL match counters and interface verification commands are useful troubleshooting tools.

## Tools Used

- Boson NetSim
- Cisco IOS CLI
- Cisco Extended ACLs
- Ping and Telnet connectivity testing

## Project Files

- `configurations/` – Router configuration files.
- `screenshots/` – Network topology, ACL configurations, interface verification and connectivity test results.


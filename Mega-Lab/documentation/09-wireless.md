
# 09 – Wireless LAN and WLC Configuration

## Overview

This section covers the implementation of centralized wireless network management using a Cisco Wireless LAN Controller (WLC) and Lightweight Wireless Access Points (LWAPs).

The wireless infrastructure provides connectivity for wireless clients across the enterprise network through a dedicated Wi-Fi VLAN.

WLC1 centrally manages the wireless access points and controls WLAN configuration, authentication and wireless network access.

The wireless infrastructure is deployed in Office A and Office B.

## Quick Navigation

| Section | Description |
|---|---|
| [WLC Management](#1-wireless-lan-controller-management) | Controller management access |
| [Dynamic Interface](#2-dynamic-interface-configuration) | Wi-Fi VLAN and IP addressing |
| [WLAN Configuration](#3-wlan-configuration) | WLAN profile and SSID |
| [Wireless Security](#4-wireless-security-configuration) | WPA2-PSK and AES |
| [LWAP Association](#5-lightweight-access-point-association) | Access Point deployment |
| [Verification](#verification) | Configuration and operational checks |
| [Implementation Notes](#implementation-notes) | Design considerations and limitations |
| [Related Documentation](#related-documentation) | Project documentation and configurations |

## Configuration Objectives

The following requirements are covered:

- Access the WLC1 web management interface.
- Configure a dynamic interface for the Wi-Fi network.
- Associate the dynamic interface with VLAN 40.
- Configure the wireless network IP addressing and DHCP server settings.
- Create and enable a WLAN profile.
- Configure the SSID and WLAN security settings.
- Enable WPA2 security with AES encryption.
- Configure Pre-Shared Key authentication.
- Verify that both Lightweight Access Points associate with WLC1.

## 1. Wireless LAN Controller Management

WLC1 provides centralized management of the wireless infrastructure.

The WLC management interface is accessible through the following address:

| Component | Configuration |
|---|---|
| Device | WLC1 |
| Management IP | 10.0.0.7 |
| Management Protocol | HTTPS |
| Management URL | https://10.0.0.7 |

The controller is accessed from a PC connected to the enterprise network.

## 2. Dynamic Interface Configuration

A dedicated dynamic interface is configured on WLC1 for the wireless client network.

The interface connects the wireless WLAN to VLAN 40.

### Dynamic Interface Parameters

| Parameter | Value |
|---|---|
| Interface Name | Wi-Fi |
| VLAN ID | 40 |
| Port Number | 1 |
| IP Address | 10.6.0.4 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.6.0.1 |
| DHCP Server | 10.0.0.76 |

The dynamic interface provides the Layer 3 connectivity required for the wireless client network.

### IP Addressing Note

The WLC dynamic interface uses `10.6.0.4`.

The original MEGA Lab video shows `10.6.0.2`, but this address is already assigned to DSW-A1's VLAN 40 interface.

Using `10.6.0.4` avoids an IP address conflict.

## 3. WLAN Configuration

A wireless LAN profile is created and enabled on WLC1.

### WLAN Parameters

| Parameter | Value |
|---|---|
| Profile Name | Wi-Fi |
| WLAN ID | 1 |
| SSID | Wi-Fi |
| Status | Enabled |
| Dynamic Interface | Wi-Fi |

The WLAN is associated with the previously configured dynamic interface.

This maps wireless client traffic to VLAN 40.

## 4. Wireless Security Configuration

The WLAN uses WPA2 security with AES encryption and Pre-Shared Key authentication.

### Security Parameters

| Parameter | Configuration |
|---|---|
| Security Policy | WPA2 |
| Encryption | AES |
| Authentication | Pre-Shared Key (PSK) |
| Security Mode | WPA2-PSK |

The configured security policy provides encrypted wireless communication and password-based client authentication.

## 5. Lightweight Access Point Association

Two Lightweight Wireless Access Points are deployed across the enterprise network.

| Access Point | Location | Wireless Controller |
|---|---|---|
| LWAP1 | Office A | WLC1 |
| LWAP2 | Office B | WLC1 |

Both access points operate in lightweight mode and are designed to be centrally managed by WLC1.

FlexConnect is not used in this implementation.

The controller manages the wireless access points and distributes the configured WLAN settings.

## Verification

The following checks are used to verify the wireless infrastructure.

### WLC Verification

- Confirm that the WLC management interface is accessible.
- Verify the dynamic interface configuration.
- Confirm VLAN 40 association.
- Verify the dynamic interface IP address and DHCP server settings.
- Confirm that the Wi-Fi WLAN is enabled.
- Verify the SSID and security configuration.

### Lightweight Access Point Verification

- Confirm that LWAP1 successfully associates with WLC1.
- Confirm that LWAP2 successfully associates with WLC1.
- Verify that both access points are visible in the controller management interface.
- Confirm that the wireless WLAN is available through the managed access points.

### Wireless Client Verification

- Verify that wireless clients can detect the Wi-Fi SSID.
- Check wireless association and authentication where supported.
- Test client IP address assignment and network connectivity where supported by Packet Tracer.

### Verification Scope

WLC configuration, WLAN settings, security parameters and LWAP association should be considered separate verification objectives.

Successful access point association does not, by itself, prove that wireless clients can obtain DHCP addresses or communicate across the network.

## Implementation Notes

The wireless infrastructure uses centralized management through WLC1.

The dedicated Wi-Fi VLAN separates wireless client traffic from the other enterprise network segments.

The dynamic interface connects the WLAN to the appropriate VLAN and provides the required gateway and DHCP server information.

WPA2-PSK with AES encryption provides wireless network security.

### IP Addressing Consideration

The WLC dynamic interface uses `10.6.0.4` instead of `10.6.0.2` to avoid conflicting with the existing DSW-A1 VLAN 40 interface address.

### Cisco Packet Tracer Limitations

This laboratory was implemented using Cisco Packet Tracer.

Packet Tracer has limitations in its wireless implementation.

In particular, wireless clients may not successfully obtain an IP address from the configured Wi-Fi DHCP pool.

This behavior is documented as a limitation observed in the laboratory instructions and simulation environment. It should not automatically be interpreted as an incorrect WLC or WLAN configuration.

Verification therefore distinguishes between:

- Wireless controller configuration.
- Lightweight Access Point association.
- WLAN availability and security configuration.
- Wireless client DHCP and connectivity behavior.

Where available, screenshots of the WLC interface and relevant verification results can be included as supporting evidence.

## Related Evidence

- [Wireless Verification Evidence](../evidence/wireless/README.md)

## Related Documentation

- [Main Project README](../README.md)
- [Network Evidence Index](../evidence/README.md)
- [Network Configurations](../configurations/README.md)
- [Access Switch Configurations](../configurations/access/README.md)
- [VLANs, Layer 2 and EtherChannel](02-vlans-layer2-etherchannel.md)
- [IP Addressing, Layer 3 EtherChannel and HSRP](03-ip-addressing-layer3-etherchannel-hsrp.md)
- [Network Services and Management](06-network-services-and-management.md)

## Reference

Original laboratory: Jeremy's IT Lab – CCNA MEGA Lab.

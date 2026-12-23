
# 01 – Initial Device Configuration

## Overview

The initial configuration establishes the basic identity and access security settings on all routers and switches in the network infrastructure.

This phase prepares network devices for subsequent configuration and management activities.

## Configuration Objectives

The following requirements were implemented across all routers and switches:

- Configure the appropriate hostname on each device.
- Configure the privileged EXEC mode password.
- Create a local user account for authentication.
- Configure console access using local user authentication.
- Set a 30-minute console inactivity timeout.
- Enable synchronous logging on the console line.

## 1. Hostname Configuration

Each router and switch was assigned its appropriate hostname according to the network topology.

```cisco
configure terminal
hostname DEVICE-NAME
```

## 2. Enable Secret Configuration

Configure the privileged EXEC mode password:

```cisco
enable secret jeremysitlab
```

Use Type 9 hashing (scrypt) when supported by the device. Otherwise, use Type 5 hashing.

## 3. Local User Authentication

Create the local user account used for device authentication:

```cisco
username cisco secret ccna
```

Use Type 9 hashing when supported; otherwise, use Type 5 hashing.

## 4. Console Line Configuration

Configure the console line to authenticate users against the local user database.

```cisco
line console 0
 login local
 exec-timeout 30 0
 logging synchronous
```

Configuration details:

- `login local`: Requires authentication using the locally configured user account.
- `exec-timeout 30 0`: Disconnects inactive console sessions after 30 minutes.
- `logging synchronous`: Prevents system messages from interrupting command-line input.

## 5. Verification

The following commands can be used to inspect the configuration:

```cisco
show running-config
show running-config | section line con 0
show running-config | include hostname
show running-config | include username
show running-config | include enable secret
```

Verify that:

- Each device has the appropriate hostname.
- The enable secret is configured.
- The local user account exists.
- Console authentication uses the local database.
- The inactivity timeout is set to 30 minutes.
- Synchronous logging is enabled.

## Implementation Notes

The initial device configuration provides a consistent authentication and management baseline across the network infrastructure.

Password hashing was configured according to the capabilities of the simulated device platform.

## Reference

Original laboratory: Jeremy's IT Lab – CCNA MEGA Lab.


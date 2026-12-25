
# 01 – Initial Device Configuration

## Overview

The initial configuration establishes the basic identity and access security settings across all routers and switches in the Enterprise Network Mega Lab.

This phase provides a consistent baseline for device identification, privileged access and local console authentication before implementing the remaining network technologies.

## Quick Navigation

| Section | Description |
|---|---|
| [Hostname Configuration](#1-hostname-configuration) | Device identification |
| [Enable Secret Configuration](#2-enable-secret-configuration) | Privileged EXEC authentication |
| [Local User Authentication](#3-local-user-authentication) | Local user account and password hashing |
| [Console Line Configuration](#4-console-line-configuration) | Console authentication and session settings |
| [Verification](#5-verification) | Configuration verification commands |
| [Implementation Notes](#implementation-notes) | Configuration considerations and limitations |
| [Related Documentation](#related-documentation) | Project documentation and configurations |

## Configuration Objectives

The following requirements were implemented across all routers and switches:

- Configure the appropriate hostname on each device.
- Configure the privileged EXEC password using Type 9 scrypt hashing where supported, otherwise Type 5.
- Create the local user account `cisco` using Type 9 scrypt hashing where supported, otherwise Type 5.
- Configure console authentication using the local user database.
- Set a 30-minute console inactivity timeout.
- Enable synchronous logging on the console line.

## 1. Hostname Configuration

Each router and switch was assigned a hostname according to its role in the network topology.

```cisco
configure terminal
hostname DEVICE-NAME
```

The hostname identifies the device in the Cisco IOS command-line interface and in configuration outputs.

## 2. Enable Secret Configuration

Configure the privileged EXEC password using the scrypt hashing algorithm:

```cisco
enable algorithm-type scrypt secret jeremysitlab
```

This command explicitly requests Type 9 scrypt hashing for the enable secret.

On platforms that do not support this command or hashing algorithm, Type 5 hashing is used as the alternative, according to the original lab requirements.

## 3. Local User Authentication

Create the local user account used for device authentication:

```cisco
username cisco algorithm-type scrypt secret ccna
```

The `algorithm-type scrypt` keyword explicitly requests Type 9 hashing for the local user's secret.

Where Type 9 is not supported by the simulated device platform, Type 5 hashing is used as the alternative.

The local account is subsequently used for console authentication.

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

The following commands can be used to inspect the initial device configuration.

### Device Identity

```cisco
show running-config | include hostname
```

Verify that the hostname matches the device's assigned role in the network topology.

### Privileged EXEC and Local User Credentials

```cisco
show running-config | include enable secret
show running-config | include username
```

Verify that the enable secret and local user account are configured.

The running configuration displays the stored password hashes rather than the original plaintext passwords.

Check the hash type:

- Type 9: scrypt.
- Type 5: MD5-based password hash.

### Console Configuration

```cisco
show running-config | section line con 0
```

Verify that the console configuration includes:

- `login local`
- `exec-timeout 30 0`
- `logging synchronous`

### Verification Scope

The initial configuration requirements apply to all routers and switches in the laboratory.

The exported device configurations provide configuration evidence for the implemented settings.

## Implementation Notes

The initial device configuration provides a consistent authentication and management baseline across the network infrastructure.

Type 9 scrypt hashing was explicitly requested through the `algorithm-type scrypt` keyword for both the privileged EXEC secret and the local user secret.

Where the simulated device platform did not support Type 9 hashing, Type 5 was used as the alternative.

The 30-minute inactivity timeout applies to the console line, as specified in the original laboratory requirements.

## Related Documentation

- [Main Project README](../README.md)
- [Device Configurations](../configurations/README.md)
- [Core Switch Configurations](../configurations/core/README.md)
- [Distribution Switch Configurations](../configurations/distribution/README.md)
- [Access Switch Configurations](../configurations/access/README.md)
- [Verification Evidence Index](../evidence/README.md)

## Reference

Original laboratory: Jeremy's IT Lab – CCNA MEGA Lab.

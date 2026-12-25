
# Access Switch Verification Evidence

This directory contains verification screenshots collected from all six Access Switches in the Enterprise Network Mega Lab.

## VTP Verification

The `show vtp status` command was used to verify the following parameters:

- VTP version: 2.
- VTP domain name: `JeremysITLab`.
- VTP operating mode: Client.
- VLAN database and configuration revision.

### VTP Evidence

#### Office A

**ASW-A1**

[![ASW-A1 VTP Verification](ASW-A1-vtp-verification.png)](ASW-A1-vtp-verification.png)

**ASW-A2**

[![ASW-A2 VTP Verification](ASW-A2-vtp-verification.png)](ASW-A2-vtp-verification.png)

**ASW-A3**

[![ASW-A3 VTP Verification](ASW-A3-vtp-verification.png)](ASW-A3-vtp-verification.png)

#### Office B

**ASW-B1**

[![ASW-B1 VTP Verification](ASW-B1-vtp-verification.png)](ASW-B1-vtp-verification.png)

**ASW-B2**

[![ASW-B2 VTP Verification](ASW-B2-vtp-verification.png)](ASW-B2-vtp-verification.png)

**ASW-B3**

[![ASW-B3 VTP Verification](ASW-B3-vtp-verification.png)](ASW-B3-vtp-verification.png)

## Syslog Verification

The `show logging` command was used to inspect the local logging buffer and remote Syslog configuration on all six Access Switches.

The verification covers:

- Local logging buffer size of 8192 bytes.
- Configured logging severity level.
- Remote Syslog server configuration.

### Syslog Evidence

#### Office A

**ASW-A1**

[![ASW-A1 Syslog Verification](ASW-A1-logging-verification.png)](ASW-A1-logging-verification.png)

**ASW-A2**

[![ASW-A2 Syslog Verification](ASW-A2-logging-verification.png)](ASW-A2-logging-verification.png)

**ASW-A3**

[![ASW-A3 Syslog Verification](ASW-A3-logging-verification.png)](ASW-A3-logging-verification.png)

#### Office B

**ASW-B1**

[![ASW-B1 Syslog Verification](ASW-B1-logging-verification.png)](ASW-B1-logging-verification.png)

**ASW-B2**

[![ASW-B2 Syslog Verification](ASW-B2-logging-verification.png)](ASW-B2-logging-verification.png)

**ASW-B3**

[![ASW-B3 Syslog Verification](ASW-B3-logging-verification.png)](ASW-B3-logging-verification.png)

## Verification Commands

The following commands were executed in privileged EXEC mode:

```cisco
show vtp status
show logging
```

## Environment

- Cisco Packet Tracer
- Cisco IOS command-line interface

## Configuration Export and Operational Verification Notes

The exported running-configuration files do not display the following configuration commands:

- `vtp mode client`
- `logging buffered 8192`

However, these settings were configured during the laboratory implementation and were independently checked using operational verification commands.

### VTP Operating Mode

The `show vtp status` output collected from the Access switches reports:

- VTP version 2.
- VTP domain name: `JeremysITLab`.
- VTP operating mode: Client.

This operational output provides evidence of the VTP mode observed on the devices, despite the absence of the `vtp mode client` command in the exported running configurations.

### Local Syslog Buffer

The `show logging` output collected from the Access switches reports a local logging buffer size of 8192 bytes.

This provides operational evidence of the configured buffer size, despite the absence of the `logging buffered 8192` command in the exported running configurations.

The original configuration exports have been retained without manual modification. Operational verification screenshots are included to document the observed device state and provide additional evidence where the exported configurations do not display these settings.

## Related Documentation

- [Main Project README](../../README.md)
- [Evidence Index](../README.md)
- [Network Configurations](../../configurations/README.md)
- [Access Switch Configurations](../../configurations/access/README.md)


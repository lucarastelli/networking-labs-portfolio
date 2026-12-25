
# Distribution Switch Verification Evidence

This directory contains operational verification screenshots collected from all four Distribution Layer switches in the Enterprise Network Mega Lab.

## Syslog Verification

The following screenshots show the output of the `show logging` command on each Distribution switch.

### DSW-A1

[![DSW-A1 Syslog Verification](DSW-A1-logging-verification.png)](DSW-A1-logging-verification.png)

### DSW-A2

[![DSW-A2 Syslog Verification](DSW-A2-logging-verification.png)](DSW-A2-logging-verification.png)

### DSW-B1

[![DSW-B1 Syslog Verification](DSW-B1-logging-verification.png)](DSW-B1-logging-verification.png)

### DSW-B2

[![DSW-B2 Syslog Verification](DSW-B2-logging-verification.png)](DSW-B2-logging-verification.png)

## Verified Configuration

The command outputs confirm the following operational parameters:

- Local logging buffer configured with a size of 8192 bytes.
- Logging severity level set to debugging.
- Remote Syslog destination configured as `10.5.0.4`.
- No dropped or rate-limited Syslog messages at the time of verification.

## Verification Command

The following command was executed on each Distribution switch:

```cisco
show logging
```

## Environment

- Cisco Packet Tracer
- Commands executed in privileged EXEC mode

## Related Documentation

- [Main Project README](../../README.md)
- [Evidence Index](../README.md)
- [Network Configurations](../../configurations/README.md)
- [Distribution Switch Configurations](../../configurations/distribution/README.md)


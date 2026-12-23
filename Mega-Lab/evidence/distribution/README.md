
# Distribution Switch Verification Evidence

This directory contains verification outputs collected from the four Distribution Layer switches in the Enterprise Network Mega Lab.

## Logging Verification

The following screenshots show the output of the `show logging` command on each device.

| Device | Evidence |
|---|---|
| DSW-A1 | `DSW-A1-logging-verification.png` |
| DSW-A2 | `DSW-A2-logging-verification.png` |
| DSW-B1 | `DSW-B1-logging-verification.png` |
| DSW-B2 | `DSW-B2-logging-verification.png` |

## Verified Configuration

The command outputs confirm:

- Local logging buffer configured with a size of 8192 bytes.
- Logging severity level set to debugging.
- Remote Syslog destination configured as `10.5.0.4`.
- No dropped or rate-limited Syslog messages at the time of verification.

## Verification Command

```cisco
show logging
```

**Environment:** Cisco Packet Tracer.




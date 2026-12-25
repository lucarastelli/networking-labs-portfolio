
# NTP Verification Evidence

This directory contains operational verification screenshots related to the Network Time Protocol (NTP) implementation in the Enterprise Network Mega Lab.

## Evidence Overview

The following screenshots document the NTP status of R1 and the NTP associations observed on ASW-A1.

### R1 – NTP Status

**Screenshot:** `R1-ntp-status.png`

Captured using:

```cisco
show ntp status
```

The output reports that R1 is currently unsynchronized, with stratum 16 and no reference clock.

[![R1 NTP Status](R1-ntp-status.png)](R1-ntp-status.png)

### ASW-A1 – NTP Associations

**Screenshot:** `ASW-A1-ntp-associations.png`

Captured using:

```cisco
show ntp associations
```

The output shows the NTP associations observed on ASW-A1:

- `10.0.0.33` is the selected NTP peer.
- `10.0.0.37` is another configured NTP association.
- `10.0.0.76`, corresponding to R1's Loopback0 address, has a reach value of 0.

[![ASW-A1 NTP Associations](ASW-A1-ntp-associations.png)](ASW-A1-ntp-associations.png)

## Implementation Notes

These screenshots document the NTP behaviour observed during verification in Cisco Packet Tracer.

NTP synchronization may take considerable time in the simulation. The observed synchronization state is documented separately from the intended configuration.

### Observed Synchronization Limitations

Two issues were observed during NTP verification:

**1. R1 – Upstream NTP synchronization**

R1 is configured with an external NTP server, but the association remained in the `.INIT.` state with a reach value of 0 during verification. Consequently, R1 reported an unsynchronized state, stratum 16 and no reference clock.

**2. Internal switches – NTP synchronization with R1**

The internal switches are configured to use R1's Loopback0 address (`10.0.0.76`) as their NTP server.

However, the association observed on ASW-A1 had a reach value of 0.

The Cisco IOS implementation available in the Packet Tracer environment does not expose the `ntp source` command. Therefore, it was not possible to explicitly configure Loopback0 as the source interface for NTP packets using this command.

This represents a simulation and command-availability limitation encountered during implementation and verification.

The intended NTP configuration was retained in accordance with the laboratory requirements. Successful end-to-end NTP synchronization was not confirmed.

## Related Documentation

- [Main Project README](../../README.md)
- [Evidence Index](../README.md)
- [Network Configurations](../../configurations/README.md)



# NTP Verification Evidence

This directory contains operational verification outputs related to the Network Time Protocol (NTP) configuration implemented in the Mega Lab.

## Evidence Files

### R1 – NTP Status

**File:** `R1-ntp-status.png`

Captured using:

```cisco
show ntp status
```

The output reports that R1 is currently unsynchronized, with stratum 16 and no reference clock.

### ASW-A1 – NTP Associations

**File:** `ASW-A1-ntp-associations.png`

Captured using:

```cisco
show ntp associations
```

The output shows the NTP associations observed on ASW-A1:

- `10.0.0.33` is the selected NTP peer.
- `10.0.0.37` is another configured NTP association.
- `10.0.0.76`, corresponding to R1's Loopback0 address, has a reach value of 0.

## Implementation Notes

These screenshots document the NTP behaviour observed during verification in Cisco Packet Tracer.

NTP synchronization may take considerable time in the simulation. The observed synchronization state is documented separately from the intended configuration.



# Port Security Evidence

This directory contains Port Security verification screenshots collected from all six Access switches in the Enterprise Network Mega Lab.

Port Security is configured on the FastEthernet0/1 interface of each Access switch.

## Verification Scope

The screenshots document the following operational parameters:

- Port Security status
- Maximum allowed MAC addresses
- Currently learned secure MAC addresses
- Violation mode
- Sticky MAC address learning
- Security violation counter

## Access Switch Verification

| Device | Maximum MAC Addresses | Screenshot |
|---|---:|---|
| ASW-A1 | 1 | ![ASW-A1 Verification](ASW-A1-port-security.png) |
| ASW-A2 | 2 | ![ASW-A2 Verification](ASW-A2-port-security.png) |
| ASW-A3 | 2 | ![ASW-A3 Verification](ASW-A3-port-security.png) |
| ASW-B1 | 1 | ![ASW-B1 Verification](ASW-B1-port-security.png) |
| ASW-B2 | 2 | ![ASW-B2 Verification](ASW-B2-port-security.png) |
| ASW-B3 | 1 | ![ASW-B3 Verification](ASW-B3-port-security.png) |

## Verification Results

The collected outputs confirmed:

- Port Security enabled on all six FastEthernet0/1 interfaces.
- Sticky MAC address learning configured.
- `restrict` violation mode configured.
- Correct maximum MAC address limits.
- One learned secure MAC address on each inspected interface.
- All six interfaces operational in the `Secure-up` state.
- Zero recorded security violations at the time of inspection.

## Related Documentation

For configuration objectives, implementation details and verification procedures, refer to:

- [Network Security Documentation](../../../documentation/07-network-security.md)

- [Access Switch Configurations](../../../configurations/access/README.md)

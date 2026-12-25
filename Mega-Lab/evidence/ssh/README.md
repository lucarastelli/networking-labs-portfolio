
# SSH Verification Evidence

This directory contains screenshots documenting SSH and RSA key verification on network infrastructure devices.

## R1 – SSH and RSA Key Verification

The following screenshot documents RSA key generation and SSH configuration verification on router R1.

![R1 SSH and RSA Key Verification](R1-ssh-rsa-4096-verification.png)

### Verification Commands

```text
show crypto key mypubkey rsa
show ip ssh
```

### RSA Key Generation

RSA keys were generated on R1 using the following command:

```text
crypto key generate rsa
```

The configured RSA modulus size was **4096 bits**.

The screenshot documents the generated RSA keys and the SSH operational status.

### Observed Results

- RSA key pairs are present on R1.
- SSH is enabled and operating with version 2.0.
- Authentication timeout is configured for 120 seconds.
- Authentication retries are set to 3.

### Verification Scope

The screenshot documents RSA key presence and SSH configuration status on R1.

It does not demonstrate a successful remote SSH connection or independently confirm the RSA modulus size.

## Environment

All evidence was collected from a Cisco Packet Tracer simulation environment.

SSH and RSA behavior may differ from real Cisco hardware.

## Related Documentation

- [Main Project README](../../README.md)
- [Network Configurations](../../configurations/README.md)
- [Router Configuration – R1](../../configurations/routers/R1-running-config.txt)

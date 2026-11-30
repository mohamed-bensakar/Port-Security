# Verification Guide

These are the results the configuration is designed to produce. Run each test in Packet Tracer to confirm it.

## Prepare

On each PC, open **Desktop > IP Configuration** and set these test addresses (they are not in the file):

| PC | IP address | Mask |
|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 |
| PC1 | 192.168.1.11 | 255.255.255.0 |

## Test 1: the allowed PC

1. On PC1, run `ping 192.168.1.10`. It should succeed.
2. On Switch0, run:

```text
enable
show port-security
show port-security interface fastEthernet 0/1
show port-security address
```

| Field | Expected |
|---|---|
| Port Security | Enabled |
| Port Status | Secure-up |
| Violation Mode | Restrict |
| Maximum MAC Addresses | 1 |
| Configured MAC Addresses | 1 |

## Test 2: an intruder

1. Delete the cable between PC1 and Fa0/1.
2. Add a new PC (PC2), give it `192.168.1.12`, and connect it to **Fa0/1**.
3. Wait for the link to turn green.
4. On PC2, run `ping 192.168.1.10`. It should fail.
5. On Switch0, run `show port-security interface fastEthernet 0/1`.

Look for a **Security Violation Count** above 0, with the port still **Secure-up**.

## Test 3: restore access

1. Remove PC2 and reconnect PC1 to Fa0/1.
2. Wait for the link, then ping PC0 again. It should succeed.

Close the file without saving if you want to keep it unchanged.

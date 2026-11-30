# Troubleshooting

| Symptom | Likely cause | Check or fix |
|---|---|---|
| Every ping fails | PCs have no IP address | Set the [test addresses](verification.md#prepare) |
| PC1 is blocked | Its MAC differs from the configured one | Compare `ipconfig /all` on PC1 with `show port-security address` |
| Port Status is `Secure-down` | Link is down | Check the cable and the PC |
| Port is `Secure-shutdown` | Mode was changed to shutdown | Remove the unknown device, then `shutdown` and `no shutdown` the port |
| Violation count stays 0 | Intruder sent no traffic | Ping from the intruder PC |

## Replace the allowed PC

```cisco
enable
configure terminal
 interface fastEthernet 0/1
  no switchport port-security mac-address 0007.EC98.67D4
  switchport port-security mac-address <new-mac>
end
write memory
```

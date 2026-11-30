# Finish the Lab

These changes are **not yet applied** to the `.pkt` file or to `configs/`.

## 1. Protect PC0's port

A sticky address is learned automatically from the first device that sends traffic.

```cisco
enable
configure terminal
 interface fastEthernet 1/1
  switchport mode access
  switchport port-security
  switchport port-security mac-address sticky
  switchport port-security violation restrict
end
```

Ping from PC0 so the switch learns its address.

## 2. Shut down the empty ports

```cisco
configure terminal
 interface fastEthernet 2/1
  shutdown
 interface fastEthernet 3/1
  shutdown
 interface fastEthernet 4/1
  shutdown
 interface fastEthernet 5/1
  shutdown
end
```

## 3. Basic hardening

```cisco
configure terminal
 hostname SW-ACCESS
 enable secret <your-password>
end
```

Also protect console and VTY access with your own passwords. Never publish real ones.

## 4. Save

```cisco
write memory
```

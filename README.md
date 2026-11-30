<div align="center">

# 🔐 Switch Port Security Lab

**One switch port, one allowed MAC address.**

![Cisco IOS](https://img.shields.io/badge/Cisco-IOS-1BA0D7)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-8.2.2-orange)
![Security](https://img.shields.io/badge/Security-Port%20Security-yellow)
![Level](https://img.shields.io/badge/Level-CCNA-blue)

![Port security lab topology](images/topology.svg)

</div>

## 📑 Contents

- [Overview](#-overview)
- [Port Status](#-port-status)
- [Configuration](#-configuration)
- [Violation Modes](#-violation-modes)
- [Run the Lab](#-run-the-lab)
- [Repository Structure](#-repository-structure)

## 🔎 Overview

Port security limits which devices can use a switch port, based on their MAC address. In this Cisco Packet Tracer lab, port **Fa0/1** accepts only **PC1**. Frames from any other address are dropped and counted, while the port stays up.

| Switches | PCs | Protected ports | Allowed addresses | Violation mode |
|:---:|:---:|:---:|:---:|:---:|
| 1 (Switch-PT) | 2 | 1 | 1 (static) | restrict |

## 🔌 Port Status

| Port | Device | Device MAC address | Port security |
|---|---|---|---|
| Fa0/1 | PC1 | 0007.EC98.67D4 | Enabled |
| Fa1/1 | PC0 | 00E0.F9A5.A781 | Not configured |

Ports Fa2/1 to Fa5/1 are empty and not shut down. All ports are in the default VLAN 1. The PCs have no IP addresses in the file; the [verification guide](docs/verification.md) shows which ones to add for testing.

## ⚙️ Configuration

```cisco
interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security violation restrict
 switchport port-security mac-address 0007.EC98.67D4
```

| Command | Purpose |
|---|---|
| `switchport mode access` | Makes the port an access port, required here for port security |
| `switchport port-security` | Turns the feature on, with a default limit of 1 address |
| `... violation restrict` | Drops unknown frames and counts each violation |
| `... mac-address 0007.EC98.67D4` | Allows PC1's address |

The configuration is saved on the switch. The full file is in [`configs/`](configs/).

## 🚨 Violation Modes

![Comparison of protect, restrict and shutdown](images/violation-modes.svg)

## ▶️ Run the Lab

1. Install **Cisco Packet Tracer 8.2.2** or newer.
2. Clone the repository:
   ```bash
   git clone https://github.com/mohamed-bensakar/Port-Security.git
   ```
3. Open `Port-Security.pkt` and wait for the link lights to turn green.
4. Test allowed and blocked devices with the [verification guide](docs/verification.md).
5. See [troubleshooting](docs/troubleshooting.md) if something differs, and [finish the lab](docs/finish-the-lab.md) to harden the other ports.

## 📂 Repository Structure

```text
Port-Security/
├── README.md
├── Port-Security.pkt
├── configs/              # running-config of the switch
├── docs/
│   ├── cabling.md
│   ├── verification.md
│   ├── troubleshooting.md
│   └── finish-the-lab.md
└── images/
    ├── topology.svg
    └── violation-modes.svg
```

## 👤 Author

**Mohamed Bensakar** · IT Infrastructure | Networking | Cybersecurity
GitHub: [@mohamed-bensakar](https://github.com/mohamed-bensakar)

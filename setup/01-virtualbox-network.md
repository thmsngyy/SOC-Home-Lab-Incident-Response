# 01 – VirtualBox & Lab Network

## Overview

This step installs the hypervisor that runs every machine in the lab and creates an isolated virtual network for them.

- **Hypervisor:** Oracle VirtualBox 7.2.22 (r175245)
- **Host:** Windows 11 laptop, 32 GB RAM
- **Lab network:** VirtualBox NAT Network `SOC-Lab` (`10.10.10.0/24`)

### Why a NAT Network?

| Requirement | NAT Network behavior |
|---|---|
| Lab VMs can talk to each other | ✅ All VMs on `SOC-Lab` share one subnet |
| Lab VMs can reach the internet for updates and installs | ✅ Outbound traffic is NAT'd through the host |
| Devices on my home network can't reach the lab | ✅ No inbound access unless port forwarding is added |

This keeps attack traffic contained inside the lab while still letting the VMs download packages. Internet access can be cut from individual VMs later if a scenario calls for full isolation.

---

## Steps

### 1. Confirm hardware virtualization is enabled

Task Manager → **Performance** → **CPU** → *Virtualization: Enabled*.

### 2. Install VirtualBox

1. Downloaded the Windows installer from the official site: [virtualbox.org](https://www.virtualbox.org) → **Downloads** → **Windows hosts**.
2. Ran the installer with default options.
3. Accepted the warning that the network connection briefly resets during install.
4. Allowed the Oracle device drivers when Windows prompted (virtual network and USB drivers).

> **Note:** Because WSL is also installed, VirtualBox runs on top of the Windows Hyper-V platform. This works, but VMs can be slightly slower. A green turtle icon in a running VM's status bar indicates this mode.

### 3. Download the operating system images

Stored in a dedicated folder, `C:\ISOs`, so VirtualBox always finds them at the same path.

| Image | File | Source | Purpose |
|---|---|---|---|
| Ubuntu Server 24.04.5 LTS | `ubuntu-24.04.5-live-server-amd64.iso` | [releases.ubuntu.com/24.04](https://releases.ubuntu.com/24.04/) | Wazuh server |
| Kali Linux (VirtualBox image) | `.7z` prebuilt VM | [kali.org/get-kali](https://www.kali.org/get-kali/) → Virtual Machines | Attacker |

> **Why 24.04 and not the newest Ubuntu?** Wazuh's official documentation lists Ubuntu up to 24.04 as supported for its central components. Using a supported release avoids install problems.

### 4. Create the `SOC-Lab` NAT Network

1. VirtualBox Manager → **File** → **Tools** → **Network Manager**.
2. **NAT Networks** tab → **Create**.
3. Configured the network:

| Setting | Value |
|---|---|
| Name | `SOC-Lab` |
| IPv4 Prefix | `10.10.10.0/24` |
| Enable DHCP | ✅ Enabled |
| Enable IPv6 | ❌ Disabled |

4. Clicked **Apply**.

---

## Verification

- `SOC-Lab` appears in the **NAT Networks** list with the settings above.
- Connectivity between VMs is verified once the first VMs are attached (see [02 – Wazuh Server](02-wazuh-server.md)).

---

## Screenshots

<!-- Upload to screenshots/setup/ and the images will appear here. -->

![VirtualBox version](../screenshots/setup/01-virtualbox-about.png)

![SOC-Lab NAT Network settings](../screenshots/setup/01-nat-network.png)

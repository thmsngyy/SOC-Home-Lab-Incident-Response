# 02 – Wazuh Server

Creates the Ubuntu VM and installs Wazuh 4.14 (all-in-one: indexer, server, dashboard).

## VM Settings

| Setting | Value |
|---|---|
| OS | Ubuntu Server 24.04.5 LTS |
| CPUs / RAM / Disk | 4 / 8 GB / 50 GB |
| Network | NAT Network `SOC-Lab` |
| IP | `10.10.10.3` (DHCP) |

## Steps

1. Install Ubuntu Server with defaults, except:
   - Storage: **LVM disabled** so the full 50 GB disk is used
   - SSH: **OpenSSH server installed**
2. Update the system:
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```
3. Install Wazuh:
   ```bash
   curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
   ```

## Access from the Host

Port forwards on `SOC-Lab`, bound to `127.0.0.1` so only the host can connect:

| Name | Host Port | Guest | Use |
|---|---|---|---|
| `ssh-wazuh` | `2222` | `10.10.10.3:22` | `ssh <user>@127.0.0.1 -p 2222` |
| `wazuh-dashboard` | `8443` | `10.10.10.3:443` | `https://127.0.0.1:8443` |

## Snapshots

`Fresh install` → `Updated, before Wazuh` → `Wazuh installed`

## Screenshots

![Wazuh VM](../screenshots/setup/02-wazuh-vm.png)
![Wazuh dashboard](../screenshots/setup/02-wazuh-dashboard.png)

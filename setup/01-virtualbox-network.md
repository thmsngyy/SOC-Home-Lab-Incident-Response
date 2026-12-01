# 01 – VirtualBox & Lab Network

Installs VirtualBox and creates an isolated network for the lab VMs.

## Steps

1. Install **VirtualBox 7.2.22** from [virtualbox.org](https://www.virtualbox.org) with default options.
2. Download the OS images into `C:\ISOs`:
   - [Ubuntu Server 24.04.5](https://releases.ubuntu.com/24.04/) (`ubuntu-24.04.5-live-server-amd64.iso`)
   - [Kali Linux VirtualBox image](https://www.kali.org/get-kali/) (`.7z`)
3. Create the lab network: **File → Tools → Network Manager → NAT Networks → Create**

| Setting | Value |
|---|---|
| Name | `SOC-Lab` |
| IPv4 Prefix | `10.10.10.0/24` |
| DHCP | Enabled |

The NAT Network lets the VMs talk to each other and reach the internet, while keeping them unreachable from the home network.

## Screenshots

![VirtualBox version](../screenshots/setup/01-virtualbox-about.png)
![SOC-Lab network](../screenshots/setup/01-nat-network.png)

# 04 – Kali Attacker

Imports the prebuilt Kali VirtualBox image as the attacker machine.

## VM Settings

| Setting | Value |
|---|---|
| OS | Kali Linux 2026.3 (prebuilt VirtualBox image) |
| CPUs / RAM | 2 / 4 GB |
| Network | NAT Network `SOC-Lab` |
| IP | `10.10.10.5` (DHCP) |

## Steps

1. Verify the download's SHA256 against the value on [kali.org/get-kali](https://www.kali.org/get-kali/):
   ```
   certutil -hashfile C:\ISOs\kali-linux-2026.3-virtualbox-amd64.7z SHA256
   ```
2. Extract the `.7z` into the VirtualBox VMs folder and add the `.vbox` with **Open**.
3. Set RAM, CPUs, and network as above.
4. Log in and change the default password with `passwd`.

> A first attempt failed at boot with `grub rescue` (`normal.mod not found`). Likely an incomplete extraction; re-downloading, verifying the hash, and re-extracting fixed it.

## Verification

Kali reaches the Wazuh server:

```
ping -c 4 10.10.10.3
4 packets transmitted, 4 received, 0% packet loss
```

## Snapshots

`Fresh install`

## Lab Network

| VM | Role | IP |
|---|---|---|
| Wazuh | SIEM | `10.10.10.3` |
| Windows | Endpoint | `10.10.10.4` |
| Kali | Attacker | `10.10.10.5` |

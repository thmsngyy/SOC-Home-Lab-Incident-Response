# 03 – Windows Endpoint & Wazuh Agent

Creates the Windows VM, installs the Wazuh agent, and adds Sysmon for detailed logging.

## VM Settings

| Setting | Value |
|---|---|
| OS | Windows 11 Enterprise Evaluation (90-day) |
| CPUs / RAM / Disk | 4 / 6 GB / 80 GB |
| Firmware | EFI, Secure Boot, TPM 2.0 |
| Network | NAT Network `SOC-Lab` |
| IP | `10.10.10.4` (DHCP) |
| Hostname / Agent | `DESKTOP-SESC4Q0` / `WIN-ENDPOINT` |
| Account | local admin `labadmin` |

## Steps

1. Install Windows with a local account (**Sign-in options → Domain join instead**).
2. Install VirtualBox Guest Additions, set time zone to Eastern, and pause Windows Update.
3. Install the Wazuh agent (PowerShell as admin, command from **Deploy new agent**):
   ```powershell
   Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi -OutFile $env:tmp\wazuh-agent; msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='10.10.10.3' WAZUH_AGENT_NAME='WIN-ENDPOINT'
   NET START Wazuh
   ```
4. Install Sysmon with the [SwiftOnSecurity config](https://github.com/SwiftOnSecurity/sysmon-config):
   ```powershell
   C:\Tools\Sysmon\Sysmon64.exe -accepteula -i C:\Tools\Sysmon\sysmonconfig.xml
   ```
5. Forward Sysmon logs to Wazuh by adding to `C:\Program Files (x86)\ossec-agent\ossec.conf`, then `Restart-Service WazuhSvc`:
   ```xml
   <ossec_config>
     <localfile>
       <location>Microsoft-Windows-Sysmon/Operational</location>
       <log_format>eventchannel</log_format>
     </localfile>
   </ossec_config>
   ```

## Snapshots

`Fresh install` → `Wazuh agent installed` → `Clean baseline` (restored before each attack)

## Screenshots

![Windows VM](../screenshots/setup/03-windows-vm.png)
![Wazuh agent active](../screenshots/setup/03-wazuh-agent-active.png)

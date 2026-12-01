# NTP Server Verification and Testing

## 1. Objective

Verify that centralized time synchronization is functioning across Ubuntu Server, Windows Server Active Directory, and VMware ESXi.

## 2. Infrastructure Components

| Component | Role | IP Address |
|---|---|---|
| Ubuntu NTP01 | Central NTP Server | 192.168.100.10 |
| LEG-DC01 | PDC Emulator | 192.168.100.201 |
| DC02 | Additional Domain Controller | Verify actual IP |
| ESXi01 | NTP Client | Verify actual IP |

## 3. Ubuntu NTP Server Verification

Check Chrony service:

```bash
sudo systemctl status chrony
```

Check time synchronization:

```bash
chronyc tracking
```

Check NTP sources:

```bash
chronyc sources -v
```

Expected results:

- Chrony service is active.
- Local reference clock is available.
- Local stratum is 10.
- Client subnet is permitted.

## 4. Windows Active Directory Verification

### 4.1 DC01 – PDC Emulator

Check Windows Time Service:

```powershell
Get-Service W32Time
```

Check synchronization status:

```powershell
w32tm /query /status
```

Check current time source:

```powershell
w32tm /query /source
```

Expected time source:

```text
192.168.100.10
```

Expected reference stratum: 11.

### 4.2 DC02 – Additional Domain Controller

Check synchronization status:

```powershell
w32tm /query /status
```

Check current time source:

```powershell
w32tm /query /source
```

Check time configuration:

```powershell
w32tm /query /configuration
```

Expected time source:

```text
LEG-DC01.burizah.local
```

Expected synchronization type:

```text
NT5DS
```

Expected reference stratum: 12.

## 5. VMware ESXi Verification

Check NTP configuration:

```bash
esxcli system ntp get
```

Check NTP peers:

```bash
ntpq -p
```

Check system time:

```bash
esxcli system time get
```

Expected results:

| Parameter | Result |
|---|---|
| NTP Enabled | True |
| NTP Server | 192.168.100.10 |
| Time Synchronized | True |
| Selected Peer | LOCAL(1) |
| Stratum | 10 |
| Reachability | 377 |

## 6. Time Synchronization Architecture

The completed laboratory follows this synchronization hierarchy:

1. Ubuntu NTP01 provides the local reference time.
2. LEG-DC01 synchronizes with Ubuntu NTP01.
3. DC02 follows the Active Directory domain time hierarchy.
4. ESXi01 synchronizes directly with Ubuntu NTP01.

## 7. Verification Summary

| Infrastructure Component | Verification | Status |
|---|---|---|
| Ubuntu NTP01 | Chrony tracking | Successful |
| LEG-DC01 | External NTP synchronization | Successful |
| DC02 | Domain hierarchy synchronization | Successful |
| ESXi01 | NTP synchronization | Successful |

## 8. Troubleshooting Commands

Ubuntu:

```bash
chronyc tracking
chronyc sources -v
sudo journalctl -u chrony -n 50 --no-pager
```

Windows:

```powershell
w32tm /query /status
w32tm /query /source
w32tm /monitor
```

VMware ESXi:

```bash
esxcli system ntp get
ntpq -p
```

## 9. Conclusion

The NTP laboratory successfully demonstrates centralized time synchronization across Ubuntu Server, Windows Server Active Directory, and VMware ESXi.

The implementation establishes a consistent time synchronization hierarchy across the isolated enterprise laboratory.

**Project:** Ubuntu Server Enterprise Infrastructure Lab

**Module:** NTP Server

**Document:** Verification and Testing

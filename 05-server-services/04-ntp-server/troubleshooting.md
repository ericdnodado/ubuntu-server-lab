# NTP Server Troubleshooting and Incident Management

## 1. Overview

This document covers common NTP server issues, diagnostic procedures, and troubleshooting techniques for the Ubuntu Server enterprise infrastructure laboratory.

The environment consists of Ubuntu Chrony, VMware ESXi, and Windows Server Active Directory.

## 2. Infrastructure Environment

| Component | Configuration |
|---|---|
| NTP Server | Ubuntu Server |
| NTP Server IP | 192.168.100.10 |
| NTP Software | Chrony |
| Network | 192.168.100.0/24 |
| Domain | burizah.local |
| Primary DC | LEG-DC01 |
| Additional DC | DC02 |
| Hypervisor | VMware ESXi 8.x |
| Protocol | UDP 123 |

## 3. Common Troubleshooting Commands

### Ubuntu Server

Check Chrony service:

```bash
sudo systemctl status chrony
```

Check synchronization:

```bash
chronyc tracking
```

Check time sources:

```bash
chronyc sources -v
```

Check UDP port:

```bash
sudo ss -ulpn | grep ':123'
```

Inspect service logs:

```bash
sudo journalctl -u chrony -n 50 --no-pager
```

### Windows Server

Check synchronization status:

```powershell
w32tm /query /status
```

Check current time source:

```powershell
w32tm /query /source
```

Check domain time hierarchy:

```powershell
w32tm /monitor
```

### VMware ESXi

Check NTP configuration:

```bash
esxcli system ntp get
```

Check NTP peers:

```bash
ntpq -p
```

Check NTP service:

```bash
/etc/init.d/ntpd status
```

## 4. Troubleshooting Scenarios

### Scenario 1 – Chrony Service Is Stopped

**Symptoms:**
- NTP clients cannot synchronize.
- Chrony service is inactive.

**Investigation:**

```bash
sudo systemctl status chrony
```

**Resolution:**

```bash
sudo systemctl restart chrony
sudo systemctl enable chrony
```

**Verification:**

```bash
chronyc tracking
```

### Scenario 2 – NTP Client Cannot Reach Ubuntu Server

**Symptoms:**
- Client cannot communicate with NTP server.
- NTP synchronization fails.

**Investigation:**

```bash
ping 192.168.100.10
```

Check UDP port:

```bash
sudo ss -ulpn | grep ':123'
```

Check firewall:

```bash
sudo ufw status verbose
```

**Possible causes:**
- Incorrect client IP configuration.
- Firewall blocking UDP 123.
- Incorrect Chrony access restrictions.
- Network connectivity failure.

### Scenario 3 – ESXi Time Is Not Synchronizing

**Symptoms:**
- ESXi reports that time is not synchronized.
- NTP peer is not selected.

**Investigation:**

```bash
esxcli system ntp get
ntpq -p
```

**Possible causes:**
- Incorrect NTP server address.
- NTP service stopped.
- UDP 123 connectivity failure.
- ESXi NTP service configuration problem.

**Resolution:**

Verify the configured NTP server and service status before restarting or changing the configuration.

### Scenario 4 – Windows PDC Emulator Uses the Wrong Time Source

**Symptoms:**
- LEG-DC01 reports an unexpected NTP source.
- Windows Time Service is not synchronizing with Ubuntu.

**Investigation:**

```powershell
w32tm /query /source
w32tm /query /status
w32tm /query /configuration
```

**Resolution:**

Verify the PDC Emulator's external NTP configuration and Windows Time Service status.

### Scenario 5 – Additional Domain Controller Does Not Follow Domain Hierarchy

**Symptoms:**
- DC02 reports an unexpected time source.
- Domain time synchronization is not functioning.

**Investigation:**

```powershell
w32tm /query /source
w32tm /query /configuration
```

**Resolution:**

Verify that the additional Domain Controller uses the domain hierarchy synchronization mode (NT5DS).

## 5. Incident Response Workflow

1. Identify the affected infrastructure component.
2. Determine whether the issue is service-related or network-related.
3. Inspect service status and synchronization information.
4. Check firewall rules and connectivity.
5. Review relevant system logs.
6. Apply the appropriate corrective action.
7. Verify time synchronization.
8. Document the incident and resolution.

## 6. Operational Considerations

- Monitor Chrony service availability.
- Maintain consistent time across infrastructure systems.
- Investigate unexpected stratum changes.
- Verify synchronization after server reboots.
- Restrict NTP access to trusted networks.
- Remember that local-clock synchronization does not guarantee accurate UTC time.

## 7. Conclusion

This document establishes troubleshooting procedures for common NTP infrastructure incidents.

The procedures support reliable time synchronization across Ubuntu Server, Windows Server Active Directory, and VMware ESXi.

---

**Project:** Ubuntu Server Enterprise Infrastructure Lab

**Module:** NTP Server

**Document:** Troubleshooting and Incident Management

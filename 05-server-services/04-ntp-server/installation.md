# NTP Server Installation – Ubuntu Server

## 1. Overview

This document covers the installation of an NTP server on Ubuntu Server using Chrony.

Chrony provides accurate time synchronization and is suitable for enterprise Linux infrastructure environments.

The Ubuntu server will act as a centralized time source for the laboratory infrastructure, including VMware ESXi and Windows Server Active Directory.

## 2. Infrastructure Information

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server |
| Server Role | NTP Server |
| Server IP Address | 192.168.100.10 |
| NTP Protocol | Network Time Protocol |
| Transport Protocol | UDP |
| Service Port | 123 |
| NTP Software | Chrony |
| Virtualization | VMware ESXi |

## 3. Active Directory Environment

The NTP server integrates with the Windows Server Active Directory laboratory.

| Component | Role |
|---|---|
| DC01 | Primary Domain Controller / PDC Emulator |
| DC02 | Additional Domain Controller |
| Ubuntu Server | Centralized NTP Server |
| VMware ESXi | NTP Client |

## 4. Update Ubuntu Server

Update the package repository:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade -y
```

## 5. Install Chrony

Install the Chrony package:

```bash
sudo apt install chrony -y
```

Verify installation:

```bash
chronyd --version
```

## 6. Enable and Start Chrony

Enable Chrony to start automatically during system boot:

```bash
sudo systemctl enable chrony
```

Start the service:

```bash
sudo systemctl start chrony
```

Check service status:

```bash
sudo systemctl status chrony
```

Expected result:

```text
Active: active (running)
```

## 7. Verify NTP Synchronization

Check Chrony tracking information:

```bash
chronyc tracking
```

Display configured and discovered time sources:

```bash
chronyc sources -v
```

Check NTP server statistics:

```bash
chronyc sourcestats
```

## 8. Verify NTP Port

Check whether the NTP service is listening on UDP port 123:

```bash
sudo ss -ulpn | grep ':123'
```

## 9. Installation Verification Checklist

- [ ] Ubuntu package repositories updated.
- [ ] Chrony installed successfully.
- [ ] Chrony service enabled.
- [ ] Chrony service running.
- [ ] Time synchronization verified.
- [ ] NTP service listening on UDP port 123.

## 10. Troubleshooting

| Issue | Investigation |
|---|---|
| Chrony installation fails | Check APT repositories and connectivity |
| Service inactive | Check systemctl status and journal logs |
| No NTP sources | Check upstream source configuration and DNS |
| Port 123 unavailable | Inspect firewall and service configuration |
| Time not synchronized | Inspect chronyc tracking and sources |

Useful diagnostic command:

```bash
sudo journalctl -u chrony -n 50 --no-pager
```

## 11. Conclusion

Chrony installation establishes the foundation for centralized time synchronization within the Ubuntu Server laboratory.

Further configuration will define upstream time sources, permitted NTP clients, firewall access, and integration with VMware ESXi and Windows Server Active Directory.

---

**Project:** Ubuntu Server Enterprise Infrastructure Lab

**Module:** NTP Server

**Document:** Installation

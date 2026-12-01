# NTP Server Configuration – Ubuntu Server

## 1. Overview

This document describes the actual configuration of a centralized Network Time Protocol (NTP) server using Chrony on Ubuntu Server.

The NTP server provides centralized time synchronization for the isolated laboratory infrastructure, including VMware ESXi and Windows Server Active Directory.

## 2. Infrastructure Environment

| Component | Configuration |
|---|---|
| NTP Server | Ubuntu Server (NTP01) |
| NTP Server IP | 192.168.100.10 |
| NTP Software | Chrony |
| Network Subnet | 192.168.100.0/24 |
| NTP Protocol | NTP |
| Transport Protocol | UDP |
| Service Port | 123 |
| Upstream NTP | None – isolated lab |
| Local Stratum | 10 |
| Hypervisor | VMware ESXi 8.x |
| Domain Controller 1 | LEG-DC01 |
| Domain Controller 2 | Additional DC |
| Domain | burizah.local |

## 3. Network Architecture

The Ubuntu NTP server operates as the centralized local time source within the laboratory network.

```text
              Lab Network
           192.168.100.0/24
                    |
                    |
            +---------------+
            | Ubuntu NTP01  |
            | 192.168.100.10|
            |    Chrony     |
            |  Stratum 10   |
            +---------------+
                    |
              UDP Port 123
                    |
          +---------+---------+
          |         |         |
        ESXi01   LEG-DC01   Other Clients
                  PDC
                   |
                   |
                 DC02
              Domain Hierarchy
```

## 4. Chrony Configuration

Chrony configuration file:

```bash
/etc/chrony/chrony.conf
```

The following directives were configured:

```conf
local stratum 10
allow 192.168.100.0/24
```

### Configuration Explanation

**local stratum 10**

Configures Chrony to serve its local reference clock when operating without an upstream time source.

**allow 192.168.100.0/24**

Permits NTP clients within the laboratory subnet to access the Ubuntu NTP server.

## 5. Apply Configuration

Restart Chrony:

```bash
sudo systemctl restart chrony
```

Enable automatic startup:

```bash
sudo systemctl enable chrony
```

Verify service status:

```bash
sudo systemctl status chrony
```

## 6. Ubuntu NTP Verification

Check synchronization information:

```bash
chronyc tracking
```

Check available time sources:

```bash
chronyc sources -v
```

The Ubuntu NTP server uses its local clock as its reference source because the laboratory is isolated and has no configured upstream NTP source.

## 7. Windows Active Directory Integration

The Active Directory environment contains two Domain Controllers.

### DC01 – PDC Emulator

LEG-DC01 is configured to synchronize with the Ubuntu NTP server.

NTP source:

```text
192.168.100.10
```

The Windows Time Service uses the Ubuntu NTP server as its external time source.

### DC02 – Additional Domain Controller

The additional Domain Controller follows the Active Directory domain time hierarchy.

Synchronization type:

```text
NT5DS
```

Time source:

```text
LEG-DC01.burizah.local
```

This maintains the standard Active Directory time synchronization hierarchy.

## 8. VMware ESXi Integration

ESXi01 is configured to use the Ubuntu NTP server.

NTP server:

```text
192.168.100.10
```

Verify NTP configuration:

```bash
esxcli system ntp get
```

Verify NTP peers:

```bash
ntpq -p
```

The ESXi host successfully synchronized with the Ubuntu NTP server.

## 9. Security and Network Considerations

- NTP uses UDP port 123.
- Chrony client access is restricted to the laboratory subnet.
- The environment uses a local reference clock.
- The local clock does not guarantee accurate UTC time.
- NTP synchronization should be monitored across infrastructure systems.

## 10. Conclusion

The Ubuntu Server NTP implementation provides centralized time synchronization for the isolated laboratory infrastructure.

Chrony was configured with local stratum 10 and client access for the 192.168.100.0/24 network.

The implementation successfully integrated VMware ESXi and Windows Server Active Directory, including the PDC Emulator and the additional Domain Controller.

---

**Project:** Ubuntu Server Enterprise Infrastructure Lab

**Server:** NTP01 – 192.168.100.10

**Service:** Chrony NTP

**Document:** Configuration

# 05 – Enterprise Server Services

## Overview

This module focuses on deploying, configuring, securing, and managing essential enterprise infrastructure services using Ubuntu Server.

The laboratory simulates real-world corporate IT environments through practical server deployment, network services, centralized logging, time synchronization, web hosting, databases, and file sharing.

## Services and Implementation Status

| No. | Service | Technology | Status |
|---|---|---|---|
| 01 | Remote Administration | OpenSSH | Planned |
| 02 | DNS Server | BIND9 | Planned |
| 03 | DHCP Server | Kea DHCP | Planned |
| 04 | NTP Server | Chrony | Completed |
| 05 | Syslog Server | rsyslog | Planned |
| 06 | Mail Server | Postfix / Dovecot | Planned |
| 07 | Web Server | Nginx | Planned |
| 08 | Database Server | MySQL | Planned |
| 09 | File Server | Samba | Planned |

## Completed Implementation: NTP Server

### Infrastructure

- Ubuntu Server NTP01 – 192.168.100.10
- Chrony NTP service
- Local reference clock – Stratum 10
- VMware ESXi integration
- Windows Server Active Directory integration
- Two Domain Controllers

### Active Directory Integration

- LEG-DC01 – PDC Emulator
- DC02 – Additional Domain Controller
- PDC Emulator synchronizes with Ubuntu NTP.
- Additional Domain Controller follows the AD domain time hierarchy.

### VMware Integration

- ESXi01 configured to use Ubuntu NTP.
- NTP synchronization successfully verified.

### Documentation

The NTP implementation documentation is available in:

`04-ntp-server/`

- README.md
- installation.md
- configuration.md
- verification.md
- troubleshooting.md
- screenshots/

## Learning Objectives

- Deploy enterprise server services.
- Configure client-server communication.
- Implement secure service access.
- Verify service availability.
- Monitor system health and logs.
- Troubleshoot infrastructure failures.
- Document enterprise configurations.

## Technologies

- Ubuntu Server
- Chrony
- OpenSSH
- BIND9
- Kea DHCP
- rsyslog
- Nginx
- MySQL
- Samba
- VMware ESXi
- Windows Server Active Directory

## Project Objective

Develop practical Linux infrastructure administration skills through enterprise-oriented service deployment, configuration, integration, monitoring, and troubleshooting.

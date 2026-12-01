# ubuntu-server-lab
# Ubuntu Server – Enterprise Infrastructure Lab

![Ubuntu](https://img.shields.io/badge/Ubuntu_Server-Linux-E95420?logo=ubuntu&logoColor=white)
![Virtualization](https://img.shields.io/badge/Virtualization-VMware_ESXi-607078)
![Docker](https://img.shields.io/badge/Containers-Docker-2496ED?logo=docker&logoColor=white)
![Monitoring](https://img.shields.io/badge/Monitoring-Zabbix-DC382D)
![Status](https://img.shields.io/badge/Project-Active-success)

## Project Overview

This repository contains my hands-on enterprise Ubuntu Server infrastructure laboratory.

The project focuses on deploying, configuring, managing, securing, monitoring, and troubleshooting Linux-based infrastructure services commonly used in enterprise IT environments.

It simulates real-world Systems Administrator responsibilities, including server provisioning, network configuration, service deployment, access management, automation, system monitoring, and incident resolution.

The laboratory is designed to develop practical skills in Linux system administration and enterprise infrastructure operations.

## Infrastructure Environment

| Component | Technology |
|---|---|
| Operating System | Ubuntu Server |
| Virtualization Platform | VMware ESXi 8.x |
| Hypervisor Environment | Nested ESXi |
| Container Platform | Docker |
| Container Management | Portainer |
| Infrastructure Documentation | NetBox |
| Monitoring Platform | Zabbix |
| Web Server | Nginx |
| Database | MySQL |
| Remote Administration | OpenSSH |
| Automation | Bash / Ansible |

## Infrastructure Services

### 1. Linux System Administration
- Ubuntu Server installation and configuration
- User and group administration
- File ownership and permissions
- Package management
- Process and service management
- Systemd administration
- Disk and filesystem management
- LVM configuration

### 2. Network Infrastructure
- Static IP configuration using Netplan
- DNS configuration
- DHCP services
- Routing and connectivity troubleshooting
- Network interface administration
- Firewall configuration

### 3. Enterprise Server Services
- SSH Server
- DNS Server
- DHCP Server
- NTP Server
- Syslog Server
- Mail Server
- Nginx Web Server
- MySQL Database Server
- File Sharing Services

### 4. Security Administration
- SSH hardening
- UFW firewall
- Fail2ban
- User privilege management
- Security updates and patch management
- Service access control
- Linux security auditing

### 5. Automation and Configuration Management
- Bash scripting
- Cron scheduling
- Ansible automation
- Automated system administration tasks
- Configuration management

### 6. Monitoring and Operations
- Zabbix server monitoring
- CPU, memory, disk, and network monitoring
- Service availability monitoring
- Log management
- Performance troubleshooting
- Incident investigation

### 7. Containerization
- Docker installation and configuration
- Docker Engine administration
- Docker Compose
- Container networking
- Persistent storage and volumes
- Container deployment and troubleshooting

## Laboratory Architecture

The infrastructure is deployed in a virtualized environment using VMware ESXi.

Core infrastructure services are hosted on Ubuntu Server virtual machines, while containerized applications are deployed and managed through Docker.

Monitoring and infrastructure documentation are integrated into the laboratory to simulate centralized enterprise IT operations.

## Repository Structure

```text
ubuntu-server-lab/
│
├── 01-installation/
├── 02-system-administration/
├── 03-networking/
├── 04-storage/
├── 05-server-services/
├── 06-security/
├── 07-automation/
├── 08-monitoring/
├── 09-docker/
├── 10-troubleshooting/
│
├── screenshots/
└── README.md
```

## Practical Objectives

- Build and maintain Linux server infrastructure.
- Deploy essential enterprise network services.
- Implement secure remote server administration.
- Configure and troubleshoot Linux networking.
- Automate repetitive administrative operations.
- Implement centralized monitoring and logging.
- Deploy containerized applications.
- Perform system maintenance and incident recovery.
- Develop production-oriented troubleshooting methodologies.

## Skills Demonstrated

**Linux Administration | Ubuntu Server | VMware ESXi | Networking | DNS | DHCP | NTP | Syslog | Nginx | MySQL | Docker | Bash | Ansible | Zabbix | Infrastructure Monitoring | Troubleshooting**

## Project Documentation

Each laboratory exercise includes:

- Technical objectives
- Infrastructure requirements
- Architecture and configuration
- Step-by-step implementation
- Commands and configuration files
- Verification and testing
- Troubleshooting procedures
- Screenshots and technical findings

## Project Status

Continuously expanding the laboratory with additional enterprise services, infrastructure automation, security configurations, and real-world troubleshooting scenarios.

---

**Purpose:** Building practical enterprise Linux infrastructure administration and operations experience.

# Lab 001 – Ubuntu Server Installation

## 1. Objective

Deploy Ubuntu Server in a virtualized environment using VMware ESXi.

The purpose of this laboratory is to install a clean Ubuntu Server operating system that will serve as the foundation for subsequent enterprise infrastructure administration exercises.

## 2. Infrastructure Requirements

| Component | Specification |
|---|---|
| Hypervisor | VMware ESXi 8.x |
| Operating System | Ubuntu Server 24.04 LTS |
| Installation Type | Server (Minimal) |
| Firmware | UEFI |
| CPU | 2 vCPUs |
| Memory | 4 GB RAM |
| Storage | 40 GB Virtual Disk |
| Network | Virtual Machine Network |
| Network Adapter | VMXNET3 |

*Note: These are recommended lab specifications, not mandatory production sizing.*

## 3. Installation Preparation

1. Download the Ubuntu Server ISO.
2. Access VMware ESXi Host Client.
3. Create a new virtual machine.
4. Select Linux as the guest operating system.
5. Attach the Ubuntu Server ISO.
6. Configure CPU, memory, storage, and networking.
7. Power on the virtual machine.

Official download: https://ubuntu.com/download/server

## 4. Operating System Installation

Follow the Ubuntu Server installer:

1. Select installation language.
2. Configure keyboard layout.
3. Select Ubuntu Server installation.
4. Configure network connectivity.
5. Configure proxy settings if required.
6. Configure Ubuntu archive mirror.
7. Configure storage layout.
8. Create filesystem and partitions.
9. Configure user account and hostname.
10. Select OpenSSH Server installation.
11. Review installation summary.
12. Begin installation.
13. Reboot the virtual machine after installation.

## 5. Initial Verification

After installation, log in and execute:

```bash
cat /etc/os-release
uname -r
hostnamectl
lsblk
free -h
df -h
ip addr
```

These commands verify the operating system, kernel, hostname, storage, memory, filesystem utilization, and network interfaces.

## 6. Expected Results

- Ubuntu Server successfully installed.
- System boots without installation errors.
- Administrative account is accessible.
- Network interface is detected.
- Storage and memory are recognized.
- SSH service is available if selected during installation.

## 7. Troubleshooting

| Issue | Investigation |
|---|---|
| VM does not boot | Verify ISO and boot order |
| No network connectivity | Check virtual NIC and port group |
| Installation fails | Check ISO integrity and VM resources |
| Cannot access SSH | Check SSH service and firewall |
| Insufficient disk space | Inspect virtual disk allocation |

## 8. Verification Commands

```bash
systemctl status ssh
ip route
ping -c 4 8.8.8.8
```

## 9. Lab Completion

The installation is considered successful when Ubuntu Server boots correctly, the administrator can log in, hardware resources are detected, and basic network connectivity is established.

## 10. Lessons Learned

Document installation challenges, configuration decisions, and troubleshooting findings encountered during the deployment.

---

**Lab:** 001 – Ubuntu Server Installation

**Platform:** VMware ESXi

**Operating System:** Ubuntu Server 24.04 LTS

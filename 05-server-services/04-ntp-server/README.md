## Active Directory Integration

The Ubuntu NTP server provides centralized time synchronization for the Windows Server Active Directory environment.

The laboratory consists of two Domain Controllers.

### Active Directory Components

| Component | Responsibility |
|---|---|
| Ubuntu NTP Server | Centralized time source (192.168.100.10) |
| DC01 | Primary Domain Controller and PDC Emulator |
| DC02 | Additional Domain Controller |
| VMware ESXi | NTP client |
| Domain-joined clients | Follow AD time hierarchy |

### Time Synchronization Design

1. DC01 (PDC Emulator) synchronizes with the Ubuntu NTP server.
2. DC02 synchronizes through the Active Directory domain time hierarchy.
3. Domain-joined computers follow the domain time hierarchy.
4. VMware ESXi synchronizes directly with Ubuntu NTP.

### Objectives

- Maintain consistent time across Linux and Windows infrastructure.
- Support Kerberos authentication.
- Ensure accurate event timestamps.
- Improve centralized log correlation.
- Synchronize virtualization infrastructure.

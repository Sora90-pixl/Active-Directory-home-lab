# Active Directory Home Lab: Soradomain.com

An enterprise-style Windows Server 2025 Active Directory environment built from scratch in Oracle VirtualBox, running on an 8 GB RAM host laptop.

---

## 1. Project Overview & Objectives

This lab simulates a small enterprise network with a single domain controller providing identity, name resolution, address assignment, and internet access to domain-joined clients, all inside an isolated virtual network.

**Objectives**

- Deploy a Windows Server 2025 domain controller and create the `Soradomain.com` forest.
- Dual-home the DC: one NIC for internet (NAT), one NIC for the isolated internal network.
- Configure DNS, DHCP, and RRAS NAT so internal clients get addresses, resolve names, and reach the internet through the DC.
- Join a Windows 11 Pro client to the domain and verify end-to-end connectivity.
- Bulk-provision 1,000+ user accounts with PowerShell.
- Run the whole environment within the limits of an 8 GB RAM host.

---

## 2. Network Topology & Architecture Diagram

```
                        [ INTERNET ]
                             │
                   VirtualBox NAT (10.0.2.2)
                             │
                ┌────────────┴────────────┐
                │  NIC 1: INTER-NET (NAT) │
                │  IP: 10.0.2.15 (DHCP)   │
                ├─────────────────────────┤
                │          DC-1           │
                │  Windows Server 2025    │
                │  Domain: Soradomain.com │
                │  Roles: AD DS, DNS,     │
                │         DHCP, RRAS NAT  │
                ├─────────────────────────┤
                │ NIC 2: INTERNAL.        │
                │ IP: 172.16.0.1/24       │
                │ DNS: 127.0.0.1          │
                └────────────┬────────────┘
                             │
             VirtualBox Internal Network (intnet)
                      (172.16.0.0/24)
                             │
                ┌────────────┴────────────┐
                │ NIC 1: Internal (DHCP)  │
                │ IP: 172.16.0.2/24       │
                │ Gateway: 172.16.0.1     │
                │ DNS: 172.16.0.1         │
                ├─────────────────────────┤
                │        Client-1         │
                │     Windows 11 Pro      │
                │  Joined: Soradomain.com │
                └─────────────────────────┘
```

---

## 3. Technologies & Lab Specifications

| Component | Details |
|---|---|
| Hypervisor | Oracle VirtualBox 7.1 |
| Domain Controller | Windows Server 2025 Standard Evaluation (`DC-1`), 2-3 GB RAM |
| Client | Windows 11 Pro (`Client-1`), 2 GB RAM |
| Domain | `Soradomain.com` |
| Directory Services | Active Directory Domain Services (AD DS) |
| Name Resolution | DNS (integrated with AD DS, forwarder 8.8.8.8) |
| Address Assignment | DHCP, scope `172.16.0.0/24` |
| Internet Access for Internal Network | Routing and Remote Access (RRAS) NAT |
| Automation | PowerShell |
| Networks | NAT (`INTER-NET`, 10.0.2.0/24) and Internal Network `intnet` (172.16.0.0/24) |

---

## 4. Step-by-Step Implementation & Verification

### Step 1: DC-1 Adapter 1 attached to NAT

![DC1 Adapter 1 set to NAT](screenshots/S1.png)

Adapter 1 on DC-1 is attached to VirtualBox NAT, giving the domain controller outbound internet access (10.0.2.0/24, gateway 10.0.2.2). This is the upstream "WAN" side that RRAS later shares with the internal network.

### Step 2: DC-1 Adapter 2 attached to Internal Network (`intnet`)

![DC1 Adapter 2 set to Internal Network intnet](screenshots/S-2.png)

Adapter 2 is attached to the VirtualBox Internal Network `intnet`, which is isolated from the host and from the internet. All domain traffic (AD, DNS, DHCP, client authentication) stays on this segment.

### Step 3: Dual-homed DC-1 verified with `ipconfig /all`

![DC1 ipconfig /all showing dual-homed configuration](screenshots/S-3.png)

`ipconfig /all` confirms the two NICs: `INTERNAL.` with static `172.16.0.1/24` and DNS `127.0.0.1`, and `INTER-NET` with `10.0.2.15` from VirtualBox DHCP. The primary DNS suffix is `Soradomain.com`. The internal NIC has no default gateway; the NAT NIC carries the default route.

### Step 4: Active Directory structure and bulk-created users

![Active Directory Users and Computers showing OUs and users](screenshots/S-4.png)

ADUC shows the `Soradomain.com` domain with a `-ADMINS` OU for privileged accounts and a `_USERS` OU holding the bulk-created standard accounts. Separating admin and standard users into OUs allows scoped delegation and targeted Group Policy later.

### Step 5: DHCP scope and active lease

![DHCP Manager showing 172.16.0.0/24 scope and lease for Client-1](screenshots/S-5.png)

The DHCP role is authorized in AD and serves scope `172.16.0.0/24`. The Address Leases view shows `172.16.0.2` leased to `Client-1.Soradomain.com`, confirming clients receive addresses automatically over the internal network.

### Step 6: RRAS NAT translating traffic

![Routing and Remote Access IPv4 NAT showing packet translation](screenshots/S-8.png)

Under RRAS > IPv4 > NAT, the `INTER-NET` interface shows 23 active mappings with 78,536 inbound and 30,274 outbound packets translated and zero rejected. This proves internal clients are being NATed through the DC's internet-facing NIC.

### Step 7: Client-1 joined to the domain

![Windows 11 Pro System Properties showing Client-1 joined to Soradomain.com](screenshots/S-9.webp)

System Properties on the Windows 11 Pro client shows the full computer name `Client-1.Soradomain.com` and domain `Soradomain.com`. A successful join confirms DNS (SRV record discovery), DHCP, and AD DS are all working.

### Step 8: Client-1 connectivity verification

![Client-1 CMD showing whoami, IP configuration and ping to DC1](screenshots/S-6.png)

`whoami` returns `soradomain\a-sora`, proving domain authentication. `ipconfig` shows DHCP-assigned `172.16.0.2/24`, gateway `172.16.0.1`, and DNS suffix `Soradomain.com`, and the ping to `172.16.0.1` returns 0% loss.

### Step 9: Client-1 external DNS resolution through the DC

![Client-1 nslookup google.com via 172.16.0.1](screenshots/S-7.webp)

`nslookup google.com 172.16.0.1` returns both IPv4 and IPv6 addresses, showing the DC's DNS service forwards external queries to upstream resolvers. The initial timeout line is the reverse (PTR) lookup of the DNS server's own name, which fails because no reverse lookup zone exists yet. It does not affect forward resolution.

---

## 5. Automated Bulk User Provisioning (PowerShell)

To populate the directory at scale, I used `Generate-Names-Create-Users.ps1` from Josh Madakor's [`joshmadakor1/AD_PS`](https://github.com/joshmadakor1/AD_PS) repository, adapted so accounts are created in this lab's `_USERS` OU instead of the original `_EMPLOYEES` OU. This produced 1,000+ user accounts without manual entry.

**How the script works**

- **Name generation:** the script does not read a `names.txt` file. Its `generate-random-name` function builds random names by alternating consonants and vowels, with a length of 3 to 6 characters, and combines two of them into a `first.last` username.
- **Password handling:** the plaintext `$PASSWORD_FOR_USERS` variable is converted to a secure string with `ConvertTo-SecureString` before use.
- **Account creation:** each account is created with `New-AdUser`, using `-PasswordNeverExpires $true` and `-Enabled $true`, and placed in the target OU.

| File | Purpose |
|---|---|
| [`scripts/Generate-Names-Create-Users.ps1`](scripts/Generate-Names-Create-Users.ps1) | Generates random `first.last` usernames and creates enabled accounts with `New-AdUser` in the `_USERS` OU |

Run from an elevated PowerShell session on DC-1 (set `$PASSWORD_FOR_USERS` and the target OU inside the script first):

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\scripts\Generate-Names-Create-Users.ps1
```

Results are visible in Step 4 above.

> **Credit:** Script by Josh Madakor ([`joshmadakor1/AD_PS`](https://github.com/joshmadakor1/AD_PS)). Adapted for this lab's domain and the `_USERS` OU.

---

## 6. Troubleshooting & Lessons Learned

### 6.1 RRAS NAT interface binding mismatch and DNS forwarding

- **Symptom:** Client-1 could reach DC-1 but had no internet access and could not resolve external names.
- **Root Cause:** The NAT interfaces in RRAS were bound to the wrong adapters (the public/private roles were mismatched), and the DNS server had no upstream forwarder, so external queries had nowhere to go.
- **Resolution:** Set `INTER-NET` as the public interface with NAT enabled, and the internal NIC as the private interface. Added `8.8.8.8` as a DNS forwarder. Internal clients then reached the internet (see Steps 6 and 9).

### 6.2 ADUC "Access is denied" when deleting OUs

- **Symptom:** Deleting an OU in Active Directory Users and Computers failed with "Access is denied."
- **Root Cause:** OUs are created with "Protect object from accidental deletion" enabled by default, and the setting is hidden unless Advanced Features is on.
- **Resolution:** Enabled **View > Advanced Features**, opened the OU's **Object** tab, unchecked **Protect object from accidental deletion**, then deleted the OU.

### 6.3 Windows 11 Home blocking domain join

- **Symptom:** Domain join from `sysdm.cpl` was unavailable on the client.
- **Root Cause:** Windows 11 Home does not support joining an Active Directory domain.
- **Resolution:** Performed an in-place upgrade to Windows 11 Pro using the generic upgrade key `VK7JG-NPHTM-C97JM-9MPGT-3V66T` (a public generic key that changes the edition without activating Windows). The domain join then succeeded (Step 7).

### 6.4 Host memory tuning on an 8 GB RAM laptop

- **Symptom:** Running two VMs alongside the host OS caused heavy paging and sluggish performance.
- **Root Cause:** Default VM memory allocations left too little RAM for the host.
- **Resolution:** Allocated 2-3 GB RAM to DC-1 and 2 GB RAM to Client-1, leaving enough headroom for the host. Both VMs ran stably with all roles enabled.

---

## Key Takeaways

- Built and verified AD DS, DNS, DHCP, and RRAS NAT working together on a dual-homed domain controller.
- Isolated domain traffic on an internal network while providing controlled internet access through NAT.
- Automated large-scale account creation with an adapted PowerShell script (`Generate-Names-Create-Users.ps1`) that generates random `first.last` usernames and provisions enabled accounts into the `_USERS` OU.
- Diagnosed and fixed real-world issues across routing, DNS, OU protection, Windows editions, and resource constraints.

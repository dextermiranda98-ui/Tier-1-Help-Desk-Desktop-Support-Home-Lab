# 🖥️ Tier 1 Help Desk & Desktop Support Lab

Welcome to my **Tier 1 Help Desk & Desktop Support** portfolio. This repository hosts troubleshooting playbooks, standard operating procedures (SOPs), ticketing workflows, and lab notes built in my virtualized test environment (`lab.local`).

Engineered in **VMware Workstation**, the lab focuses on **Tier 1 end-user support, Windows 11 workstation diagnostics, Active Directory user administration, Group Policy deployment, local network troubleshooting, and clear ticket documentation**.

---

## 🗺️ Lab Topology & Environment

| Hostname | Operating System | Role | Static IP | Subnet Mask | DNS Server |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DC01-Server` | Windows Server 2022 | Domain Controller, DNS, File Server (`lab.local`) | `192.168.10.10` | `255.255.255.0` | `192.168.10.10` |
| `WIN11-CL01` | Windows 11 Enterprise | Domain-Joined Workstation / Endpoint | `192.168.10.20` | `255.255.255.0` | `192.168.10.10` |

* **Ticketing & Support Queue:** osTicket (Tier 1 Help Desk intake, triage, priority handling, and SLA tracking)
* **Lab Host:** VMware Workstation (`192.168.10.0/24` isolated network segment)

---

## 📁 Repository Structure & Procedures

### 1. 🛠️ Tier 1 Troubleshooting & Endpoint Diagnostics
* **Focus:** Step-by-step resolution guides for common Tier 1 support tickets and Windows 11 endpoint issues.
* **Network & DNS Isolation:** Static IPv4 configuration (`192.168.10.0/24`), pointing client DNS to `DC01-Server` (`192.168.10.10`) for domain discovery and `SYSVOL` access, and isolating Layer 3 connectivity vs. DNS resolution using `ipconfig /all`, `ipconfig /flushdns`, `ping` (IP vs. FQDN), `nslookup lab.local`, `tracert`, and `netstat`.
* **Windows 11 Diagnostics & Repair:** Reviewing Event Viewer (`System` and `Application` logs), monitoring CPU/memory/disk bottlenecks with Task Manager and Resource Monitor, managing background services (`services.msc`) and print queues (`spoolsv.exe`), running `sfc /scannow` and `DISM` repairs, and diagnosing corrupted vs. temporary user profiles.

### 2. 👤 Active Directory, File Shares & Group Policy
* **Focus:** Standard operating procedures for Tier 1 account administration, shared drives, and endpoint configuration.
* **AD DS & Account Management:** Promoting `DC01-Server` for `lab.local`, joining `WIN11-CL01`, verifying secure channel/policy state (`whoami`, `gpresult /r`, `Test-ComputerSecureChannel`), organizing OUs (`IT_Staff`), users (`ttech`), and security groups (`CompanyShare_Users`) in ADUC, and handling account lockouts, password resets, and group access requests.
* **File Shares & GPOs:** Provisioning `C:\CompanyShare` with NTFS and Share permissions, testing manual drive mapping (`net use Z:` and File Explorer), deploying drive maps via Group Policy (`User Configuration > Preferences > Windows Settings > Drive Maps`), and verifying updates with `gpupdate /force` and `gpresult /r`.

### 3. 🎫 Ticketing Workflows & Knowledge Base
* **Focus:** Structured queue management, clean handoffs, and repeatable end-user documentation.
* **Contents:** osTicket categories, priority/SLA workflows, clear ticket notes and escalation handoffs, and step-by-step user support guides.

### 4. 🧪 Lab Test Logs & Key Takeaways
* **Focus:** Step-by-step lab notes, verification checks, and lessons learned from troubleshooting real configuration issues.
* **Subnet & DNS Alignment:** Client domain joins and `gpresult` policy pulls fail if secondary public DNS entries remain on the client NIC or if VMs sit on mismatched subnets.
* **Policy Scope & Isolation:** Linking computer/user GPOs to custom OUs rather than default containers (`CN=Users` / `CN=Computers`) keeps inheritance predictable, and testing IP before hostname immediately separates network faults from DNS faults.

---

## ⚙️ Core Tier 1 Competencies

* **Help Desk & Desktop Support:** Tier 1 troubleshooting, Windows 10/11 support, `sfc` / `DISM` / Event Viewer / Task Manager / print spooler diagnostics, user profile issues, ticket documentation, and SLA awareness
* **Identity, Directory & File Access (Lab):** Active Directory (AD DS), ADUC, OUs, security groups, password resets/unlocks, GPO drive mappings, `gpupdate` / `gpresult`, NTFS/Share permissions, and core networking (`TCP/IP`, `DNS`, `DHCP`, `ipconfig`, `nslookup`, `ping`)
* **Support Tools & Virtualization:** osTicket, Windows Server 2022, and VMware Workstation

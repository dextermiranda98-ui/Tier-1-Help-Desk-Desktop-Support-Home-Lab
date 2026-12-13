# 🖥️ Tier 1 Help Desk & Desktop Support Home Lab

A hands-on virtualized home lab built in **VMware Workstation** (`lab.local`) to practice everyday **Tier 1 Help Desk and Desktop Support** tasks—including user account administration, network drive mapping, Windows 11 troubleshooting, network diagnostics, and ticket documentation.

---

## 🗺️ Lab Setup & Topology

| Hostname | Operating System | Role | Static IP | Subnet Mask | DNS Server |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DC01-Server` | Windows Server 2022 | Domain Controller, DNS, File Server (`lab.local`) | `192.168.10.10` | `255.255.255.0` | `192.168.10.10` |
| `WIN11-CL01` | Windows 11 Enterprise | Domain-Joined User Workstation | `192.168.10.20` | `255.255.255.0` | `192.168.10.10` |

* **Ticketing System:** osTicket (basic ticket intake, triage, and resolution notes)
* **Virtualization Platform:** VMware Workstation (`192.168.10.0/24` local lab network)

---

## 🛠️ Core Tier 1 Tasks Practiced

### 1. User Account & Access Support (Active Directory)
* Joined `WIN11-CL01` to the `lab.local` domain and verified domain login and policy status (`whoami`, `gpresult /r`, `Test-ComputerSecureChannel`).
* Managed basic user accounts (`ttech`), departmental Organizational Units (`IT_Staff`), and security groups (`CompanyShare_Users`) in **Active Directory Users and Computers (ADUC)**.
* Practiced common Tier 1 account tickets: password resets, unlocking locked-out accounts, and updating group memberships for folder access.

### 2. Shared Drives & Basic Group Policy
* Created a shared folder (`C:\CompanyShare`) with NTFS and Share permissions.
* Mapped network drives manually (`net use Z:` and File Explorer) and verified automated drive mapping via Group Policy (`User Configuration > Preferences > Windows Settings > Drive Maps`).
* Refreshed and verified workstation policies using `gpupdate /force` and `gpresult /r`.

### 3. Windows 11 Workstation Troubleshooting
* **Logs & Errors:** Checked **Event Viewer** (`System` and `Application` logs) to identify application crashes and service errors.
* **Performance & Apps:** Checked CPU, memory, and disk usage in **Task Manager** and **Resource Monitor** to troubleshoot slow or frozen apps.
* **Print Spooler & Services:** Restarted stuck print queues (`spoolsv.exe`) and checked background services in `services.msc`.
* **System & Profile Fixes:** Ran `sfc /scannow` and `DISM` to repair system files, and practiced identifying temporary or corrupted user profiles.

### 4. Basic Network & DNS Troubleshooting
* Configured static IPv4 settings (`192.168.10.0/24`) and pointed workstation DNS to `DC01-Server` (`192.168.10.10`).
* Used command-line tools to isolate local network vs. DNS issues:
  * `ipconfig /all` and `ipconfig /flushdns`
  * `ping` (testing IP connectivity vs. hostname resolution)
  * `nslookup lab.local`
  * `tracert` and `netstat`

### 5. Ticket Documentation (osTicket)
* Logged simulated user issues in **osTicket** with clear problem descriptions, troubleshooting steps taken, root causes, and resolution notes.

---

## 💡 Key Lessons Learned
* **Check DNS & Subnets First:** Domain joins and Group Policy updates fail if a workstation has the wrong subnet mask or a secondary public DNS server configured.
* **Isolate Step-by-Step:** Pinging an IP address before testing a hostname quickly tells you whether an issue is a network connection problem or a DNS problem.
* **Document Clearly:** Recording exact commands run and error messages seen makes repeat fixes faster and escalations cleaner.

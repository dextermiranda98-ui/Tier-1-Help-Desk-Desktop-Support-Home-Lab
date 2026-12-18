# 🖥️ Tier 1 Help Desk & Desktop Support Home Lab

A hands-on virtualized home lab built in **VMware Workstation** (`lab.local`) to practice everyday **Tier 1 Help Desk and Desktop Support** tasks—including user account support, Windows 11 troubleshooting, network diagnostics, and ticket documentation.

---

## 🗺️ Lab Setup & Topology

| Hostname | Operating System | Role | Static IP | Subnet Mask | DNS Server |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DC01-Server` | Windows Server 2022 | Domain Controller & DNS (`lab.local`) | `192.168.10.10` | `255.255.255.0` | `192.168.10.10` |
| `WIN11-CL01` | Windows 11 Enterprise | Domain-Joined User Workstation | `192.168.10.20` | `255.255.255.0` | `192.168.10.10` |

* **Ticketing System:** osTicket (ticket intake, triage, escalation notes, and resolution documentation)
* **Virtualization Platform:** VMware Workstation (`192.168.10.0/24` isolated lab network)

---

## 🛠️ Core Tier 1 Tasks Practiced

### 1. User Account & Access Support (Active Directory)
* Joined `WIN11-CL01` to the `lab.local` domain and verified workstation domain status (`whoami`, `Test-ComputerSecureChannel`).
* Managed basic user accounts (`ttech`), departmental Organizational Units (`IT_Staff`), and security groups (`CompanyShare_Users`) in **Active Directory Users and Computers (ADUC)**.
* Practiced standard Tier 1 requests: password resets, unlocking locked-out accounts, and verifying/escalating group-based access issues.

### 2. Windows 11 Workstation Troubleshooting
* **Logs & Errors:** Checked **Event Viewer** (`System` and `Application` logs) to spot application crashes and service failures.
* **Performance & Apps:** Monitored CPU, memory, and disk usage in **Task Manager** and **Resource Monitor** to diagnose slow or frozen endpoints.
* **Print Spooler & Services:** Restarted stuck print queues (`spoolsv.exe`) and checked service states in `services.msc`.
* **Drive & Profile Checks:** Verified mapped drive visibility (`net use`), checked for temporary/corrupted user profiles, and ran `sfc /scannow` and `DISM` repairs before escalating deeper OS or permission faults.

### 3. Basic Network & DNS Troubleshooting
* Configured static IPv4 settings (`192.168.10.0/24`) and pointed workstation DNS to `DC01-Server` (`192.168.10.10`).
* Used CLI tools to isolate local connectivity vs. DNS faults:
  * `ipconfig /all` and `ipconfig /flushdns`
  * `ping` (IP vs. hostname reachability)
  * `nslookup lab.local`
  * `tracert` and `netstat`

### 4. Ticket Documentation (osTicket)
* Logged simulated Tier 1 tickets with clear summaries, steps reproduced, CLI/UI checks performed, root causes, and escalation or resolution notes.

---

## 📸 Evidence Screenshots


* `screenshots/01-vmware-network-setup.png` — VMware topology and adapter alignment
* `screenshots/02-ipconfig-dns-check.png` — `ipconfig /all`, `ping`, and `nslookup lab.local`
* `screenshots/03-aduc-ou-and-user.png` — `IT_Staff` OU, `ttech`, and account unlock/reset
* `screenshots/04-domain-trust-check.png` — `whoami` and `Test-ComputerSecureChannel`
* `screenshots/05-event-viewer-spooler.png` — Event Viewer / `services.msc` Print Spooler check
* `screenshots/06-taskmgr-sfc-dism.png` — Resource/performance check and `sfc` / `DISM` output
* `screenshots/07-osticket-resolution.png` — Sample Tier 1 ticket and resolution notes

---

## 💡 Key Lessons Learned
* **Check DNS & Subnets First:** Domain joins and internal name resolution break quickly if a workstation has mismatched subnet settings or stray public DNS entries.
* **Isolate Step-by-Step:** Verifying IP reachability before hostname resolution separates network faults from DNS issues.
* **Know the Tier 1 Boundary:** Documenting symptoms cleanly (`net use`, logs, screenshots) and escalating permission/policy changes prevents guesswork and speeds up resolution.

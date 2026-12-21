# 🖥️ Tier 1 Help Desk & Desktop Support Home Lab

A hands-on virtualized home lab built in **VMware Workstation** (`lab.local`) to practice everyday **Tier 1 Help Desk and Desktop Support** tasks—including Active Directory user support, Windows 11 endpoint diagnostics, network/DNS troubleshooting, and structured escalation workflows.

---

## 🗺️ Lab Setup & Topology

| Hostname | Operating System | Role | Static IP | Subnet Mask | DNS Server |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DC01-Server` | Windows Server 2022 | Domain Controller & DNS (`lab.local`) | `192.168.10.10` | `255.255.255.0` | `192.168.10.10` |
| `WIN11-CL01` | Windows 11 Enterprise | Domain-Joined User Workstation | `192.168.10.20` | `255.255.255.0` | `192.168.10.10` |

- **Virtualization Platform:** VMware Workstation (`192.168.10.0/24` isolated lab network)
- **Ticketing Background:** Production experience managing ticket intake, triage, SLA tracking, and escalations in **Jira** (current role), applied to the troubleshooting workflows in this lab.

---

## 🛠️ Core Tier 1 Tasks Practiced

### 1. User Account & Access Support (Active Directory)
- Joined `WIN11-CL01` to the `lab.local` domain and verified workstation domain status (`whoami`, `Test-ComputerSecureChannel -Verbose`).
- Managed user accounts (`ttech`), departmental Organizational Units (`IT_Staff`), and security groups (`CompanyShare_Users`) in **Active Directory Users and Computers (ADUC)**.
- Practiced standard Tier 1 requests: password resets, account lockout/unlock workflows, and verifying/escalating group-based access issues.

### 2. Windows 11 Workstation Troubleshooting
- **Logs & Errors:** Checked **Event Viewer** (`System` and `Application` logs) to spot application crashes, warning codes, and service failures.
- **Performance & Apps:** Monitored CPU, memory, and disk usage in **Task Manager** and **Resource Monitor** to diagnose slow or frozen endpoints.
- **Print Spooler & Services:** Restarted stuck print queues (`spoolsv.exe`) and checked service states in `services.msc`.
- **OS Repair Checks:** Ran `sfc /scannow` and `DISM` health checks to rule out corrupted system files before escalating deeper OS faults.

### 3. Basic Network & DNS Troubleshooting
- Configured static IPv4 settings (`192.168.10.0/24`) and pointed workstation DNS to `DC01-Server` (`192.168.10.10`).
- Used CLI tools to isolate local connectivity vs. DNS faults:
  - `ipconfig /all` and `ipconfig /flushdns`
  - `ping` (IP vs. hostname reachability)
  - `nslookup lab.local`

---

## 📸 Evidence Screenshots

Click any link below to view the full-resolution screenshot in the [`screenshots/`](screenshots/) folder:

- [01 — VMware Network Setup & Adapter Alignment](screenshots/01-vmware-network-setup.png)
- [02 — IP, Connectivity & DNS Verification (`ipconfig /all`, `ping`, `nslookup lab.local`)](screenshots/02-ipconfig-dns-check.png)
- [03 — Active Directory OU, User & Lockout Lifecycle (`IT_Staff`, `ttech`)](screenshots/03-aduc-ou-and-user.png)
- [04 — Domain Join & Secure Channel Trust (`whoami`, `Test-ComputerSecureChannel`)](screenshots/04-domain-trust-check.png)
- [05 — Event Viewer Error Inspection & Print Spooler Check](screenshots/05-event-viewer-spooler.png)
- [06 — Task Manager Performance & `sfc /scannow` / `DISM` Output](screenshots/06-taskmgr-sfc-dism.png)
---

## 💡 Key Lessons Learned
- **Check DNS & Subnets First:** Domain joins and internal name resolution break quickly if a workstation has mismatched subnet settings or stray public/IPv6 DNS entries.
- **Isolate Step-by-Step:** Verifying IP reachability before hostname resolution separates network faults from DNS issues.
- **Know the Tier 1 Boundary:** Documenting symptoms cleanly (CLI output, Event IDs, screenshots) and escalating deeper permission/policy changes prevents guesswork and speeds up resolution.

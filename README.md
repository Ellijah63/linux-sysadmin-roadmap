# Linux System Administration & Engineering Roadmap

Tracking daily 1% compounding gains toward enterprise Linux administration, RHCSA EX200 certification, and automated infrastructure engineering.

---

## 🛠️ Environment Specifications

* **Host Hardware:** Beelink SER10 MAX (AMD Ryzen AI 9 HX 370 / 64GB DDR5 / 1TB SSD)
* **Hypervisor:** VMware Workstation Pro 26H1 for Linux
* **Target OS:** Rocky Linux 9 (x86_64 Minimal)

---

## 🚀 Lab Progress & Nodes

### Node 1: `app01.lab.internal`
* **Status:** Operational
* **Primary Interface:** `ens160`
* **Assigned IP:** `192.168.139.128/24` (DHCP)
* **Gateway:** `192.168.139.2`

---

## 📅 Sprint Logs

* [x] **Day 1: Setup & Initialization** — Booted Rocky Linux 9 VM in VMware Workstation, verified IP/DNS connectivity via `ip addr` and `ping`, configured Git, and initialized repo structure.
* [x] **Day 2: Interface Discovery** — Audited network devices & profiles using `nmcli connection show`, `nmcli device status`, and `nmcli device show ens160`.
* [ ] **Day 3: Static IP Assignment** — Convert DHCP interface to static configuration via CLI.
* [ ] **Day 4: DNS & Name Resolution** — Configure `/etc/resolv.conf` and local `/etc/hosts`.
* [ ] **Day 5: Kernel Routing Tables** — Inspect and manage static kernel routes with `ip route`.
* [ ] **Day 6: Socket Auditing** — Audit open ports and TCP/UDP sockets using `ss -tulpn`.
* [ ] **Day 7: Lab 01 GitHub Commit** — Finalize documentation and submit Lab 01.
EOF

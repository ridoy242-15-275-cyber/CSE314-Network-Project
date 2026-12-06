# Multi-Campus Enterprise Network with Multi-Protocol Redistribution & NAT

**CSE314 — Computer Networks Lab Project**

An enterprise-grade Cisco Packet Tracer network architecture integrating **VLSM**, **Router-based DHCP**, **DNS & HTTP Services**, **all five routing mechanisms (Static, RIPv1, RIPv2, OSPF Area 0, and EIGRP AS 100)** with **mutual route redistribution**, and **NAT (PAT Overload + Static NAT)**.

---

## Repository Structure

```text
CSE314-Network-Project/
├── configs/
│   ├── R1_Edge.txt                 # OSPF <-> EIGRP, Static Default, PAT & Static NAT
│   ├── R2_Core.txt                 # OSPF <-> RIPv2, Router-on-a-Stick, DHCP Server
│   ├── R3_Core.txt                 # OSPF <-> Legacy RIPv1
│   ├── R4_EIGRP.txt                # Branch 1 Router (EIGRP AS 100)
│   ├── R5_RIPv2.txt                # Branch 2 Router (RIPv2)
│   ├── R6_RIPv1.txt                # Branch 3 Router (Legacy Classful RIPv1)
│   └── ISP_Router.txt              # Simulated ISP Gateway & Public Return Route
├── docs/
│   ├── vlsm_addressing_table.md    # Complete VLSM calculations & IP allocation matrix
│   └── PROJECT_REPORT.md           # Submission-ready academic project report
├── topology/                       # Target directory for the Cisco Packet Tracer (.pkt) file
└── README.md                       # Project overview & setup instructions
```

---

## Topology Overview

### ASCII Diagram

```text
                 [Internet_PC] 198.51.100.10/24
                       |
                 [SW_Internet]
                       | Gi0/1 (198.51.100.1)
                 [ISP_Router] --- Gi0/2 (8.8.8.1) --- [Public_Server] 8.8.8.8/24
                       | Gi0/0 (203.0.113.2/30)
                       | Static + NAT Outside
                       | Gi0/2 (203.0.113.1/30)
                   [R1_Edge] =========================== Se0/0/0 (172.16.0.12/30) === [R4_EIGRP]
                  /         \         OSPF <-> EIGRP                                      | Gi0/0
       Gi0/0     /           \ Gi0/1                                                 [SW_Branch1]
 (172.16.0.0/30)/             \ (172.16.0.8/30)                                           |
               /               \                                                      [PC_EIGRP]
          [R2_Core] -------- [R3_Core]                                              192.168.20.10/25
           /     \  172.16.0.4/30    \
  Gi0/2   /       \ Se0/0/0           \ Se0/0/0 (192.168.101.0/24)
 (802.1Q)/         \ (172.16.0.16/30)  \
[SW_Main_Campus]  [R5_RIPv2]          [R6_RIPv1]
  |-- VLAN 10: PC_Admin_1 (DHCP)        | Gi0/0
  |-- VLAN 20: PC_Student_1 (DHCP)    [SW_Branch3]
  |-- VLAN 30: DNS_Server (.10.98)      |
  |-- VLAN 30: Web_Server (.10.99)    [PC_RIPv1] 192.168.100.10/24
                    | Gi0/0
               [SW_Branch2]
                    |
                [PC_RIPv2] 192.168.30.10/26
```

### Mermaid Diagram

```mermaid
flowchart LR
    ISP["ISP_Router"] ---|203.0.113.0/30| R1["R1_Edge (OSPF/EIGRP/NAT)"]
    ISP ---|198.51.100.0/24| IPC["Internet_PC"]
    ISP ---|8.8.8.0/24| PSRV["Public_Server (8.8.8.8)"]
    R1 ---|172.16.0.0/30 OSPF A0| R2["R2_Core (OSPF/RIPv2/DHCP)"]
    R2 ---|172.16.0.4/30 OSPF A0| R3["R3_Core (OSPF/RIPv1)"]
    R3 ---|172.16.0.8/30 OSPF A0| R1
    R1 ---|172.16.0.12/30 EIGRP 100| R4["R4_EIGRP"] ---|192.168.20.0/25| PC1["PC_EIGRP"]
    R2 ---|802.1Q VLSM 192.168.10.0/24| SWM["SW_Main_Campus"]
    SWM --- ADM["PC_Admin_1 (/26 DHCP)"]
    SWM --- STU["PC_Student_1 (/27 DHCP)"]
    SWM --- DNS["DNS_Server (.10.98/28)"]
    SWM --- WEB["Web_Server (.10.99/28)"]
    R2 ---|172.16.0.16/30 RIPv2| R5["R5_RIPv2"] ---|192.168.30.0/26| PC2["PC_RIPv2"]
    R3 ---|192.168.101.0/24 RIPv1| R6["R6_RIPv1"] ---|192.168.100.0/24| PC3["PC_RIPv1"]
```

---

## Key Features Implemented

1. **VLSM (`192.168.10.0/24` + `/30` WANs):**
   - Admin LAN: `192.168.10.0/26` (62 usable hosts)
   - Student LAN: `192.168.10.64/27` (30 usable hosts)
   - Server Farm: `192.168.10.96/28` (14 usable hosts)
   - Core & Branch WANs: `172.16.0.0/30` – `172.16.0.16/30` (2 usable hosts per link)
   - Legacy RIPv1 Branch: Classful `192.168.100.0/24` & `192.168.101.0/24`
2. **Router-Based DHCP + DNS/HTTP:**
   - `R2_Core` serves `ADMIN_LAN` and `STUDENT_LAN` pools with excluded gateway/static ranges.
   - `DNS_Server` (`192.168.10.98`) resolves `www.campus.edu` → `192.168.10.99` (`Web_Server`).
3. **All 5 Routing Protocols & Mutual Redistribution:**
   - **OSPF Area 0** core ring (`R1_Edge`, `R2_Core`, `R3_Core`)
   - **EIGRP AS 100** (`R1_Edge` ↔ `R4_EIGRP`)
   - **RIPv2** (`R2_Core` ↔ `R5_RIPv2`)
   - **RIPv1** (`R3_Core` ↔ `R6_RIPv1`)
   - **Static Routing** (`R1_Edge` ↔ `ISP_Router`)
4. **NAT (PAT Overload + Static NAT):**
   - Internal campuses/branches translate via PAT on `R1_Edge Gi0/2` (`203.0.113.1`) to reach `8.8.8.8`.
   - `Web_Server` (`192.168.10.99`) is mapped via Static NAT to `203.0.113.10` for `Internet_PC`.

---

## Setup Instructions (Cisco Packet Tracer)

1. **Create Routers & Modules:** Place seven **Cisco 2911** routers (`R1_Edge`, `R2_Core`, `R3_Core`, `R4_EIGRP`, `R5_RIPv2`, `R6_RIPv1`, `ISP_Router`) and install an **`HWIC-2T`** serial module in Slot 0 on the six enterprise routers (power off router before inserting module, then power back on).
2. **Connect Links:** Wire GigabitEthernet and Serial DCE/DTE cables exactly as listed in [vlsm_addressing_table.md](docs/vlsm_addressing_table.md).
3. **Configure `SW_Main_Campus` (Catalyst 2960):**
   ```ios
   enable
   configure terminal
   vlan 10
    name ADMIN
   vlan 20
    name STUDENT
   vlan 30
    name SERVERS
   interface GigabitEthernet0/1
    switchport mode trunk
   interface FastEthernet0/1
    switchport mode access
    switchport access vlan 10
   interface FastEthernet0/2
    switchport mode access
    switchport access vlan 20
   interface range FastEthernet0/3 - 4
    switchport mode access
    switchport access vlan 30
   end
   ```
4. **Apply Router Configs:** Paste each file from [configs/](configs/) into its corresponding router's CLI (`enable` -> `configure terminal`).
5. **Configure End Devices & Servers:**
   - Set `PC_Admin_1` and `PC_Student_1` IP Configuration to **DHCP**.
   - Configure static IPs on `PC_EIGRP`, `PC_RIPv2`, `PC_RIPv1`, `Internet_PC`, `DNS_Server`, `Web_Server`, and `Public_Server` per [vlsm_addressing_table.md](docs/vlsm_addressing_table.md).
   - Enable DNS service on `DNS_Server` with A-records `www.campus.edu -> 192.168.10.99` and `dns.campus.edu -> 192.168.10.98`, and enable HTTP service on `Web_Server`.
6. **Save Topology:** Save the Packet Tracer file in `topology/` (e.g., `topology/MultiCampus_Enterprise_Network.pkt`) and run the verification tests in Section 6 of [PROJECT_REPORT.md](docs/PROJECT_REPORT.md).

# CSE314 Computer Networks Lab Project Report
## Multi-Campus Enterprise Network with Multi-Protocol Redistribution & NAT

**Course:** CSE314 — Computer Networks Lab  
**Project Title:** Multi-Campus Enterprise Network with Multi-Protocol Redistribution & NAT  
**Target Simulation Platform:** Cisco Packet Tracer (Cisco 2911 ISR Routers + Catalyst 2960 Switches)  

---

## 1. Abstract

Modern enterprise networks rarely operate as homogeneous routing environments; mergers, legacy branch equipment, and multi-vendor deployments frequently require distinct routing protocols to interoperate seamlessly. This project designs, configures, and documents a multi-campus enterprise network integrating **Variable Length Subnet Masking (VLSM)**, **Router-based DHCP**, **DNS and HTTP services**, **five routing mechanisms** (**Static Routing, RIPv1, RIPv2, OSPF Area 0, and EIGRP AS 100**) with **mutual route redistribution**, and **Network Address Translation (PAT/Overload and Static NAT)**.

A redundant three-router **OSPF Area 0** core backbone (`R1_Edge`, `R2_Core`, `R3_Core`) interconnects the Main Campus (segmented via VLSM and 802.1Q Router-on-a-Stick) with three heterogeneous branch campuses running **EIGRP AS 100**, **RIPv2**, and **legacy classful RIPv1**, respectively. Edge connectivity to a simulated ISP (`ISP_Router`) demonstrates default static routing, NAT Overload (PAT) for internal private hosts reaching external server `8.8.8.8`, and Static NAT exposing the internal enterprise web server (`www.campus.edu`) to external Internet users.

---

## 2. Network Architecture

### 2.1 Logical Topology

```mermaid
flowchart TB
    subgraph ISP["Public Internet (ISP Domain)"]
        InternetPC["Internet_PC<br/>198.51.100.10/24"] --- SW_ISP["SW_Internet"]
        SW_ISP --- ISP_R["ISP_Router<br/>Gi0/1: 198.51.100.1<br/>Gi0/2: 8.8.8.1"]
        ISP_R --- PublicSrv["Public_Server<br/>8.8.8.8/24"]
    end

    ISP_R -- "203.0.113.0/30<br/>Static + NAT Outside" --- R1["R1_Edge<br/>(OSPF <-> EIGRP, NAT/PAT)"]

    subgraph Core["OSPF Area 0 Core Backbone (Process 1)"]
        R1 -- "172.16.0.0/30" --- R2["R2_Core<br/>(OSPF <-> RIPv2, DHCP)"]
        R2 -- "172.16.0.4/30" --- R3["R3_Core<br/>(OSPF <-> RIPv1)"]
        R3 -- "172.16.0.8/30" --- R1
    end

    subgraph Branch1["Branch 1 — EIGRP AS 100"]
        R1 -- "172.16.0.12/30<br/>Serial0/0/0" --- R4["R4_EIGRP"]
        R4 --- SW1["SW_Branch1"]
        SW1 --- PC_EIGRP["PC_EIGRP<br/>192.168.20.10/25"]
    end

    subgraph MainCampus["Main Campus (VLSM 192.168.10.0/24)"]
        R2 == "802.1Q Trunk<br/>Gi0/2.10/.20/.30" ==> SW_Main["SW_Main_Campus"]
        SW_Main --- AdminPC["PC_Admin_1 (VLAN 10)<br/>DHCP: 192.168.10.0/26"]
        SW_Main --- StudentPC["PC_Student_1 (VLAN 20)<br/>DHCP: 192.168.10.64/27"]
        SW_Main --- DNSSrv["DNS_Server (VLAN 30)<br/>192.168.10.98/28"]
        SW_Main --- WebSrv["Web_Server (VLAN 30)<br/>192.168.10.99/28<br/>Static NAT: 203.0.113.10"]
    end

    subgraph Branch2["Branch 2 — RIPv2"]
        R2 -- "172.16.0.16/30<br/>Serial0/0/0" --- R5["R5_RIPv2"]
        R5 --- SW2["SW_Branch2"]
        SW2 --- PC_RIP2["PC_RIPv2<br/>192.168.30.10/26"]
    end

    subgraph Branch3["Branch 3 — Legacy RIPv1"]
        R3 -- "192.168.101.0/24<br/>Serial0/0/0" --- R6["R6_RIPv1"]
        R6 --- SW3["SW_Branch3"]
        SW3 --- PC_RIP1["PC_RIPv1<br/>192.168.100.10/24"]
    end
```

### 2.2 Hardware & Switch Port Allocation

All enterprise and ISP routers use **Cisco 2911 ISR** chassis equipped with an **HWIC-2T** serial module where WAN serial links terminate (`R1_Edge`, `R2_Core`, `R3_Core`, `R4_EIGRP`, `R5_RIPv2`, `R6_RIPv1`). Core backbone links use GigabitEthernet interfaces in a triangle ring for link-failure redundancy.

On **`SW_Main_Campus` (Cisco Catalyst 2960)**, VLAN segmentation isolates Main Campus traffic over a single 802.1Q trunk to `R2_Core` (`Gi0/2`):

| Switch Port | Mode | VLAN | Connected Device |
| :--- | :---: | :---: | :--- |
| `Gi0/1` | Trunk (802.1Q) | 10, 20, 30 | `R2_Core` (`Gi0/2`) |
| `Fa0/1` | Access | VLAN 10 (`ADMIN`) | `PC_Admin_1` |
| `Fa0/2` | Access | VLAN 20 (`STUDENT`) | `PC_Student_1` |
| `Fa0/3` | Access | VLAN 30 (`SERVERS`) | `DNS_Server` (`192.168.10.98`) |
| `Fa0/4` | Access | VLAN 30 (`SERVERS`) | `Web_Server` (`192.168.10.99`) |

---

## 3. VLSM Design

### 3.1 Main Campus Subnetting (`192.168.10.0/24`)

Instead of assigning three separate `/24` blocks (which would waste 700+ IP addresses), VLSM subdivides `192.168.10.0/24` from largest to smallest host requirement:

1. **Admin LAN (50 hosts required):** Assigned `192.168.10.0/26` (`255.255.255.192`), providing $2^6 - 2 = 62$ usable addresses (`192.168.10.1` – `192.168.10.62`).
2. **Student LAN (25 hosts required):** Assigned `192.168.10.64/27` (`255.255.255.224`), providing $2^5 - 2 = 30$ usable addresses (`192.168.10.65` – `192.168.10.94`).
3. **Server Farm (10 hosts required):** Assigned `192.168.10.96/28` (`255.255.255.240`), providing $2^4 - 2 = 14$ usable addresses (`192.168.10.97` – `192.168.10.110`).
4. **Remaining Block (`192.168.10.112` – `192.168.10.255`):** Preserved for future growth (`192.168.10.112/28` and `192.168.10.128/25`).

### 3.2 WAN Point-to-Point Links & Classful RIPv1 Exception

- All OSPF core links, the EIGRP WAN link, and the RIPv2 WAN link use **`/30`** subnets (`255.255.255.252`, 2 usable host IPs) carved from `172.16.0.0/24` (`172.16.0.0/30` through `172.16.0.16/30`), eliminating wasted address space on point-to-point links.
- **Branch 3 (RIPv1) Constraint:** Because RIPv1 is a **classful** routing protocol that omits subnet masks in routing updates, using `/30` or `/26` subnets on a RIPv1 link causes route drops or discontiguous-network blackholes. Therefore, Branch 3 intentionally uses two natural Class C `/24` networks: `192.168.101.0/24` (`R3_Core` ↔ `R6_RIPv1`) and `192.168.100.0/24` (`R6_RIPv1` LAN).

> See [vlsm_addressing_table.md](file:///C:/Users/USER/CSE314-Network-Project/docs/vlsm_addressing_table.md) for the complete IP, mask, range, broadcast, and gateway matrix.

---

## 4. Routing & Redistribution Strategy

This topology integrates **all five routing paradigms** with single-point domain boundaries to prevent routing loops:

| Protocol / Method | Scope | Routers Participating | Key Configuration Rationale |
| :--- | :--- | :--- | :--- |
| **OSPF (Process 1, Area 0)** | Core Ring + Main Campus LANs | `R1_Edge`, `R2_Core`, `R3_Core` | Fast convergence, loop-free SPF over redundant core ring; passive-interface on Main Campus VLAN subinterfaces. |
| **EIGRP (AS 100)** | Branch 1 | `R1_Edge`, `R4_EIGRP` | `no auto-summary` supports VLSM (`192.168.20.0/25` and `172.16.0.12/30`); passive LAN interface. |
| **RIPv2** | Branch 2 | `R2_Core`, `R5_RIPv2` | `version 2` + `no auto-summary` carries subnet masks for VLSM (`192.168.30.0/26` and `172.16.0.16/30`). |
| **RIPv1** | Branch 3 (Legacy) | `R3_Core`, `R6_RIPv1` | `version 1` with contiguous classful `/24` networks (`192.168.100.0/24`, `192.168.101.0/24`). |
| **Static Routing** | ISP Edge | `R1_Edge`, `ISP_Router` | `R1_Edge` default route `0.0.0.0/0` → `203.0.113.2`; `ISP_Router` return route `203.0.113.8/29` → `203.0.113.1`. |

### 4.1 Mutual Redistribution Details & Loop Prevention

1. **`R1_Edge` (OSPF ↔ EIGRP + Static Default):**
   - **EIGRP → OSPF:** `redistribute eigrp 100 subnets` (the `subnets` keyword is mandatory so OSPF redistributes classless `/25` and `/30` prefixes rather than dropping them).
   - **OSPF & Static → EIGRP:** EIGRP requires an explicit 5-tuple seed metric (`metric 1544 2000 255 1 1500`); without it, redistributed routes are silently suppressed. `redistribute static` injects the `0.0.0.0/0` default route (`D*EX`) into `R4_EIGRP`, while `default-information originate` under OSPF injects `O*E2 0.0.0.0/0` across the core.
2. **`R2_Core` (OSPF ↔ RIPv2):**
   - **RIPv2 → OSPF:** `redistribute rip subnets` injects `192.168.30.0/26` and `172.16.0.16/30` into OSPF Area 0.
   - **OSPF → RIPv2:** `redistribute ospf 1 metric 2` supplies the mandatory hop-count seed metric, and `default-information originate` propagates the OSPF-learned `0.0.0.0/0` default route to `R5_RIPv2`.
3. **`R3_Core` (OSPF ↔ Legacy RIPv1):**
   - **RIPv1 → OSPF:** `redistribute rip subnets` advertises `192.168.100.0/24` and `192.168.101.0/24` into OSPF Area 0.
   - **OSPF → RIPv1:** Because RIPv1 cannot carry VLSM masks (such as `/26`, `/27`, `/28`, `/30`) across different major networks, `R3_Core` configures `default-information originate` under `router rip` alongside `redistribute ospf 1 metric 2`. Consequently, `R6_RIPv1` installs `R* 0.0.0.0/0` via `192.168.101.1`, giving Branch 3 full reachability to every VLSM campus subnet and the Internet without classful mask conflicts.
4. **Loop Prevention:** Each external routing domain connects to the OSPF backbone at exactly one Autonomous System Boundary Router (ASBR), eliminating multi-point redistribution feedback loops. Administrative Distances (`EIGRP Internal 90 < OSPF 110 < RIP 120 < EIGRP External 170`) ensure optimal path selection.

---

## 5. DHCP, DNS & NAT Configuration

### 5.1 Router-Based DHCP (`R2_Core`)

`R2_Core` acts as the centralized DHCP server for Main Campus VLANs 10 and 20:
- **Exclusions:** `192.168.10.1 – 192.168.10.10` (Admin gateway & reserved devices) and `192.168.10.65 – 192.168.10.74` (Student gateway & reserved devices).
- **Pool `ADMIN_LAN`:** Network `192.168.10.0 255.255.255.192`, `default-router 192.168.10.1`, `dns-server 192.168.10.98`, `domain-name campus.edu`.
- **Pool `STUDENT_LAN`:** Network `192.168.10.64 255.255.255.224`, `default-router 192.168.10.65`, `dns-server 192.168.10.98`, `domain-name campus.edu`.

### 5.2 DNS & HTTP Web Server (Server Farm)

- **`DNS_Server` (`192.168.10.98/28`):** DNS service enabled with A-records:
  - `www.campus.edu` → `192.168.10.99`
  - `dns.campus.edu` → `192.168.10.98`
- **`Web_Server` (`192.168.10.99/28`):** HTTP service enabled serving the University Campus Portal page.

### 5.3 NAT: PAT (Overload) & Static NAT (`R1_Edge`)

- **Interface Roles:** All internal-facing interfaces on `R1_Edge` (`Gi0/0` to `R2_Core`, `Gi0/1` to `R3_Core`, and `Se0/0/0` to `R4_EIGRP`) are marked `ip nat inside`, while `Gi0/2` (facing `ISP_Router`) is marked `ip nat outside`.
- **PAT (Overload):** Standard ACL `10` explicitly denies the statically NATted `Web_Server` (`192.168.10.99`) and permits all internal campus and branch private ranges (`192.168.10.0/24`, `192.168.20.0/25`, `192.168.30.0/26`, `192.168.100.0/24`), overloaded onto `Gi0/2` (`203.0.113.1`):
  ```ios
  ip nat inside source list 10 interface GigabitEthernet0/2 overload
  ```
- **Static NAT:** Maps the internal `Web_Server` one-to-one to public IP `203.0.113.10`:
  ```ios
  ip nat inside source static 192.168.10.99 203.0.113.10
  ```
  `ISP_Router` routes `203.0.113.8/29` to `203.0.113.1`, allowing `Internet_PC` (`198.51.100.10`) to access the internal web portal at `http://203.0.113.10`.

---

## 6. Verification & Testing Results

> [!NOTE]
> **Execution Status:** `Verified Live in Cisco Packet Tracer`  
> The full 7-router, 5-switch, 9-host topology was built, wired, configured, and verified live in Cisco Packet Tracer and saved to [MultiCampus_Enterprise_Network.pkt](file:///C:/Users/USER/CSE314-Network-Project/topology/MultiCampus_Enterprise_Network.pkt). All 6 OSPF adjacencies reached `FULL`, zero routing convergence gaps were reported, and all tests **T1–T6** passed.

### 6.1 Verification Checklist Summary

| Test ID | Verification Target | Command / Action | Observed Result | Status |
| :---: | :--- | :--- | :--- | :---: |
| **T1** | DHCP Assignment on Main Campus PCs | Set `PC_Admin_1` & `PC_Student_1` to DHCP; ran `ipconfig /all` and `show ip dhcp binding` on `R2_Core`. | `PC_Admin_1` leased `192.168.10.12/26` (GW `192.168.10.1`, DNS `192.168.10.98`); `PC_Student_1` leased `192.168.10.75/27` (GW `192.168.10.65`, DNS `192.168.10.98`). | **PASS** |
| **T2** | OSPF / EIGRP / RIPv2 / RIPv1 Convergence | Ran `show ip route` on `R1_Edge`, `R2_Core`, `R3_Core`, `R4_EIGRP`, `R5_RIPv2`, `R6_RIPv1`, and `ISP_Router`. | All OSPF adjacencies `FULL`; zero convergence gaps. Every router installs `O`, `O E2`, `D`, `D EX`, `R`, `S`, and default `0.0.0.0/0` routes as designed. | **PASS** |
| **T3** | End-to-End Cross-Protocol Ping | Pinged from `PC_EIGRP` (`192.168.20.10`) to `PC_RIPv2` (`192.168.30.10`), `PC_RIPv1` (`192.168.100.10`), and `PC_Admin_1` (`192.168.10.12`), and vice versa. | `0%` packet loss (4/4 replies after initial ARP) across all campus and branch PCs. | **PASS** |
| **T4** | Internal DNS Resolution & HTTP | On `PC_EIGRP` and `PC_Student_1`: ran `nslookup www.campus.edu` and browsed `http://www.campus.edu`. | Resolved `www.campus.edu` → `192.168.10.99` via `DNS_Server` (`192.168.10.98`) and loaded the University Campus Portal page (`197` bytes HTML). | **PASS** |
| **T5** | PAT Overload to Internet (`8.8.8.8`) | Pinged `8.8.8.8` from `PC_Admin_1`, `PC_Student_1`, `PC_EIGRP`, `PC_RIPv2`, and `PC_RIPv1`; ran `show ip nat translations` on `R1_Edge`. | 4/4 ICMP replies (`0%` loss) from every internal host; `R1_Edge` displays PAT translations on `203.0.113.1:<port>` alongside static `203.0.113.10 <-> 192.168.10.99`. | **PASS** |
| **T6** | Static NAT from Internet | From `Internet_PC` (`198.51.100.10`), pinged `203.0.113.10` and browsed `http://203.0.113.10`. | 4/4 ICMP replies (`0%` loss) and successful HTTP load of `Web_Server` (`192.168.10.99`) translated by `R1_Edge` (`tcp 203.0.113.10:80 <-> 192.168.10.99:80`). | **PASS** |

---

### 6.2 Live Verification Outputs

#### T1 — DHCP Bindings & Client Leases (`R2_Core`, `PC_Admin_1`, `PC_Student_1`)

```ios
R2_Core#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.10.12    0001.6384.A78C           --                     Automatic
192.168.10.75    0006.2AC6.88A2           --                     Automatic
```

- **`PC_Admin_1` (`ipconfig /all`):** IPv4 `192.168.10.12`, Mask `255.255.255.192`, Default Gateway `192.168.10.1`, DHCP Server `192.168.10.1`, DNS Server `192.168.10.98`, DNS Suffix `campus.edu`.
- **`PC_Student_1` (`ipconfig /all`):** IPv4 `192.168.10.75`, Mask `255.255.255.224`, Default Gateway `192.168.10.65`, DHCP Server `192.168.10.65`, DNS Server `192.168.10.98`, DNS Suffix `campus.edu`.

#### T2 — Routing Table Verification (`show ip route`)

All three OSPF core routers (`R1_Edge` `1.1.1.1`, `R2_Core` `2.2.2.2`, `R3_Core` `3.3.3.3`) established `FULL` adjacencies on all core links.

```ios
R1_Edge#show ip route
Gateway of last resort is 203.0.113.2 to network 0.0.0.0

     172.16.0.0/16 is variably subnetted, 8 subnets, 2 masks
C       172.16.0.0/30 is directly connected, GigabitEthernet0/0
L       172.16.0.1/32 is directly connected, GigabitEthernet0/0
O       172.16.0.4/30 [110/2] via 172.16.0.2, 00:00:38, GigabitEthernet0/0
                      [110/2] via 172.16.0.9, 00:00:38, GigabitEthernet0/1
C       172.16.0.8/30 is directly connected, GigabitEthernet0/1
L       172.16.0.10/32 is directly connected, GigabitEthernet0/1
C       172.16.0.12/30 is directly connected, Serial0/0/0
L       172.16.0.13/32 is directly connected, Serial0/0/0
O E2    172.16.0.16/30 [110/20] via 172.16.0.2, 00:00:38, GigabitEthernet0/0
     192.168.10.0/24 is variably subnetted, 3 subnets, 3 masks
O       192.168.10.0/26 [110/2] via 172.16.0.2, 00:00:38, GigabitEthernet0/0
O       192.168.10.64/27 [110/2] via 172.16.0.2, 00:00:38, GigabitEthernet0/0
O       192.168.10.96/28 [110/2] via 172.16.0.2, 00:00:38, GigabitEthernet0/0
     192.168.20.0/25 is subnetted, 1 subnets
D       192.168.20.0/25 [90/2170112] via 172.16.0.14, 00:01:14, Serial0/0/0
     192.168.30.0/26 is subnetted, 1 subnets
O E2    192.168.30.0/26 [110/20] via 172.16.0.2, 00:00:38, GigabitEthernet0/0
O E2 192.168.100.0/24 [110/20] via 172.16.0.9, 00:00:38, GigabitEthernet0/1
O E2 192.168.101.0/24 [110/20] via 172.16.0.9, 00:00:38, GigabitEthernet0/1
     203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C       203.0.113.0/30 is directly connected, GigabitEthernet0/2
L       203.0.113.1/32 is directly connected, GigabitEthernet0/2
S*   0.0.0.0/0 [1/0] via 203.0.113.2
```

```ios
R2_Core#show ip route
Gateway of last resort is 172.16.0.1 to network 0.0.0.0

     172.16.0.0/16 is variably subnetted, 8 subnets, 2 masks
C       172.16.0.0/30 is directly connected, GigabitEthernet0/0
L       172.16.0.2/32 is directly connected, GigabitEthernet0/0
C       172.16.0.4/30 is directly connected, GigabitEthernet0/1
L       172.16.0.5/32 is directly connected, GigabitEthernet0/1
O       172.16.0.8/30 [110/2] via 172.16.0.1, 00:00:39, GigabitEthernet0/0
                      [110/2] via 172.16.0.6, 00:00:39, GigabitEthernet0/1
O E2    172.16.0.12/30 [110/20] via 172.16.0.1, 00:00:39, GigabitEthernet0/0
C       172.16.0.16/30 is directly connected, Serial0/0/0
L       172.16.0.17/32 is directly connected, Serial0/0/0
     192.168.10.0/24 is variably subnetted, 6 subnets, 4 masks
C       192.168.10.0/26 is directly connected, GigabitEthernet0/2.10
L       192.168.10.1/32 is directly connected, GigabitEthernet0/2.10
C       192.168.10.64/27 is directly connected, GigabitEthernet0/2.20
L       192.168.10.65/32 is directly connected, GigabitEthernet0/2.20
C       192.168.10.96/28 is directly connected, GigabitEthernet0/2.30
L       192.168.10.97/32 is directly connected, GigabitEthernet0/2.30
     192.168.20.0/25 is subnetted, 1 subnets
O E2    192.168.20.0/25 [110/20] via 172.16.0.1, 00:00:39, GigabitEthernet0/0
     192.168.30.0/26 is subnetted, 1 subnets
R       192.168.30.0/26 [120/1] via 172.16.0.18, 00:00:19, Serial0/0/0
O E2 192.168.100.0/24 [110/20] via 172.16.0.6, 00:00:39, GigabitEthernet0/1
O E2 192.168.101.0/24 [110/20] via 172.16.0.6, 00:00:39, GigabitEthernet0/1
O*E2 0.0.0.0/0 [110/1] via 172.16.0.1, 00:00:39, GigabitEthernet0/0
```

```ios
R3_Core#show ip route
Gateway of last resort is 172.16.0.10 to network 0.0.0.0

     172.16.0.0/16 is variably subnetted, 7 subnets, 2 masks
O       172.16.0.0/30 [110/2] via 172.16.0.5, 00:00:45, GigabitEthernet0/1
                      [110/2] via 172.16.0.10, 00:00:45, GigabitEthernet0/0
C       172.16.0.4/30 is directly connected, GigabitEthernet0/1
L       172.16.0.6/32 is directly connected, GigabitEthernet0/1
C       172.16.0.8/30 is directly connected, GigabitEthernet0/0
L       172.16.0.9/32 is directly connected, GigabitEthernet0/0
O E2    172.16.0.12/30 [110/20] via 172.16.0.10, 00:00:45, GigabitEthernet0/0
O E2    172.16.0.16/30 [110/20] via 172.16.0.5, 00:00:45, GigabitEthernet0/1
     192.168.10.0/24 is variably subnetted, 3 subnets, 3 masks
O       192.168.10.0/26 [110/2] via 172.16.0.5, 00:00:45, GigabitEthernet0/1
O       192.168.10.64/27 [110/2] via 172.16.0.5, 00:00:45, GigabitEthernet0/1
O       192.168.10.96/28 [110/2] via 172.16.0.5, 00:00:45, GigabitEthernet0/1
     192.168.20.0/25 is subnetted, 1 subnets
O E2    192.168.20.0/25 [110/20] via 172.16.0.10, 00:00:45, GigabitEthernet0/0
     192.168.30.0/26 is subnetted, 1 subnets
O E2    192.168.30.0/26 [110/20] via 172.16.0.5, 00:00:45, GigabitEthernet0/1
R    192.168.100.0/24 [120/1] via 192.168.101.2, 00:00:20, Serial0/0/0
     192.168.101.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.101.0/24 is directly connected, Serial0/0/0
L       192.168.101.1/32 is directly connected, Serial0/0/0
O*E2 0.0.0.0/0 [110/1] via 172.16.0.10, 00:00:45, GigabitEthernet0/0
```

```ios
R4_EIGRP#show ip route
Gateway of last resort is 172.16.0.13 to network 0.0.0.0

     172.16.0.0/16 is variably subnetted, 6 subnets, 2 masks
D EX    172.16.0.0/30 [170/2681856] via 172.16.0.13, 00:01:16, Serial0/0/0
D EX    172.16.0.4/30 [170/2681856] via 172.16.0.13, 00:00:41, Serial0/0/0
D EX    172.16.0.8/30 [170/2681856] via 172.16.0.13, 00:01:16, Serial0/0/0
C       172.16.0.12/30 is directly connected, Serial0/0/0
L       172.16.0.14/32 is directly connected, Serial0/0/0
D EX    172.16.0.16/30 [170/2681856] via 172.16.0.13, 00:00:41, Serial0/0/0
     192.168.10.0/24 is variably subnetted, 3 subnets, 3 masks
D EX    192.168.10.0/26 [170/2681856] via 172.16.0.13, 00:00:41, Serial0/0/0
D EX    192.168.10.64/27 [170/2681856] via 172.16.0.13, 00:00:41, Serial0/0/0
D EX    192.168.10.96/28 [170/2681856] via 172.16.0.13, 00:00:41, Serial0/0/0
     192.168.20.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.20.0/25 is directly connected, GigabitEthernet0/0
L       192.168.20.1/32 is directly connected, GigabitEthernet0/0
     192.168.30.0/26 is subnetted, 1 subnets
D EX    192.168.30.0/26 [170/2681856] via 172.16.0.13, 00:00:41, Serial0/0/0
D EX 192.168.100.0/24 [170/2681856] via 172.16.0.13, 00:00:41, Serial0/0/0
D EX 192.168.101.0/24 [170/2681856] via 172.16.0.13, 00:00:41, Serial0/0/0
D*EX 0.0.0.0/0 [170/2681856] via 172.16.0.13, 00:01:15, Serial0/0/0
```

```ios
R5_RIPv2#show ip route
Gateway of last resort is 172.16.0.17 to network 0.0.0.0

     172.16.0.0/16 is variably subnetted, 6 subnets, 2 masks
R       172.16.0.0/30 [120/1] via 172.16.0.17, 00:00:08, Serial0/0/0
R       172.16.0.4/30 [120/1] via 172.16.0.17, 00:00:08, Serial0/0/0
R       172.16.0.8/30 [120/2] via 172.16.0.17, 00:00:08, Serial0/0/0
R       172.16.0.12/30 [120/2] via 172.16.0.17, 00:00:08, Serial0/0/0
C       172.16.0.16/30 is directly connected, Serial0/0/0
L       172.16.0.18/32 is directly connected, Serial0/0/0
     192.168.10.0/24 is variably subnetted, 3 subnets, 3 masks
R       192.168.10.0/26 [120/2] via 172.16.0.17, 00:00:08, Serial0/0/0
R       192.168.10.64/27 [120/2] via 172.16.0.17, 00:00:08, Serial0/0/0
R       192.168.10.96/28 [120/2] via 172.16.0.17, 00:00:08, Serial0/0/0
     192.168.20.0/25 is subnetted, 1 subnets
R       192.168.20.0/25 [120/2] via 172.16.0.17, 00:00:08, Serial0/0/0
     192.168.30.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.30.0/26 is directly connected, GigabitEthernet0/0
L       192.168.30.1/32 is directly connected, GigabitEthernet0/0
R    192.168.100.0/24 [120/2] via 172.16.0.17, 00:00:08, Serial0/0/0
R    192.168.101.0/24 [120/2] via 172.16.0.17, 00:00:08, Serial0/0/0
R*   0.0.0.0/0 [120/1] via 172.16.0.17, 00:00:08, Serial0/0/0
```

```ios
R6_RIPv1#show ip route
Gateway of last resort is 192.168.101.1 to network 0.0.0.0

R    172.16.0.0/16 [120/2] via 192.168.101.1, 00:00:10, Serial0/0/0
R    192.168.10.0/24 [120/2] via 192.168.101.1, 00:00:10, Serial0/0/0
R    192.168.20.0/24 [120/2] via 192.168.101.1, 00:00:10, Serial0/0/0
R    192.168.30.0/24 [120/2] via 192.168.101.1, 00:00:10, Serial0/0/0
     192.168.100.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.100.0/24 is directly connected, GigabitEthernet0/0
L       192.168.100.1/32 is directly connected, GigabitEthernet0/0
     192.168.101.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.101.0/24 is directly connected, Serial0/0/0
L       192.168.101.2/32 is directly connected, Serial0/0/0
R*   0.0.0.0/0 [120/1] via 192.168.101.1, 00:00:10, Serial0/0/0
```

```ios
ISP_Router#show ip route
Gateway of last resort is not set

     8.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       8.8.8.0/24 is directly connected, GigabitEthernet0/2
L       8.8.8.1/32 is directly connected, GigabitEthernet0/2
     198.51.100.0/24 is variably subnetted, 2 subnets, 2 masks
C       198.51.100.0/24 is directly connected, GigabitEthernet0/1
L       198.51.100.1/32 is directly connected, GigabitEthernet0/1
     203.0.113.0/24 is variably subnetted, 3 subnets, 3 masks
C       203.0.113.0/30 is directly connected, GigabitEthernet0/0
L       203.0.113.2/32 is directly connected, GigabitEthernet0/0
S       203.0.113.8/29 [1/0] via 203.0.113.1
```

#### T3 — End-to-End Cross-Protocol Connectivity

| Source Host | Destination Host (IP) | Protocol Path | Result |
| :--- | :--- | :--- | :---: |
| `PC_EIGRP` (`192.168.20.10`) | `PC_RIPv2` (`192.168.30.10`) | EIGRP → OSPF → RIPv2 | Sent=4, Received=4, Lost=0 (`0%` loss, avg 16ms) |
| `PC_EIGRP` (`192.168.20.10`) | `PC_RIPv1` (`192.168.100.10`) | EIGRP → OSPF → RIPv1 | Sent=4, Received=4, Lost=0 (`0%` loss, avg 19ms) |
| `PC_EIGRP` (`192.168.20.10`) | `PC_Admin_1` (`192.168.10.12`) | EIGRP → OSPF (ROAS VLAN 10) | Sent=4, Received=4, Lost=0 (`0%` loss, avg 5ms) |
| `PC_RIPv1` (`192.168.100.10`) | `PC_EIGRP` (`192.168.20.10`) | RIPv1 → OSPF → EIGRP | Sent=4, Received=4, Lost=0 (`0%` loss, avg 8ms) |
| `PC_Admin_1` (`192.168.10.12`) | `PC_RIPv2` (`192.168.30.10`) | OSPF → RIPv2 | Sent=4, Received=4, Lost=0 (`0%` loss, avg 3ms) |

#### T4 — DNS & HTTP Service Verification (`PC_EIGRP`, `PC_Student_1`)

```text
PC_Student_1> nslookup www.campus.edu
Server: [192.168.10.98]
Address:  192.168.10.98

Non-authoritative answer:
Name:   www.campus.edu
Address:   192.168.10.99
```

- `PC_EIGRP` (`nslookup www.campus.edu`): Resolved `www.campus.edu` → `192.168.10.99` via `192.168.10.98`.
- `PC_EIGRP` & `PC_Student_1` (`http://www.campus.edu`): Rendered `University Campus Portal — Welcome to www.campus.edu (Server Farm 192.168.10.99 / Static NAT 203.0.113.10)` (`197` bytes HTML).

#### T5 & T6 — PAT Overload (`8.8.8.8`) & Static NAT (`203.0.113.10`)

- **PAT Overload Pings to `8.8.8.8`:**
  - `PC_Admin_1` (`192.168.10.12`): Sent=4, Received=4, Lost=0 (`0%` loss, avg 5ms)
  - `PC_Student_1` (`192.168.10.75`): Sent=4, Received=4, Lost=0 (`0%` loss, avg 12ms)
  - `PC_EIGRP` (`192.168.20.10`): Sent=4, Received=4, Lost=0 (`0%` loss, avg 11ms)
  - `PC_RIPv2` (`192.168.30.10`): Sent=4, Received=4, Lost=0 (`0%` loss, avg 15ms)
  - `PC_RIPv1` (`192.168.100.10`): Sent=4, Received=4, Lost=0 (`0%` loss, avg 19ms)
- **Static NAT from `Internet_PC` (`198.51.100.10`):**
  - `ping 203.0.113.10`: Sent=4, Received=4, Lost=0 (`0%` loss, avg 6ms)
  - Web Browser `http://203.0.113.10`: Rendered `University Campus Portal — Welcome to www.campus.edu (Server Farm 192.168.10.99 / Static NAT 203.0.113.10)` (`197` bytes HTML)

```ios
R1_Edge#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 203.0.113.1:1024  192.168.100.10:5   8.8.8.8:5          8.8.8.8:1024
icmp 203.0.113.1:1025  192.168.100.10:6   8.8.8.8:6          8.8.8.8:1025
icmp 203.0.113.1:1026  192.168.100.10:7   8.8.8.8:7          8.8.8.8:1026
icmp 203.0.113.1:1027  192.168.100.10:8   8.8.8.8:8          8.8.8.8:1027
icmp 203.0.113.1:1028  192.168.10.75:1    8.8.8.8:1          8.8.8.8:1028
icmp 203.0.113.1:1029  192.168.10.75:2    8.8.8.8:2          8.8.8.8:1029
icmp 203.0.113.1:1030  192.168.10.75:3    8.8.8.8:3          8.8.8.8:1030
icmp 203.0.113.1:1031  192.168.10.75:4    8.8.8.8:4          8.8.8.8:1031
icmp 203.0.113.1:5     192.168.10.12:5    8.8.8.8:5          8.8.8.8:5
...
icmp 203.0.113.1:25    192.168.20.10:25   8.8.8.8:25         8.8.8.8:25
...
icmp 203.0.113.1:1     192.168.30.10:1    8.8.8.8:1          8.8.8.8:1
...
icmp 203.0.113.10:1    192.168.10.99:1    198.51.100.10:1    198.51.100.10:1
---  203.0.113.10      192.168.10.99      ---                ---
tcp 203.0.113.10:80    192.168.10.99:80   198.51.100.10:1025 198.51.100.10:1025

R1_Edge#show ip nat statistics
Total translations: 30 (1 static, 29 dynamic, 29 extended)
Outside Interfaces: GigabitEthernet0/2
Inside Interfaces: GigabitEthernet0/0 , GigabitEthernet0/1 , Serial0/0/0
Hits: 33  Misses: 29
Expired translations: 0
```

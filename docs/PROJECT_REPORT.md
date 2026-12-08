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

    subgraph Core["OSPF Area 0 Core Backbone (Process 1 + MD5 Auth)"]
        R1 -- "172.16.0.0/30 (MD5)" --- R2["R2_Core<br/>(OSPF <-> RIPv2, DHCP)"]
        R2 -- "172.16.0.4/30 (MD5)" --- R3["R3_Core<br/>(OSPF <-> RIPv1)"]
        R3 -- "172.16.0.8/30 (MD5)" --- R1
    end

    subgraph Branch1["Branch 1 — EIGRP AS 100 (DHCP)"]
        R1 -- "172.16.0.12/30<br/>Serial0/0/0" --- R4["R4_EIGRP (DHCP)"]
        R4 --- SW1["SW_Branch1"]
        SW1 --- PC_EIGRP["PC_EIGRP<br/>DHCP: 192.168.20.11/25"]
        SW1 --- PC_EIGRP2["PC_EIGRP_2<br/>DHCP: 192.168.20.13/25"]
    end

    subgraph MainCampus["Main Campus (VLSM 192.168.10.0/24)"]
        R2 == "802.1Q Trunk<br/>Gi0/2.10/.20/.30" ==> SW_Main["SW_Main_Campus"]
        SW_Main --- AdminPC1["PC_Admin_1 (VLAN 10)<br/>DHCP: 192.168.10.11/26"]
        SW_Main --- AdminPC2["PC_Admin_2 (VLAN 10)<br/>DHCP: 192.168.10.12/26"]
        SW_Main --- StudentPC1["PC_Student_1 (VLAN 20)<br/>DHCP: 192.168.10.75/27"]
        SW_Main --- StudentPC2["PC_Student_2 (VLAN 20)<br/>DHCP: 192.168.10.77/27"]
        SW_Main --- DNSSrv["DNS_Server (VLAN 30)<br/>192.168.10.98/28"]
        SW_Main --- WebSrv["Web_Server (VLAN 30)<br/>192.168.10.99/28<br/>Static NAT: 203.0.113.10"]
    end

    subgraph Branch2["Branch 2 — RIPv2 (DHCP)"]
        R2 -- "172.16.0.16/30<br/>Serial0/0/0" --- R5["R5_RIPv2 (DHCP)"]
        R5 --- SW2["SW_Branch2"]
        SW2 --- PC_RIP2["PC_RIPv2<br/>DHCP: 192.168.30.12/26"]
        SW2 --- PC_RIP2_2["PC_RIPv2_2<br/>DHCP: 192.168.30.13/26"]
    end

    subgraph Branch3["Branch 3 — Legacy RIPv1"]
        R3 -- "192.168.101.0/24<br/>Serial0/0/0" --- R6["R6_RIPv1"]
        R6 --- SW3["SW_Branch3"]
        SW3 --- PC_RIP1["PC_RIPv1<br/>192.168.100.10/24"]
        SW3 --- PC_RIP1_2["PC_RIPv1_2<br/>192.168.100.11/24"]
    end
```

### 2.2 Hardware & Switch Port Allocation

All enterprise and ISP routers use **Cisco 2911 ISR** chassis equipped with an **HWIC-2T** serial module where WAN serial links terminate (`R1_Edge`, `R2_Core`, `R3_Core`, `R4_EIGRP`, `R5_RIPv2`, `R6_RIPv1`). Core backbone links use GigabitEthernet interfaces in a triangle ring for link-failure redundancy.

On **`SW_Main_Campus` (Cisco Catalyst 2960)**, VLAN segmentation isolates Main Campus traffic over a single 802.1Q trunk to `R2_Core` (`Gi0/2`):

| Switch Port | Mode | VLAN | Connected Device |
| :--- | :---: | :---: | :--- |
| `Gi0/1` | Trunk (802.1Q) | 10, 20, 30 | `R2_Core` (`Gi0/2`) |
| `Fa0/1` | Access | VLAN 10 (`ADMIN`) | `PC_Admin_1` (DHCP) |
| `Fa0/2` | Access | VLAN 20 (`STUDENT`) | `PC_Student_1` (DHCP) |
| `Fa0/3` | Access | VLAN 30 (`SERVERS`) | `DNS_Server` (`192.168.10.98`) |
| `Fa0/4` | Access | VLAN 30 (`SERVERS`) | `Web_Server` (`192.168.10.99`) |
| `Fa0/5` | Access | VLAN 10 (`ADMIN`) | `PC_Admin_2` (DHCP) |
| `Fa0/6` | Access | VLAN 20 (`STUDENT`) | `PC_Student_2` (DHCP) |

On each branch access switch (`SW_Branch1`, `SW_Branch2`, `SW_Branch3`), `Gi0/1` connects to the branch router (`Gi0/0`), while `Fa0/1` and `Fa0/2` connect the primary and secondary branch PCs (`PC_EIGRP` & `PC_EIGRP_2`, `PC_RIPv2` & `PC_RIPv2_2`, `PC_RIPv1` & `PC_RIPv1_2`).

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
| **OSPF (Process 1, Area 0)** | Core Ring + Main Campus LANs | `R1_Edge`, `R2_Core`, `R3_Core` | Explicit `router-id` (`1.1.1.1` / `2.2.2.2` / `3.3.3.3`), `passive-interface` on LAN/non-OSPF interfaces, and Area 0 MD5 authentication across core links. |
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

### 4.2 OSPF Core Hardening (`R1_Edge`, `R2_Core`, `R3_Core`)

To secure and stabilize the OSPF Area 0 core backbone:
- **Explicit Router IDs:** `router-id 1.1.1.1` (`R1_Edge`), `router-id 2.2.2.2` (`R2_Core`), and `router-id 3.3.3.3` (`R3_Core`).
- **Passive Interfaces:** `passive-interface` configured on all LAN/stub and non-OSPF WAN interfaces (`Gi0/2` and `Se0/0/0` on `R1_Edge`; `Gi0/2.10`, `Gi0/2.20`, `Gi0/2.30`, and `Se0/0/0` on `R2_Core`; `Se0/0/0` on `R3_Core`) to suppress unnecessary OSPF Hellos.
- **OSPF MD5 Authentication:** `area 0 authentication message-digest` under `router ospf 1` paired with `ip ospf authentication message-digest` and `ip ospf message-digest-key 1 md5 Cse314OspfKey` on all six core ring interfaces (`Gi0/0` and `Gi0/1` on `R1_Edge`, `R2_Core`, `R3_Core`).

---

## 5. DHCP, DNS & NAT Configuration

### 5.1 Router-Based DHCP (`R2_Core`, `R4_EIGRP`, `R5_RIPv2`)

1. **`R2_Core` (Main Campus VLANs 10 & 20):**
   - **Exclusions:** `192.168.10.1 – 192.168.10.10` (Admin gateway & reserved devices) and `192.168.10.65 – 192.168.10.74` (Student gateway & reserved devices).
   - **Pool `ADMIN_LAN`:** Network `192.168.10.0 255.255.255.192`, `default-router 192.168.10.1`, `dns-server 192.168.10.98`, `domain-name campus.edu`.
   - **Pool `STUDENT_LAN`:** Network `192.168.10.64 255.255.255.224`, `default-router 192.168.10.65`, `dns-server 192.168.10.98`, `domain-name campus.edu`.
2. **`R4_EIGRP` (Branch 1 — EIGRP AS 100):**
   - **Exclusions:** `192.168.20.1 – 192.168.20.10` (Branch 1 gateway & reserved range).
   - **Pool `BRANCH1_EIGRP`:** Network `192.168.20.0 255.255.255.128`, `default-router 192.168.20.1`, `dns-server 192.168.10.98`, `domain-name campus.edu`.
3. **`R5_RIPv2` (Branch 2 — RIPv2):**
   - **Exclusions:** `192.168.30.1 – 192.168.30.10` (Branch 2 gateway & reserved range).
   - **Pool `BRANCH2_RIPV2`:** Network `192.168.30.0 255.255.255.192`, `default-router 192.168.30.1`, `dns-server 192.168.10.98`, `domain-name campus.edu`.

### 5.2 DNS & HTTP Web Server (Server Farm)

- **`DNS_Server` (`192.168.10.98/28`):** DNS service enabled with A-records:
  - `www.campus.edu` → `192.168.10.99`
  - `portal.campus.edu` → `192.168.10.99`
  - `admin.campus.edu` → `192.168.10.99`
  - `dns.campus.edu` → `192.168.10.98`
- **`Web_Server` (`192.168.10.99/28`):** HTTP service enabled serving a custom `index.html` page titled **"CSE314 Multi-Campus Enterprise Network - Live Server"**.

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
> The upgraded 7-router, 5-switch, 14-host topology (including 5 new PCs, Branch 1/2 DHCP, OSPF MD5 hardening, and custom DNS/Web services) was verified live in Cisco Packet Tracer and saved to [MultiCampus_Enterprise_Network.pkt](file:///C:/Users/USER/CSE314-Network-Project/topology/MultiCampus_Enterprise_Network.pkt). All 6 OSPF MD5-authenticated adjacencies reached `FULL`, zero routing convergence gaps were reported, and all tests **T1–T6** passed.

### 6.1 Verification Checklist Summary

| Test ID | Verification Target | Command / Action | Observed Result | Status |
| :---: | :--- | :--- | :--- | :---: |
| **T1** | Router-Based DHCP (Main Campus, Branch 1, Branch 2) | Set `PC_Admin_1/2`, `PC_Student_1/2`, `PC_EIGRP/2`, `PC_RIPv2/2` to DHCP; verified `ipconfig /all` and `show ip dhcp binding` on `R2_Core`, `R4_EIGRP`, `R5_RIPv2`. | All 8 DHCP clients leased IPs from their respective pools (`192.168.10.11`, `.12`; `.75`, `.77`; `192.168.20.11`, `.13`; `192.168.30.12`, `.13`) with GW and DNS `192.168.10.98`. | **PASS** |
| **T2** | OSPF MD5 Hardening & Multi-Protocol Convergence | Checked `show ip ospf interface`, `show ip ospf neighbor`, and `pt_read_routes()` across all 7 routers. | `Message digest authentication enabled` (Key ID 1) on core interfaces; all 6 OSPF neighbors `FULL`; zero convergence gaps. | **PASS** |
| **T3** | End-to-End Cross-Protocol Ping (All New PCs) | Pinged across EIGRP ↔ RIPv2 ↔ RIPv1 ↔ Main Campus (`PC_EIGRP_2`, `PC_RIPv2_2`, `PC_RIPv1_2`, `PC_Admin_2`, `PC_Student_2`). | `0%` packet loss (4/4 replies after initial ARP) across all cross-protocol pairs. | **PASS** |
| **T4** | Custom DNS Resolution & Live HTTP Server | Ran `nslookup portal.campus.edu` and `nslookup admin.campus.edu`; opened `http://portal.campus.edu` and `http://admin.campus.edu` from `PC_Student_2` and `PC_Admin_2`. | Both domains resolved to `192.168.10.99` via `192.168.10.98` and rendered `"CSE314 Multi-Campus Enterprise Network - Live Server"` (`349` bytes HTML). | **PASS** |
| **T5** | PAT Overload to Internet (`8.8.8.8`) | Pinged `8.8.8.8` from all new and branch DHCP PCs (`PC_Admin_2`, `PC_Student_2`, `PC_EIGRP`, `PC_EIGRP_2`, `PC_RIPv2`, `PC_RIPv2_2`, `PC_RIPv1_2`); checked `show ip nat translations` on `R1_Edge`. | 4/4 ICMP replies (`0%` loss) from every internal host; `R1_Edge` shows `37` dynamic extended PAT translations via `203.0.113.1`. | **PASS** |
| **T6** | Static NAT from Internet | From `Internet_PC` (`198.51.100.10`), pinged `203.0.113.10` and browsed `http://203.0.113.10`. | 4/4 ICMP replies (`0%` loss) and HTTP load of `"CSE314 Multi-Campus Enterprise Network - Live Server"` (`tcp 203.0.113.10:80 <-> 192.168.10.99:80`). | **PASS** |

---

### 6.2 Live Verification Outputs

#### T1 — DHCP Bindings & Client Leases (`R2_Core`, `R4_EIGRP`, `R5_RIPv2`)

```ios
R2_Core#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.10.11    0001.6384.A78C           --                     Automatic
192.168.10.12    000C.859E.A48D           --                     Automatic
192.168.10.75    0006.2AC6.88A2           --                     Automatic
192.168.10.77    0050.0F79.E249           --                     Automatic

R4_EIGRP#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.20.11    0001.9618.6D33           --                     Automatic
192.168.20.13    0000.0CCD.B38E           --                     Automatic

R5_RIPv2#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.30.12    00D0.BAA1.9793           --                     Automatic
192.168.30.13    00D0.BA73.9C08           --                     Automatic
```

- **`PC_Admin_2` (`ipconfig /all`):** IPv4 `192.168.10.12`, Mask `255.255.255.192`, GW `192.168.10.1`, DHCP `192.168.10.1`, DNS `192.168.10.98`, Suffix `campus.edu`.
- **`PC_Student_2` (`ipconfig /all`):** IPv4 `192.168.10.77`, Mask `255.255.255.224`, GW `192.168.10.65`, DHCP `192.168.10.65`, DNS `192.168.10.98`, Suffix `campus.edu`.
- **`PC_EIGRP` / `PC_EIGRP_2` (`ipconfig /all`):** IPv4 `192.168.20.11` / `192.168.20.13`, Mask `255.255.255.128`, GW `192.168.20.1`, DHCP `192.168.20.1`, DNS `192.168.10.98`, Suffix `campus.edu`.
- **`PC_RIPv2` / `PC_RIPv2_2` (`ipconfig /all`):** IPv4 `192.168.30.12` / `192.168.30.13`, Mask `255.255.255.192`, GW `192.168.30.1`, DHCP `192.168.30.1`, DNS `192.168.10.98`, Suffix `campus.edu`.
- **`PC_RIPv1_2` (Static):** IPv4 `192.168.100.11`, Mask `255.255.255.0`, GW `192.168.100.1`, DNS `192.168.10.98`.

#### T2 — OSPF Hardening & Routing Table Verification

All three OSPF core routers (`R1_Edge` `1.1.1.1`, `R2_Core` `2.2.2.2`, `R3_Core` `3.3.3.3`) established `FULL` adjacencies using MD5 authentication (`Youngest key id is 1`):

```ios
R1_Edge#show ip ospf interface GigabitEthernet0/0
GigabitEthernet0/0 is up, line protocol is up
  Internet address is 172.16.0.1/30, Area 0
  Process ID 1, Router ID 1.1.1.1, Network Type BROADCAST, Cost: 1
...
  Adjacent with neighbor 2.2.2.2  (Designated Router)
  Message digest authentication enabled
    Youngest key id is 1

R1_Edge#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   FULL/DR         00:00:34    172.16.0.2      GigabitEthernet0/0
3.3.3.3           1   FULL/DR         00:00:34    172.16.0.9      GigabitEthernet0/1
```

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
| `PC_EIGRP_2` (`192.168.20.13`) | `PC_RIPv2_2` (`192.168.30.13`) | EIGRP → OSPF → RIPv2 | Sent=4, Received=4, Lost=0 (`0%` loss) |
| `PC_EIGRP_2` (`192.168.20.13`) | `PC_RIPv1_2` (`192.168.100.11`) | EIGRP → OSPF → RIPv1 | Sent=4, Received=4, Lost=0 (`0%` loss) |
| `PC_RIPv2_2` (`192.168.30.13`) | `PC_Admin_2` (`192.168.10.12`) | RIPv2 → OSPF (ROAS VLAN 10) | Sent=4, Received=4, Lost=0 (`0%` loss) |
| `PC_RIPv1_2` (`192.168.100.11`) | `PC_Student_2` (`192.168.10.77`) | RIPv1 → OSPF (ROAS VLAN 20) | Sent=4, Received=4, Lost=0 (`0%` loss) |
| `PC_Admin_2` (`192.168.10.12`) | `PC_EIGRP_2` (`192.168.20.13`) | OSPF → EIGRP | Sent=4, Received=4, Lost=0 (`0%` loss) |
| `PC_RIPv1_2` (`192.168.100.11`) | `PC_RIPv2_2` (`192.168.30.13`) | RIPv1 → OSPF → RIPv2 | Sent=4, Received=4, Lost=0 (`0%` loss) |

#### T4 — DNS & HTTP Service Verification (`PC_EIGRP_2`, `PC_RIPv2_2`, `PC_Student_2`, `PC_Admin_2`)

```text
PC_EIGRP_2> nslookup portal.campus.edu
Server: [192.168.10.98]
Address:  192.168.10.98

Non-authoritative answer:
Name:   portal.campus.edu
Address:   192.168.10.99

PC_EIGRP_2> nslookup admin.campus.edu
Server: [192.168.10.98]
Address:  192.168.10.98

Non-authoritative answer:
Name:   admin.campus.edu
Address:   192.168.10.99
```

- `PC_RIPv2_2` (`nslookup portal.campus.edu`): Resolved `portal.campus.edu` → `192.168.10.99` via `192.168.10.98`.
- `PC_Student_2` (`http://portal.campus.edu`) & `PC_Admin_2` (`http://admin.campus.edu`): Rendered `CSE314 Multi-Campus Enterprise Network - Live Server` (`349` bytes HTML).

#### T5 & T6 — PAT Overload (`8.8.8.8`) & Static NAT (`203.0.113.10`)

- **PAT Overload Pings to `8.8.8.8`:**
  - `PC_Admin_2` (`192.168.10.12`): Sent=4, Received=4, Lost=0 (`0%` loss)
  - `PC_Student_2` (`192.168.10.77`): Sent=4, Received=4, Lost=0 (`0%` loss)
  - `PC_EIGRP` (`192.168.20.11`) & `PC_EIGRP_2` (`192.168.20.13`): Sent=4, Received=4, Lost=0 (`0%` loss)
  - `PC_RIPv2` (`192.168.30.12`) & `PC_RIPv2_2` (`192.168.30.13`): Sent=4, Received=4, Lost=0 (`0%` loss)
  - `PC_RIPv1_2` (`192.168.100.11`): Sent=4, Received=4, Lost=0 (`0%` loss)
- **Static NAT from `Internet_PC` (`198.51.100.10`):**
  - `ping 203.0.113.10`: Sent=4, Received=4, Lost=0 (`0%` loss)
  - Web Browser `http://203.0.113.10`: Rendered `CSE314 Multi-Campus Enterprise Network - Live Server` (`349` bytes HTML)

```ios
R1_Edge#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 203.0.113.1:1024  192.168.10.12:9    8.8.8.8:9          8.8.8.8:1024
icmp 203.0.113.1:1028  192.168.20.11:1    8.8.8.8:1          8.8.8.8:1028
icmp 203.0.113.1:1032  192.168.30.12:1    8.8.8.8:1          8.8.8.8:1032
icmp 203.0.113.1:10    192.168.30.13:10   8.8.8.8:10         8.8.8.8:10
icmp 203.0.113.1:13    192.168.100.11:13  8.8.8.8:13         8.8.8.8:13
icmp 203.0.113.1:17    192.168.20.13:17   8.8.8.8:17         8.8.8.8:17
icmp 203.0.113.1:1     192.168.10.77:1    8.8.8.8:1          8.8.8.8:1
...
icmp 203.0.113.10:1    192.168.10.99:1    198.51.100.10:1    198.51.100.10:1
---  203.0.113.10      192.168.10.99      ---                ---
tcp 203.0.113.10:80    192.168.10.99:80   198.51.100.10:1025 198.51.100.10:1025

R1_Edge#show ip nat statistics
Total translations: 38 (1 static, 37 dynamic, 37 extended)
Outside Interfaces: GigabitEthernet0/2
Inside Interfaces: GigabitEthernet0/0 , GigabitEthernet0/1 , Serial0/0/0
Hits: 42  Misses: 37
Expired translations: 0
```

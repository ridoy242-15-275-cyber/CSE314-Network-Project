# VLSM Addressing & Interface Allocation Table

**Project:** Multi-Campus Enterprise Network with Multi-Protocol Redistribution & NAT  
**Course:** CSE314 — Computer Networks Lab  

---

## 1. Main Campus VLSM Breakdown (`192.168.10.0/24`)

To maximize address efficiency under `R2_Core`, the `192.168.10.0/24` block (256 addresses) is partitioned in descending order of host requirements using **Variable Length Subnet Masking (VLSM)**:

| Segment | Required Hosts | Allocated Prefix | Subnet Mask | Block Size | Usable Hosts | Network ID | First Usable IP | Last Usable IP | Broadcast IP | Default Gateway |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Admin LAN (VLAN 10)** | 50 | `/26` | `255.255.255.192` | 64 | 62 | `192.168.10.0` | `192.168.10.1` | `192.168.10.62` | `192.168.10.63` | `192.168.10.1` (`R2_Core Gi0/2.10`) |
| **Student LAN (VLAN 20)** | 25 | `/27` | `255.255.255.224` | 32 | 30 | `192.168.10.64` | `192.168.10.65` | `192.168.10.94` | `192.168.10.95` | `192.168.10.65` (`R2_Core Gi0/2.20`) |
| **Server Farm (VLAN 30)** | 10 | `/28` | `255.255.255.240` | 16 | 14 | `192.168.10.96` | `192.168.10.97` | `192.168.10.110` | `192.168.10.111` | `192.168.10.97` (`R2_Core Gi0/2.30`) |
| *Unallocated Expansion* | — | `/28` + `/25` | — | 144 | — | `192.168.10.112` | — | — | `192.168.10.255` | Reserved for future campus VLANs |

---

## 2. Complete Network & WAN Subnet Table

| Subnet / Link Name | Routing Domain | Network ID | CIDR | Subnet Mask | Usable Host Range | Broadcast IP | Default Gateway |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Main Campus — Admin LAN** | OSPF Area 0 | `192.168.10.0` | `/26` | `255.255.255.192` | `192.168.10.1` – `192.168.10.62` | `192.168.10.63` | `192.168.10.1` (`R2_Core`) |
| **Main Campus — Student LAN** | OSPF Area 0 | `192.168.10.64` | `/27` | `255.255.255.224` | `192.168.10.65` – `192.168.10.94` | `192.168.10.95` | `192.168.10.65` (`R2_Core`) |
| **Main Campus — Server Farm** | OSPF Area 0 | `192.168.10.96` | `/28` | `255.255.255.240` | `192.168.10.97` – `192.168.10.110` | `192.168.10.111` | `192.168.10.97` (`R2_Core`) |
| **Core Link 1 (`R1_Edge` ↔ `R2_Core`)** | OSPF Area 0 | `172.16.0.0` | `/30` | `255.255.255.252` | `172.16.0.1` – `172.16.0.2` | `172.16.0.3` | P2P WAN Link |
| **Core Link 2 (`R2_Core` ↔ `R3_Core`)** | OSPF Area 0 | `172.16.0.4` | `/30` | `255.255.255.252` | `172.16.0.5` – `172.16.0.6` | `172.16.0.7` | P2P WAN Link |
| **Core Link 3 (`R3_Core` ↔ `R1_Edge`)** | OSPF Area 0 | `172.16.0.8` | `/30` | `255.255.255.252` | `172.16.0.9` – `172.16.0.10` | `172.16.0.11` | P2P WAN Link |
| **Branch 1 WAN (`R1_Edge` ↔ `R4_EIGRP`)** | EIGRP AS 100 | `172.16.0.12` | `/30` | `255.255.255.252` | `172.16.0.13` – `172.16.0.14` | `172.16.0.15` | P2P WAN Link |
| **Branch 1 LAN (`R4_EIGRP`)** | EIGRP AS 100 | `192.168.20.0` | `/25` | `255.255.255.128` | `192.168.20.1` – `192.168.20.126` | `192.168.20.127` | `192.168.20.1` (`R4_EIGRP`) |
| **Branch 2 WAN (`R2_Core` ↔ `R5_RIPv2`)** | RIPv2 | `172.16.0.16` | `/30` | `255.255.255.252` | `172.16.0.17` – `172.16.0.18` | `172.16.0.19` | P2P WAN Link |
| **Branch 2 LAN (`R5_RIPv2`)** | RIPv2 | `192.168.30.0` | `/26` | `255.255.255.192` | `192.168.30.1` – `192.168.30.62` | `192.168.30.63` | `192.168.30.1` (`R5_RIPv2`) |
| **Branch 3 WAN (`R3_Core` ↔ `R6_RIPv1`)** | RIPv1 (Classful) | `192.168.101.0` | `/24` | `255.255.255.0` | `192.168.101.1` – `192.168.101.254` | `192.168.101.255` | P2P WAN Link |
| **Branch 3 LAN (`R6_RIPv1`)** | RIPv1 (Classful) | `192.168.100.0` | `/24` | `255.255.255.0` | `192.168.100.1` – `192.168.100.254` | `192.168.100.255` | `192.168.100.1` (`R6_RIPv1`) |
| **Edge-to-ISP Link (`R1_Edge` ↔ `ISP_Router`)** | Static / NAT | `203.0.113.0` | `/30` | `255.255.255.252` | `203.0.113.1` – `203.0.113.2` | `203.0.113.3` | P2P Public Link |
| **Public NAT Block (Static NAT)** | Static Route / NAT | `203.0.113.8` | `/29` | `255.255.255.248` | `203.0.113.9` – `203.0.113.14` | `203.0.113.15` | `203.0.113.1` (via `ISP_Router`) |
| **External Internet User LAN** | Static / ISP | `198.51.100.0` | `/24` | `255.255.255.0` | `198.51.100.1` – `198.51.100.254` | `198.51.100.255` | `198.51.100.1` (`ISP_Router`) |
| **Public DNS/Test Server Segment** | Static / ISP | `8.8.8.0` | `/24` | `255.255.255.0` | `8.8.8.1` – `8.8.8.254` | `8.8.8.255` | `8.8.8.1` (`ISP_Router`) |

---

## 3. Router Interface & End-Host IP Assignment Matrix

### 3.1 Router Interfaces

| Router | Interface | Connected To | IP Address | Subnet Mask | Role / Protocol |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`R1_Edge`** | `Gi0/0` | `R2_Core` (`Gi0/0`) | `172.16.0.1` | `255.255.255.252` | OSPF Area 0 (MD5 Auth), `ip nat inside` |
| **`R1_Edge`** | `Gi0/1` | `R3_Core` (`Gi0/0`) | `172.16.0.10` | `255.255.255.252` | OSPF Area 0 (MD5 Auth), `ip nat inside` |
| **`R1_Edge`** | `Gi0/2` | `ISP_Router` (`Gi0/0`) | `203.0.113.1` | `255.255.255.252` | Static Default, OSPF Passive, `ip nat outside`, PAT IP |
| **`R1_Edge`** | `Se0/0/0` | `R4_EIGRP` (`Se0/0/0`) | `172.16.0.13` | `255.255.255.252` | EIGRP AS 100 (DCE), OSPF Passive, `ip nat inside` |
| **`R2_Core`** | `Gi0/0` | `R1_Edge` (`Gi0/0`) | `172.16.0.2` | `255.255.255.252` | OSPF Area 0 (MD5 Auth) |
| **`R2_Core`** | `Gi0/1` | `R3_Core` (`Gi0/1`) | `172.16.0.5` | `255.255.255.252` | OSPF Area 0 (MD5 Auth) |
| **`R2_Core`** | `Gi0/2.10` | `SW_Main_Campus` (VLAN 10) | `192.168.10.1` | `255.255.255.192` | OSPF Area 0 (Passive), DHCP GW |
| **`R2_Core`** | `Gi0/2.20` | `SW_Main_Campus` (VLAN 20) | `192.168.10.65` | `255.255.255.224` | OSPF Area 0 (Passive), DHCP GW |
| **`R2_Core`** | `Gi0/2.30` | `SW_Main_Campus` (VLAN 30) | `192.168.10.97` | `255.255.255.240` | OSPF Area 0 (Passive), Server GW |
| **`R2_Core`** | `Se0/0/0` | `R5_RIPv2` (`Se0/0/0`) | `172.16.0.17` | `255.255.255.252` | RIPv2 (DCE), OSPF Passive |
| **`R3_Core`** | `Gi0/0` | `R1_Edge` (`Gi0/1`) | `172.16.0.9` | `255.255.255.252` | OSPF Area 0 (MD5 Auth) |
| **`R3_Core`** | `Gi0/1` | `R2_Core` (`Gi0/1`) | `172.16.0.6` | `255.255.255.252` | OSPF Area 0 (MD5 Auth) |
| **`R3_Core`** | `Se0/0/0` | `R6_RIPv1` (`Se0/0/0`) | `192.168.101.1` | `255.255.255.0` | RIPv1 (DCE), OSPF Passive |
| **`R4_EIGRP`** | `Se0/0/0` | `R1_Edge` (`Se0/0/0`) | `172.16.0.14` | `255.255.255.252` | EIGRP AS 100 |
| **`R4_EIGRP`** | `Gi0/0` | `SW_Branch1` | `192.168.20.1` | `255.255.255.128` | EIGRP AS 100 (Passive), Branch 1 DHCP GW |
| **`R5_RIPv2`** | `Se0/0/0` | `R2_Core` (`Se0/0/0`) | `172.16.0.18` | `255.255.255.252` | RIPv2 |
| **`R5_RIPv2`** | `Gi0/0` | `SW_Branch2` | `192.168.30.1` | `255.255.255.192` | RIPv2 (Passive), Branch 2 DHCP GW |
| **`R6_RIPv1`** | `Se0/0/0` | `R3_Core` (`Se0/0/0`) | `192.168.101.2` | `255.255.255.0` | RIPv1 |
| **`R6_RIPv1`** | `Gi0/0` | `SW_Branch3` | `192.168.100.1` | `255.255.255.0` | RIPv1 (Passive), LAN GW |
| **`ISP_Router`** | `Gi0/0` | `R1_Edge` (`Gi0/2`) | `203.0.113.2` | `255.255.255.252` | Public Edge Link |
| **`ISP_Router`** | `Gi0/1` | `SW_Internet` | `198.51.100.1` | `255.255.255.0` | External Internet User GW |
| **`ISP_Router`** | `Gi0/2` | `Public_Server` | `8.8.8.1` | `255.255.255.0` | Public Server GW |

### 3.2 End Devices & Servers

| Device | Location | Assignment | IP Address | Subnet Mask | Default Gateway | DNS Server | Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`PC_Admin_1`** | Main Campus (VLAN 10) | **DHCP** | `192.168.10.11` | `255.255.255.192` | `192.168.10.1` | `192.168.10.98` | `R2_Core` pool `ADMIN_LAN` (`.1`–`.10` excluded) |
| **`PC_Admin_2`** | Main Campus (VLAN 10) | **DHCP** | `192.168.10.12` | `255.255.255.192` | `192.168.10.1` | `192.168.10.98` | `R2_Core` pool `ADMIN_LAN` (`SW_Main_Campus Fa0/5`) |
| **`PC_Student_1`** | Main Campus (VLAN 20) | **DHCP** | `192.168.10.75` | `255.255.255.224` | `192.168.10.65` | `192.168.10.98` | `R2_Core` pool `STUDENT_LAN` (`.65`–`.74` excluded) |
| **`PC_Student_2`** | Main Campus (VLAN 20) | **DHCP** | `192.168.10.77` | `255.255.255.224` | `192.168.10.65` | `192.168.10.98` | `R2_Core` pool `STUDENT_LAN` (`SW_Main_Campus Fa0/6`) |
| **`DNS_Server`** | Server Farm (VLAN 30) | Static | `192.168.10.98` | `255.255.255.240` | `192.168.10.97` | `192.168.10.98` | `A` records: `www.campus.edu`, `portal.campus.edu`, `admin.campus.edu`, `dns.campus.edu` |
| **`Web_Server`** | Server Farm (VLAN 30) | Static | `192.168.10.99` | `255.255.255.240` | `192.168.10.97` | `192.168.10.98` | Static NAT Public IP: `203.0.113.10`; Live Server HTML |
| **`PC_EIGRP`** | Branch 1 (`R4_EIGRP`) | **DHCP** | `192.168.20.11` | `255.255.255.128` | `192.168.20.1` | `192.168.10.98` | `R4_EIGRP` pool `BRANCH1_EIGRP` (`.1`–`.10` excluded) |
| **`PC_EIGRP_2`** | Branch 1 (`R4_EIGRP`) | **DHCP** | `192.168.20.13` | `255.255.255.128` | `192.168.20.1` | `192.168.10.98` | `R4_EIGRP` pool `BRANCH1_EIGRP` (`SW_Branch1 Fa0/2`) |
| **`PC_RIPv2`** | Branch 2 (`R5_RIPv2`) | **DHCP** | `192.168.30.12` | `255.255.255.192` | `192.168.30.1` | `192.168.10.98` | `R5_RIPv2` pool `BRANCH2_RIPV2` (`.1`–`.10` excluded) |
| **`PC_RIPv2_2`** | Branch 2 (`R5_RIPv2`) | **DHCP** | `192.168.30.13` | `255.255.255.192` | `192.168.30.1` | `192.168.10.98` | `R5_RIPv2` pool `BRANCH2_RIPV2` (`SW_Branch2 Fa0/2`) |
| **`PC_RIPv1`** | Branch 3 (`R6_RIPv1`) | Static | `192.168.100.10` | `255.255.255.0` | `192.168.100.1` | `192.168.10.98` | Legacy RIPv1 client (`SW_Branch3 Fa0/1`) |
| **`PC_RIPv1_2`** | Branch 3 (`R6_RIPv1`) | Static | `192.168.100.11` | `255.255.255.0` | `192.168.100.1` | `192.168.10.98` | Legacy RIPv1 client (`SW_Branch3 Fa0/2`) |
| **`Internet_PC`** | ISP User LAN | Static | `198.51.100.10` | `255.255.255.0` | `198.51.100.1` | `8.8.8.8` | Reaches `Web_Server` at `http://203.0.113.10` |
| **`Public_Server`** | ISP Public Segment | Static | `8.8.8.8` | `255.255.255.0` | `8.8.8.1` | `8.8.8.8` | External ICMP/HTTP/DNS target |

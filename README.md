# CNC311 — Smart Home Network Simulation & Security

![Course](https://img.shields.io/badge/Course-CNC311%20Computer%20Networks-0284C7?style=flat-square)
![Simulator](https://img.shields.io/badge/Cisco%20Packet%20Tracer-9.0.0-1D4ED8?style=flat-square)
![VLANs](https://img.shields.io/badge/VLANs-3%20Active%20(%2F26)-059669?style=flat-square)
![Security](https://img.shields.io/badge/Security-WPA2--PSK%20%7C%20Extended%20ACLs%20%7C%20SNMPv2c-F59E0B?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-334155?style=flat-square)

A segmented, policy-controlled **Smart Home Network** built and verified in **Cisco Packet Tracer 9.0.0** for **CNC311 – Computer Networks**. The project transforms a flat, vulnerable residential LAN into a defense-in-depth architecture featuring IEEE 802.1Q VLAN segmentation, Router-on-a-Stick inter-VLAN routing, dedicated WPA2-PSK wireless access points, an authenticated IoT Server with automated security alerts, inbound Extended Named ACLs, and SNMPv2c infrastructure monitoring.

---

## Project Deliverables

| Deliverable | Description |
|---|---|
| [Smart_Home_Technical_Report.pdf](Smart_Home_Technical_Report.pdf) | **27-page** technical engineering report with full Cisco IOS commands, outputs, diagrams, and embedded screenshots |
| [Smart_Home_Technical_Report.docx](Smart_Home_Technical_Report.docx) | Editable Microsoft Word version of the technical report |
| [Smart_Home_Project_Presentation.pptx](Smart_Home_Project_Presentation.pptx) | **19-slide** widescreen dark-navy/cyan presentation for university discussion |
| [Packet_Tracer/CNC311_Smart_Home.pkt](Packet_Tracer/CNC311_Smart_Home.pkt) | Working Cisco Packet Tracer 9.0.0 simulation file |
| [Configuration_Reference/](Configuration_Reference/) | Verified `R1` & `SW1` configs plus full command/verification reference |
| [Screenshots/](Screenshots/) | 25 organized report screenshots (`Topology/`, `Configuration/`, `IoT/`, `Security/`, `Testing/`) + 36 step-by-step build screenshots (`Network_project/`) |

---

## Network Architecture

```mermaid
flowchart TB
    R1["R1 — Cisco 2911 Router\nG0/0.1 (Native): .1/26\nG0/0.2: .65/26 [ACL_IOT_IN]\nG0/0.3: .129/26 [ACL_CAMERAS_IN]\nDHCP • Extended ACLs • SNMPv2c"]
    SW1["SW1 — Catalyst 2960-24TT\nSVI Vlan1: 192.168.10.2/26\nSNMP RO: CNC311_RO"]

    R1 <-->|"802.1Q Trunk (Gig0/1 ↔ G0/0)\nAllowed VLANs: 1, 2, 3"| SW1

    subgraph V1 ["VLAN 1 — General Network (192.168.10.0/26)"]
        PC0["PC0 (Admin)\n192.168.10.10 • Fa0/1"]
        AP2["AP2 (WPA2-PSK)\nSmartHome_General • Fa0/2"]
        PH["Smartphone0\nDHCP .11"]
        AP2 -.->|"Wi-Fi"| PH
    end

    subgraph V2 ["VLAN 2 — IoT Devices (192.168.10.64/26)"]
        SRV["Server0 (IoT Central)\n192.168.10.66 • Fa0/10\nAuth + Alert Rules"]
        AP3["AP3 (WPA2-PSK)\nSmartHome_IoT • Fa0/11"]
        IOT["6 Wireless IoT Devices\n2× Light • Thermostat • Motion\nDoor • Siren (DHCP .73–.80)"]
        AP3 -.->|"Wi-Fi"| IOT
    end

    subgraph V3 ["VLAN 3 — Security Cameras (192.168.10.128/26)"]
        C1["IoT4 Webcam\n192.168.10.130 • GigE3\nFa0/20 (Static Only)"]
        C2["IoT5 Webcam\n192.168.10.131 • GigE3\nFa0/21 (Static Only)"]
    end

    SW1 --> V1
    SW1 --> V2
    SW1 --> V3
```

---

## Live Topology Screenshot

![Full Packet Tracer Topology](Screenshots/Topology/01_Full_Topology.png)

---

## IP Addressing & Subnetting (`192.168.10.0/24` → `/26`)

| VLAN | Name | Network ID | Subnet Mask | Gateway | Static Hosts | DHCP Pool | Wildcard |
|---|---|---|---|---|---|---|---|
| **1** | General Network | `192.168.10.0/26` | `255.255.255.192` | `192.168.10.1` | `SW1` (`.2`), `PC0` (`.10`) | `.11 – .62` | `0.0.0.63` |
| **2** | IoT Devices | `192.168.10.64/26` | `255.255.255.192` | `192.168.10.65` | `Server0` (`.66`) | `.71 – .126` | `0.0.0.63` |
| **3** | Security Cameras | `192.168.10.128/26` | `255.255.255.192` | `192.168.10.129` | `IoT4` (`.130`), `IoT5` (`.131`) | None (Static) | `0.0.0.63` |
| *—* | *Reserved (Future)* | `192.168.10.192/26` | `255.255.255.192` | *—* | *Guest VLAN 4* | *Reserved* | `0.0.0.63` |

---

## Key Features & Verified Results

- **Segmentation & Routing:** 3 active VLANs over a static IEEE 802.1Q trunk (`SW1 Gig0/1 ↔ R1 G0/0`), native VLAN 1 matched on both ends.
- **Wireless Security:** 2 dedicated `AP-PT` access points enforcing **WPA2-PSK (AES)** (`SmartHome_General` & `SmartHome_IoT`).
- **IoT Automation & Auth:** All **8/8 IoT devices** online on `Server0` (`192.168.10.66`) with `admin` authentication and live `Door_Alert` & `Motion_Alert` rules driving Siren `IoT7`.
- **Extended Named ACLs:** Inbound `ACL_IOT_IN` (`G0/0.2`) and `ACL_CAMERAS_IN` (`G0/0.3`) actively block unauthorized lateral traffic (**2,358+ verified live hits** on `R1#show access-lists`).
- **SNMPv2c Monitoring:** Custom community strings (`CNC311_RO` on `R1`/`SW1`, `CNC311_RW` on `R1` only) queried via `PC0` MIB Browser (`OID .1.3.6.1.2.1.1.5.0` → `R1` / `SW1`).
- **Troubleshooting Highlight:** Diagnosed and resolved off-subnet ping failure on `IoT4`/`IoT5` caused by per-interface Default Gateway storage on Packet Tracer multi-interface `Webcam` devices (`GigabitEthernet3` vs `Wireless0`).

| Security / Proof Preview | |
|---|---|
| ![ACL Hit Counters](Screenshots/Security/R1_access_lists.png) | ![Smartphone IoT Dashboard](Screenshots/IoT/05_Smartphone0_IoT_Monitor.png) |

---

## Packet Tracer Lab Credentials (Simulated)

| Service / Network | Identifier / SSID | Lab Key / Password |
|---|---|---|
| General Wi-Fi (`AP2`, VLAN 1) | `SmartHome_General` | `General@2026` |
| IoT Wi-Fi (`AP3`, VLAN 2) | `SmartHome_IoT` | `IoTSecure@2026` |
| IoT Server Portal (`192.168.10.66`) | `admin` | `SmartHome@2026` |
| SNMPv2c Read-Only (`R1` & `SW1`) | RO Community | `CNC311_RO` |
| SNMPv2c Read-Write (`R1` only) | RW Community | `CNC311_RW` |

> *These are simulated Cisco Packet Tracer lab values, not production credentials.*

---

## How to Open & Explore

1. Install **Cisco Packet Tracer 9.0.0**.
2. Open [Packet_Tracer/CNC311_Smart_Home.pkt](Packet_Tracer/CNC311_Smart_Home.pkt).
3. Click **Fast Forward Time (`>>`)** twice so STP converges.
4. Browse **PC0 → Desktop → MIB Browser** (`192.168.10.1` / `.2`, `CNC311_RO`, OID `.1.3.6.1.2.1.1.5.0`) or **Smartphone0 → Web Browser** (`http://192.168.10.66`).
5. Inspect `R1#show access-lists`, `SW1#show vlan brief`, and `SW1#show interfaces trunk`.

---

## Documented Packet Tracer 9.0.0 Limitations

- `AP-PT` supports one SSID per access point (no multi-SSID 802.1Q tagging).
- ACL `log` keyword is unsupported (verified via `show access-lists` match counters instead).
- `snmp-server location`, `snmp-server contact`, and `show snmp community` are unsupported; `show snmp` outputs blank (verified via `running-config` and MIB Browser GETs).
- End IoT devices do not run SNMP agents natively (monitored via `Server0`).

---

## Team Members — CNC311 – Computer Networks

| Name | Student ID |
|---|---|
| **Hossam Eldien Hassan** | `320240197` |
| **Ahmed Nada** | `320240172` |
| **Abanob Akram** | `320240203` |

## License

Released under the [MIT License](LICENSE).

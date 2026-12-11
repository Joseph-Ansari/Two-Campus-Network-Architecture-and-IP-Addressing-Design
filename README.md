# Ezitech College Campus Network

**Project tasks:** Task 2 — VLANs, trunks, Rapid PVST+ | Task 6 overall (Project 2 Task 3) — LACP EtherChannel between core switches  
**Tool:** Cisco Packet Tracer

## Overview

This project models the switching layer for Ezitech's main and satellite campuses. It separates user and service traffic into VLANs and uses a pair of core switches with access switches at each campus.

## Topology

```mermaid
flowchart LR
  subgraph Main_Campus[Main Campus]
    PC0 --> A1[ACCESS1]
    PC1 --> A1
    PC2 --> A2[ACCESS2]
    PC3 --> A2
  end

  subgraph Satellite_Campus[Satellite Campus]
    PC4 --> A3[ACCESS3]
    PC5 --> A3
    PC6 --> A4[ACCESS4]
    PC7 --> A4
  end

  A1 --> C1[CORE1]
  A2 --> C1
  C1 --- C2[CORE2]
  C2 --> A3
  C2 --> A4
```

### Devices and links

| Role | Packet Tracer model | Quantity |
|---|---|---:|
| Core switch | Cisco 3560-24PS | 2 |
| Access switch | Cisco 2960-24TT | 4 |
| Test endpoint | PC-PT | 8 |

The access switches connect to their campus core. CORE1 and CORE2 are interconnected. The access-switch uplinks are configured as 802.1Q trunks.

## VLAN plan

| VLAN ID | Name | Purpose |
|---:|---|---|
| 10 | ADMIN | Administration devices |
| 20 | STAFF | Staff devices |
| 30 | STUDENT | Student devices |
| 40 | EXAM | Examination systems |
| 50 | CCTV | CCTV devices |
| 60 | SERVERS | Server systems |

These are the VLAN IDs and names used in the current build. If the Task 1 VLAN matrix specifies different values, update this table and the switch configurations together before submission.

## Switching design

- All six switches have the VLAN definitions used in this project.
- Access-switch uplinks carry VLANs 10, 20, 30, 40, 50, and 60.
- Host-facing switch ports use access mode. Confirm each access-port VLAN matches the PC actually connected to that interface; Packet Tracer may assign a different port than expected.
- Rapid PVST+ is enabled on the switches.
- CORE1 is configured as the primary spanning-tree root for VLANs 10, 20, 30, 40, 50, and 60.
- CORE2 is configured as the secondary spanning-tree root for those VLANs.

## Addressing and verification

The same-VLAN connectivity check uses the student VLAN:

| PC | IPv4 address | Subnet mask | VLAN |
|---|---|---|---:|
| PC0 | `192.168.30.10` | `255.255.255.0` | 30 |
| PC2 | `192.168.30.12` | `255.255.255.0` | 30 |

The ping from PC0 to PC2 succeeded: **4 packets sent, 4 received, 0% loss**. The captured result is in `outputs/ping_same_vlan.txt`. Spanning-tree command output is in `outputs/spanning-tree.txt`.

Useful commands for reviewing the build in Packet Tracer:

```text
show vlan brief
show interfaces trunk
show spanning-tree
show running-config
```

## Repository contents

```text
topology.pkt
README.md
configs/
  core1.txt
  core2.txt
  access1.txt
  access2.txt
  access3.txt
  access4.txt
outputs/
  etherchannel_summary.txt
  spanning-tree.txt
  failover_ping.txt
  ping_same_vlan.txt
```

## Open the project

1. Install or open Cisco Packet Tracer.
2. Open `topology.pkt` to view the labeled topology.
3. Review the switch configurations in `configs/` and the captured verification output in `outputs/`.

## Task 6 (Project 2 Task 3) - LACP EtherChannel between cores

The single CORE1-CORE2 link (the campus-to-campus single point of failure) is replaced by two parallel Gigabit links, **Gi0/1 + Gi0/2 on each core**, bundled as **Port-channel1** with `channel-group 1 mode active` (LACP) on both ends.

| Item | Value |
|---|---|
| Members | Gi0/1, Gi0/2 on CORE1 and CORE2 |
| Protocol | LACP (IEEE 802.3ad), active/active |
| Mode | 802.1Q trunk, VLANs 10,20,30,40,50,60 |
| Load balance | `src-dst-mac` |

**Why this way:** both ends use identical speed/trunk/VLAN settings so the bundle forms; STP sees one logical link so no member port is blocked; LACP is standard and detects mismatches.

**Test:** `show etherchannel summary` shows `Po1(SU)` with `Gi0/1(P) Gi0/2(P)`; ping a satellite VLAN 30 host from PC0 (crosses the bundle); shut Gi0/1 on CORE1 and ping again - still succeeds, summary shows `Gi0/1(D)`; `no shutdown` and confirm both `(P)`. Evidence is in `outputs/`.

## Scope

This handover covers the Task 2 switching configuration. Inter-VLAN routing and DHCP relay are separate later project tasks.

## Submission checklist

- Keep this `README.md` in the repository root beside `topology.pkt`.
- Include the six switch configuration files and both output files.
- Confirm each `access*.txt` file reflects the final, physically connected PC ports.
- Make the GitHub repository public, then submit the repository URL in the internship portal.

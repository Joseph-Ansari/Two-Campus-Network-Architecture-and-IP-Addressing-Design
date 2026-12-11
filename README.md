# Ezitech College Campus Network

**Project tasks:** Task 2 — VLANs, trunks, Rapid PVST+ | Task 6 overall (Project 2 Task 3) — LACP EtherChannel between core switches  
**Tool:** Cisco Packet Tracer

## Overview

This project models the switching layer for Ezitech's main and satellite campuses. It separates user and service traffic into VLANs and uses a pair of core switches with access switches at each campus.

# Network Topology

```mermaid
flowchart LR
  %% ============================================================
  %% TOPOLOGY: Main Campus <-> CORE1/CORE2 EtherChannel <-> Satellite
  %% NOTE: This diagram contains intentional errors (see %% MISTAKE
  %%       comments) for a design-review / troubleshooting exercise.
  %% ============================================================

  subgraph MAIN["Main Campus"]
    direction TB
    PC0["PC0<br/>VLAN 10"]
    PC1["PC1<br/>VLAN 20"]
    PC2["PC2<br/>VLAN 10"]
    PC3["PC3<br/>VLAN 20"]
    A1["ACCESS1<br/>Fa0/23-24 trunk<br/>VLANs 10,20"]
    A2["ACCESS2<br/>Fa0/23-24 trunk<br/>VLANs 10,20"]

    PC0 --> A1
    PC1 --> A1
    PC2 --> A2
    PC3 --> A2
  end

  subgraph CORE["Core / Distribution"]
    direction LR
    C1["CORE1<br/>STP root (L2)<br/>Po1 = Gi0/1+Gi0/2"]
    C2["CORE2<br/>STP backup root<br/>Po1 = Gi0/1+Gi0/2"]
    C1 <-->|"Po1 EtherChannel<br/>LACP"| C2
  end

  subgraph SAT["Satellite Campus"]
    direction TB
    PC4["PC4<br/>VLAN 50"]
    PC5["PC5<br/>VLAN 30"]
    PC6["PC6<br/>VLAN 30"]
    PC7["PC7<br/>VLAN 50"]
    A3["ACCESS3<br/>Fa0/23-24 trunk<br/>VLANs 30,50"]
    A4["ACCESS4<br/>Fa0/23-24 trunk<br/>VLANs 10,20,30,40,50,60"]

    PC4 --> A3
    PC5 --> A3
    PC6 --> A4
    PC7 --> A4
  end

  A1 -->|"trunk"| C1
  A2 -->|"trunk"| C1
  C2 -->|"trunk"| A3
  C2 -->|"trunk"| A4

  %% ============================================================
  %% MISTAKE 1 - Po1 drawn as a single logical link.
  %%   In the real build Po1 = Gi0/1 + Gi0/2 (two physical members).
  %%   A single line hides the redundancy the failover test relies on.
  %% FIX: show both members (e.g. two parallel edges Gi0/1 and Gi0/2)
  %%      or annotate member links explicitly.
  %% ============================================================

  %% ============================================================
  %% MISTAKE 2 - VLANs on PC4/PC6 vs ACCESS port assignments.
  %%   PC6 is drawn on VLAN 30 at ACCESS4, but ACCESS4 Fa0/3 was
  %%   captured with NO VLAN config (default VLAN 1). PC6 has no
  %%   valid path in the as-built config.
  %% FIX: configure ACCESS4 Fa0/3 as access VLAN 30 (or move PC6).
  %% ============================================================

  %% ============================================================
  %% MISTAKE 3 - ACCESS1/ACCESS2 uplink to CORE1 only.
  %%   Both access switches home to CORE1 with no redundant link to
  %%   CORE2, so a CORE1 uplink failure isolates the Main Campus
  %%   despite the CORE1-CORE2 bundle.
  %% FIX: dual-home A1/A2 to both cores (or an access-layer stack/
  %%      EtherChannel to both cores).
  %% ============================================================

  %% ============================================================
  %% MISTAKE 4 - STP root placement not shown.
  %%   The diagram shows no root bridge; the real design has CORE1
  %%   as root for ALL VLANs incl. VLAN 1. Without it, VLAN 1 root
  %%   election drifted to CORE2 (the BLK artifact in spanning-tree.txt).
  %% FIX: set CORE1 `spanning-tree vlan 1-60 priority 24576` (and
  %%      CORE2 priority 28672), then re-capture.
  %% ============================================================

  %% ============================================================
  %% MISTAKE 5 - No VLAN legend / allowed-list mismatch.
  %%   A4 allows 10,20,30,40,50,60 but A1/A2/A3 allow fewer; the
  %%   diagram doesn't state allowed lists, so a trunk pruning
  %%   mismatch (e.g. VLAN 40 nowhere) is invisible.
  %% FIX: annotate allowed VLANs per trunk and confirm 40 has an
  %%      access port somewhere or is removed from A4's list.
  %% ============================================================

  classDef err fill:#ffe0e0,stroke:#c00,stroke-width:2px,color:#900;
  class PC6,A4 err;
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

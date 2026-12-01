# Two-Campus Logical Network Topology

## 1. Overview

The logical diagram below shows the six segmented network groups at each campus. The main campus has three floors, as stated in the project brief. Access switches connect endpoint groups to the campus switching/routing layer. The satellite campus has its own switching/routing layer and its own VLANs and IPv4 subnets.

The inter-campus connection is shown as a logical connection. The project brief identifies the existing inter-campus link as a single point of failure and calls for a redundant design overall. Physical link redundancy, EtherChannel, routing, and failover are not configured or tested in this documentation-only task.

## 2. Mermaid diagram

```mermaid
flowchart TB
    WAN((WAN / Internet))

    subgraph MAIN["MAIN CAMPUS - Three Floors"]
        direction TB
        MCORE["Main campus core / Layer 3 gateway"]
        subgraph FLOOR1["Floor 1"]
            MSTAFF["VLAN 10 - Staff\n10.20.3.0/26"]
            MEXAM["VLAN 13 - Examination\n10.20.3.128/27"]
        end
        subgraph FLOOR2["Floor 2"]
            MSTUD["VLAN 11 - Students\n10.20.0.0/23"]
            MLAB["VLAN 12 - Laboratories\n10.20.2.0/25"]
        end
        subgraph FLOOR3["Floor 3"]
            MCCTV["VLAN 14 - CCTV\n10.20.3.64/26"]
            MGUEST["VLAN 15 - Guest Wi-Fi\n10.20.2.128/25"]
        end
        MSTAFF --> MCORE
        MEXAM --> MCORE
        MSTUD --> MCORE
        MLAB --> MCORE
        MCCTV --> MCORE
        MGUEST --> MCORE
    end

    subgraph SAT["SATELLITE CAMPUS"]
        direction TB
        SCORE["Satellite campus core / Layer 3 gateway"]
        SSTAFF["VLAN 20 - Staff\n10.20.5.0/27"]
        SSTD["VLAN 21 - Students\n10.20.4.0/25"]
        SLAB["VLAN 22 - Laboratories\n10.20.4.128/26"]
        SEXAM["VLAN 23 - Examination\n10.20.5.64/28"]
        SCCTV["VLAN 24 - CCTV\n10.20.5.32/27"]
        SGUEST["VLAN 25 - Guest Wi-Fi\n10.20.4.192/26"]
        SSTAFF --> SCORE
        SSTD --> SCORE
        SLAB --> SCORE
        SEXAM --> SCORE
        SCCTV --> SCORE
        SGUEST --> SCORE
    end

    WAN --- MCORE
    MCORE <-->|"Inter-campus routed connectivity\nRedundant paths are a later implementation objective"| SCORE
```

## 3. VLAN placement

| Campus | VLAN range | Groups |
|---|---|---|
| Main | 10–15 | Staff, students, laboratories, examination, CCTV, guest Wi-Fi |
| Satellite | 20–25 | Staff, students, laboratories, examination, CCTV, guest Wi-Fi |

Each campus uses separate VLAN IDs and IP subnets. This avoids extending the same Layer 2 broadcast domain across the inter-campus link.

## 4. Implementation notes

- Configure each VLAN on the appropriate access switches.
- Configure access ports for the endpoint group connected to each port.
- Carry only required VLANs over 802.1Q trunks.
- Configure a default gateway for each VLAN on the Layer 3 gateway device.
- Apply ACLs/firewall rules to restrict guest, student, examination, and CCTV traffic.
- Plan and test redundant inter-campus paths in the later implementation stage.
- Use a documented IP/DHCP reservation plan to avoid duplicate addressing.

This is a logical documentation diagram, not a physical rack layout or a verified Packet Tracer topology.

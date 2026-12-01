# Two-Campus Network Topology

## 1. Overview

This document describes the proposed logical topology for an educational institution operating across a Main Campus and a Satellite Campus.

The design includes:

- Two core switches at each campus.
- A supported logical stack or virtual-chassis arrangement at each campus.
- Distributed access switching.
- Redundant routed inter-campus links.
- Dedicated point-to-point transit subnets.
- OSPF dynamic routing.
- VLAN-based network segmentation.
- Inter-VLAN access control.

The topology is a logical proposal. Actual implementation depends on hardware capabilities, physical cabling, provider availability, and the institution's requirements.

## 2. Logical Topology Diagram

```mermaid
flowchart TB
    subgraph MAIN["MAIN CAMPUS"]
        direction TB

        subgraph MCORE["Main Campus Core Layer"]
            MC1["Core Switch 1"]
            MC2["Core Switch 2"]
            MC1 ---|"Supported stack / virtual chassis"| MC2
        end

        subgraph MF1["Floor 1"]
            F1A["Access Switch 1A"]
            F1B["Access Switch 1B"]
        end

        subgraph MF2["Floor 2"]
            F2A["Access Switch 2A"]
            F2B["Access Switch 2B"]
        end

        subgraph MF3["Floor 3"]
            F3A["Access Switch 3A"]
            F3B["Access Switch 3B"]
        end

        MC1 --- F1A
        MC2 --- F1A
        MC1 --- F1B
        MC2 --- F1B

        MC1 --- F2A
        MC2 --- F2A
        MC1 --- F2B
        MC2 --- F2B

        MC1 --- F3A
        MC2 --- F3A
        MC1 --- F3B
        MC2 --- F3B

        MEA["Main WAN Edge Router A"]
        MEB["Main WAN Edge Router B"]

        MC1 --- MEA
        MC2 --- MEB
    end

    subgraph SAT["SATELLITE CAMPUS"]
        direction TB

        subgraph SCORE["Satellite Campus Core Layer"]
            SC1["Core Switch 1"]
            SC2["Core Switch 2"]
            SC1 ---|"Supported stack / virtual chassis"| SC2
        end

        SA1["Satellite Access Switch 1"]
        SA2["Satellite Access Switch 2"]

        SC1 --- SA1
        SC2 --- SA1
        SC1 --- SA2
        SC2 --- SA2

        SEA["Satellite WAN Edge Router A"]
        SEB["Satellite WAN Edge Router B"]

        SC1 --- SEA
        SC2 --- SEB
    end

    MEA ==|"WAN Link A: 10.20.16.0/30"| SEA
    MEB ==|"WAN Link B: 10.20.16.4/30"| SEB
```

**Diagram interpretation:**

- Each campus has two core switches operating as one supported logical switching system.
- Access switches connect to separate physical core members.
- Each campus has two WAN edge routers.
- Two separate routed links connect the campus edge routers.
- The links use dedicated point-to-point transit subnets.

The drawing represents logical connectivity, not exact physical cable routes or switch port assignments.

## 3. Main Campus Design

The Main Campus is represented as a three-floor building.

### 3.1 Core Layer

The Main Campus core layer contains two switches.

The proposed implementation uses a supported stack or virtual-chassis arrangement so the two physical switches can operate as one logical switching system.

This allows supported cross-stack link aggregation and provides resilience against the failure of an individual stack member.

The selected hardware must explicitly support the required architecture.

### 3.2 Access Layer

Each floor contains two proposed access switches.

These switches connect endpoint devices such as:

- Desktop computers.
- Student devices.
- Laboratory computers.
- Wireless access points.
- Printers.
- CCTV cameras.
- Other approved network devices.

Access switches should use redundant uplinks to separate members of the logical core system where the selected equipment supports this configuration.

Critical endpoints should have redundant network connections where practical.

A dual-uplink access switch does not eliminate every failure point. An individual single-homed endpoint can still lose connectivity if its access switch or endpoint interface fails.

### 3.3 Main Campus VLAN Assignments

| VLAN ID | VLAN Name | Network |
|---:|---|---|
| 10 | MAIN-STAFF | `10.20.4.0/25` |
| 11 | MAIN-STUDENTS | `10.20.0.0/23` |
| 12 | MAIN-LABS | `10.20.2.0/24` |
| 13 | MAIN-EXAM | `10.20.5.0/26` |
| 14 | MAIN-CCTV | `10.20.4.128/25` |
| 15 | MAIN-GUEST | `10.20.3.0/24` |

VLANs are assigned according to network function rather than physical floor. This allows the same logical network category to exist across multiple floors.

## 4. Satellite Campus Design

The Satellite Campus has a separate core and access switching arrangement.

The proposed design contains:

- Two core switches operating as a supported logical stack or virtual chassis.
- Two access switches.
- Two WAN edge routers.
- Redundant uplinks from access switching to the core layer.

### 4.1 Satellite Campus VLAN Assignments

| VLAN ID | VLAN Name | Network |
|---:|---|---|
| 20 | SAT-STAFF | `10.20.10.0/26` |
| 21 | SAT-STUDENTS | `10.20.8.0/24` |
| 22 | SAT-LABS | `10.20.9.0/25` |
| 23 | SAT-EXAM | `10.20.10.128/27` |
| 24 | SAT-CCTV | `10.20.10.64/26` |
| 25 | SAT-GUEST | `10.20.9.128/25` |

The Satellite Campus maintains a separate address aggregate from the Main Campus.

## 5. WAN Connectivity and Transit Addressing

Two routed point-to-point links are proposed between the campuses.

| Link | Network | Main Campus | Satellite Campus |
|---|---|---|---|
| WAN A | `10.20.16.0/30` | `10.20.16.1` | `10.20.16.2` |
| WAN B | `10.20.16.4/30` | `10.20.16.5` | `10.20.16.6` |

Each /30 network provides two usable addresses.

The transit networks are routed infrastructure links. They are not user VLANs and should not be bridged as Layer 2 campus VLANs.

### 5.1 Physical Path Diversity

The two links should use independent physical routes wherever possible.

A genuine redundant design should consider:

- Separate cable routes.
- Separate ducts or conduits.
- Independent provider infrastructure where available.
- Different upstream equipment where practical.
- Separate power and equipment failure domains where feasible.

Two logical links carried through the same physical cable or conduit do not provide meaningful physical path redundancy.

## 6. Routing Architecture

### 6.1 Inter-VLAN Routing

Layer 3 switching is the preferred inter-VLAN routing approach.

The core switching system provides switched virtual interfaces (SVIs) for the required campus VLANs.

Each SVI acts as the Layer 3 gateway for its associated subnet.

The first usable address in each user subnet is reserved as the logical gateway address.

Where the two core switches operate as one logical stack, the gateway SVI can be configured on that logical system.

If independent core switches are used instead, a supported first-hop redundancy protocol such as HSRP or VRRP should be considered. Physical interface addresses and virtual gateway addresses must then be allocated separately.

### 6.2 Inter-Campus Routing

OSPF is proposed as the dynamic routing protocol between the Main Campus and Satellite Campus edge routers.

The design should:

1. Establish OSPF neighbor relationships over both routed WAN links.
2. Advertise the Main Campus and Satellite Campus address aggregates.
3. Advertise only the required internal routes.
4. Apply route filtering and authentication as supported by the selected platform.
5. Configure interface costs to determine the preferred path.
6. Verify route reconvergence after a link failure.

The network administrator can choose either:

- A preferred primary path with the second path available as a backup; or
- Equal-cost multipath routing if both paths and the equipment support the intended load-sharing behavior.

The selected approach must be documented and tested.

## 7. Switching Design and Redundancy

### 7.1 Core Switching

The proposed core uses two switches in a supported logical stack or virtual chassis.

This is different from connecting two unrelated independent switches and assuming they behave as one device.

The selected platform must support the required stacking or virtual-chassis functionality.

### 7.2 Link Aggregation

LACP may be used for supported aggregated access uplinks.

If links terminate on different physical core switches, the core system must support cross-stack or multi-chassis link aggregation.

Ordinary EtherChannel cannot simply bundle links to two independent switches that do not share a supported logical or multi-chassis control mechanism.

### 7.3 Spanning Tree

Where Layer 2 redundant paths exist, an appropriate Spanning Tree Protocol design should be configured.

The network administrator should:

- Select and document the intended root bridge.
- Configure the intended secondary root.
- Enable appropriate edge-port protections.
- Prevent accidental Layer 2 loops.
- Verify failover behavior.

The exact STP mode and settings depend on the selected switch platform.

## 8. Security Design

VLAN segmentation creates separate broadcast domains, but it does not automatically prevent unauthorized inter-VLAN communication.

Access should be controlled using Layer 3 ACLs or firewall policies.

| Network | Recommended Security Control |
|---|---|
| Staff | Permit approved institutional services |
| Students | Restrict access to staff and management networks |
| Laboratories | Allow approved academic services |
| Examination | Permit only authorized examination services |
| CCTV | Restrict traffic to authorized monitoring and management systems |
| Guest Wi-Fi | Internet-only access with isolation from internal networks |
| Network management | Permit access only from authorized administrative systems |

Additional security controls:

- Use SSH for network device administration.
- Disable unused switch ports.
- Apply secure administrative credentials.
- Use management access restrictions.
- Enable appropriate logging and monitoring.
- Review ACLs and firewall policies regularly.
- Use port security or equivalent access-layer controls where appropriate.

## 9. Failure Scenarios and Expected Behavior

| Failure Scenario | Expected Design Behavior | Remaining Risk |
|---|---|---|
| One Main Campus core stack member fails | Surviving member maintains supported logical switching functions | Stack architecture and shared dependencies |
| One Satellite Campus core stack member fails | Surviving member maintains supported logical switching functions | Stack architecture and shared dependencies |
| One access uplink fails | Traffic can use the remaining supported uplink | Endpoint and access-switch limitations |
| WAN Link A fails | OSPF reconverges using Link B | Link B must be operational and independent |
| WAN Link B fails | OSPF reconverges using Link A | Link A must be operational and independent |
| One WAN edge router fails | The alternate path may remain available through the other edge router | Campus core and routing configuration |
| One access switch fails | Devices connected to the surviving access switch remain operational | Devices connected only to the failed switch lose connectivity |
| Entire core stack fails | Campus loses its core switching function | Requires a broader disaster-recovery design |

The expected behavior must be verified on the selected hardware. It should not be treated as a guaranteed result until tested.

## 10. Implementation and Validation Checklist

### Addressing

- [ ] Verify the actual endpoint inventory.
- [ ] Confirm the 20% growth allowance is appropriate.
- [ ] Validate subnet boundaries and address capacity.
- [ ] Reserve gateway and infrastructure addresses.
- [ ] Document the WAN transit addresses.
- [ ] Confirm there are no overlapping networks.

### VLANs and Switching

- [ ] Create the required VLANs.
- [ ] Assign endpoint ports to the correct VLANs.
- [ ] Configure required 802.1Q trunks.
- [ ] Restrict allowed VLANs on trunks.
- [ ] Configure supported core stacking or virtual chassis.
- [ ] Configure LACP where supported.
- [ ] Configure and verify STP protections.

### Routing and Security

- [ ] Configure the Layer 3 gateway interfaces.
- [ ] Configure OSPF on the routed WAN links.
- [ ] Verify OSPF neighbor relationships.
- [ ] Verify campus route advertisements.
- [ ] Configure inter-VLAN ACLs or firewall rules.
- [ ] Verify guest network isolation.
- [ ] Verify management access restrictions.

### Resilience

- [ ] Test WAN Link A failure.
- [ ] Test WAN Link B failure.
- [ ] Test core stack member failure.
- [ ] Test access uplink failure.
- [ ] Verify routing reconvergence.
- [ ] Verify restoration after failures.

### Documentation

- [ ] Record device names and interface assignments.
- [ ] Record physical cable routes.
- [ ] Record WAN provider and service details.
- [ ] Record configuration backups.
- [ ] Document actual test results.

## 11. Design Limitations

This diagram is a logical architecture proposal.

It does not claim that:

- Specific switch or router models have been selected.
- The physical campus cable routes have been surveyed.
- Two independent WAN providers are available.
- The proposed stack technology has been purchased or configured.
- OSPF or VLANs have been deployed.
- Failover tests have been performed.

Final implementation must be based on actual hardware compatibility, physical infrastructure, service availability, and operational requirements.

## 12. Conclusion

The proposed topology provides a structured network architecture for two campuses.

It combines VLAN segmentation, VLSM addressing, redundant core switching, routed inter-campus connectivity, and dynamic routing.

The design also identifies remaining failure points and explains the conditions required for genuine redundancy.

The topology should be treated as a starting point for detailed engineering, lab validation, and eventual deployment.

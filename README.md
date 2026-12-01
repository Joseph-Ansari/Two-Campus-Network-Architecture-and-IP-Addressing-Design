# Two-Campus Network Architecture and IP Addressing Design

## 1. Project Overview

This project presents a proposed IPv4 addressing, VLAN segmentation, and network architecture design for an educational institution operating across two campuses.

The design uses Variable Length Subnet Masking (VLSM) to allocate address space according to network requirements and Virtual Local Area Networks (VLANs) to separate different categories of users and devices.

The proposed architecture includes:

- Separate IP address allocations for the Main and Satellite Campuses.
- VLSM subnetting with endpoint growth and capacity headroom.
- VLAN segmentation for staff, students, laboratories, examinations, CCTV, and guest Wi-Fi.
- A complete subnet allocation table with CIDR notation, subnet masks, usable host ranges, and VLAN IDs.
- A VLAN matrix describing network purpose and associated subnets.
- Redundant core switching at both campuses.
- Two proposed routed inter-campus connections.
- OSPF-based routing and link-failure considerations.
- DHCP, infrastructure addressing, and inter-VLAN security recommendations.
- Step-by-step VLSM calculations and a logical network topology.

This is a logical design proposal. Actual deployment requires a verified device inventory, physical site survey, equipment selection, and configuration testing.

## 2. Design Objectives

The main objectives are:

1. Divide the network into manageable logical segments.
2. Allocate sufficient IPv4 address space to each network.
3. Maintain separate address ranges for the two campuses.
4. Reduce unnecessary broadcast-domain size through VLAN segmentation.
5. Provide a scalable switching and routing architecture.
6. Reduce dependence on a single inter-campus connection.
7. Restrict communication between sensitive network segments.
8. Document assumptions and implementation requirements.

## 3. Addressing Strategy

The overall private IPv4 address block is `10.20.0.0/16`.

Two non-overlapping campus address aggregates are reserved within it.

| Allocation | Network | Address Range | Purpose |
|---|---|---|---|
| Overall private block | `10.20.0.0/16` | `10.20.0.0 - 10.20.255.255` | Overall addressing space |
| Main Campus | `10.20.0.0/21` | `10.20.0.0 - 10.20.7.255` | Main Campus user and device networks |
| Satellite Campus | `10.20.8.0/22` | `10.20.8.0 - 10.20.11.255` | Satellite Campus user and device networks |
| WAN transit allocation | `10.20.16.0/24` | `10.20.16.0 - 10.20.16.255` | Routed infrastructure links |

The campus aggregates are separate from the WAN transit allocation.

### 3.1 Subnet Sizing Policy

The design uses two capacity rules:

- A 20% growth allowance is added to each estimated endpoint count.
- The selected subnet should use no more than 80% of its usable host capacity for the projected endpoints and the initial gateway reservation.

This provides more flexibility than selecting the smallest possible subnet for every network.

**Calculation:**

`Projected Endpoints = CEILING(Estimated Endpoints × 1.20)`

`Required Addresses = Projected Endpoints + Gateway Reservation`

`Target Usable Capacity = Required Addresses ÷ 0.80`

The selected subnet must have enough usable addresses to meet this target.

The 80% utilization target is a planning policy, not an IPv4 protocol requirement.

## 4. VLSM Subnet Allocation Table

The endpoint figures are planning estimates, not verified campus inventory data.

The first usable address of each subnet is initially reserved as its virtual default gateway address. Where a gateway redundancy protocol is used, physical gateway interface addresses must also be reserved separately.

| Campus | Network Purpose | VLAN ID | Network / CIDR | Subnet Mask | Usable Host Range | Broadcast Address | Projected Endpoints |
|---|---|---:|---|---|---|---|---:|
| Main | Students | 11 | `10.20.0.0/23` | `255.255.254.0` | `10.20.0.1 - 10.20.1.254` | `10.20.1.255` | 360 |
| Main | Laboratories | 12 | `10.20.2.0/24` | `255.255.255.0` | `10.20.2.1 - 10.20.2.254` | `10.20.2.255` | 144 |
| Main | Guest Wi-Fi | 15 | `10.20.3.0/24` | `255.255.255.0` | `10.20.3.1 - 10.20.3.254` | `10.20.3.255` | 120 |
| Main | Staff | 10 | `10.20.4.0/25` | `255.255.255.128` | `10.20.4.1 - 10.20.4.126` | `10.20.4.127` | 72 |
| Main | CCTV | 14 | `10.20.4.128/25` | `255.255.255.128` | `10.20.4.129 - 10.20.4.254` | `10.20.4.255` | 60 |
| Main | Examination | 13 | `10.20.5.0/26` | `255.255.255.192` | `10.20.5.1 - 10.20.5.62` | `10.20.5.63` | 24 |
| Satellite | Students | 21 | `10.20.8.0/24` | `255.255.255.0` | `10.20.8.1 - 10.20.8.254` | `10.20.8.255` | 120 |
| Satellite | Laboratories | 22 | `10.20.9.0/25` | `255.255.255.128` | `10.20.9.1 - 10.20.9.126` | `10.20.9.127` | 48 |
| Satellite | Guest Wi-Fi | 25 | `10.20.9.128/25` | `255.255.255.128` | `10.20.9.129 - 10.20.9.254` | `10.20.9.255` | 48 |
| Satellite | Staff | 20 | `10.20.10.0/26` | `255.255.255.192` | `10.20.10.1 - 10.20.10.62` | `10.20.10.63` | 24 |
| Satellite | CCTV | 24 | `10.20.10.64/26` | `255.255.255.192` | `10.20.10.65 - 10.20.10.126` | `10.20.10.127` | 24 |
| Satellite | Examination | 23 | `10.20.10.128/27` | `255.255.255.224` | `10.20.10.129 - 10.20.10.158` | `10.20.10.159` | 12 |

**Important:** Projected endpoint counts already include the 20% growth allowance. They are not the original endpoint estimates.

## 5. VLAN Matrix

The following table identifies each VLAN, its purpose, and its associated IPv4 subnet.

| Campus | VLAN ID | VLAN Name | Purpose | Associated Subnet |
|---|---:|---|---|---|
| Main | 10 | MAIN-STAFF | Administrative and academic staff devices | `10.20.4.0/25` |
| Main | 11 | MAIN-STUDENTS | Student devices | `10.20.0.0/23` |
| Main | 12 | MAIN-LABS | Computer laboratory devices | `10.20.2.0/24` |
| Main | 13 | MAIN-EXAM | Examination systems and devices | `10.20.5.0/26` |
| Main | 14 | MAIN-CCTV | Surveillance cameras and related devices | `10.20.4.128/25` |
| Main | 15 | MAIN-GUEST | Guest wireless access | `10.20.3.0/24` |
| Satellite | 20 | SAT-STAFF | Administrative and academic staff devices | `10.20.10.0/26` |
| Satellite | 21 | SAT-STUDENTS | Student devices | `10.20.8.0/24` |
| Satellite | 22 | SAT-LABS | Computer laboratory devices | `10.20.9.0/25` |
| Satellite | 23 | SAT-EXAM | Examination systems and devices | `10.20.10.128/27` |
| Satellite | 24 | SAT-CCTV | Surveillance cameras and related devices | `10.20.10.64/26` |
| Satellite | 25 | SAT-GUEST | Guest wireless access | `10.20.9.128/25` |

VLAN IDs are grouped into separate ranges for easier campus identification and administration.

VLAN membership should be determined by device or user function rather than physical floor alone.

## 6. WAN Transit Addressing

The inter-campus connections use dedicated routed point-to-point networks.

These transit networks are not user VLANs and are not included in the campus endpoint subnet table.

| Link | Network / CIDR | Subnet Mask | Main Campus Address | Satellite Campus Address | Broadcast |
|---|---|---|---|---|---|
| WAN Link A | `10.20.16.0/30` | `255.255.255.252` | `10.20.16.1` | `10.20.16.2` | `10.20.16.3` |
| WAN Link B | `10.20.16.4/30` | `255.255.255.252` | `10.20.16.5` | `10.20.16.6` | `10.20.16.7` |

Each /30 provides two usable addresses, one for each end of a routed point-to-point connection.

The two links should use physically diverse paths and independent failure domains wherever possible.

## 7. Switching and Routing Architecture

### 7.1 Core Layer

Each campus is proposed to have two core switches operating as one logical stack or supported virtual chassis.

This design allows compatible access switches to connect to different physical members of the same logical core system.

The implementation must use equipment that explicitly supports the selected stacking or virtual-chassis technology.

### 7.2 Access Layer

The Main Campus has access switching distributed across its three floors.

The Satellite Campus has its own access switching layer.

Recommended practices include:

- Use access ports for end devices.
- Use 802.1Q trunks for VLAN transport.
- Restrict trunk links to the VLANs actually required.
- Use LACP for supported aggregated uplinks.
- Use redundant uplinks to different members of the logical core stack where supported.
- Apply STP protections and configure the intended root bridge behavior.
- Disable unused ports and document port assignments.

A single-homed endpoint or a single access switch can still be a failure point. Critical systems should use redundant connections or additional access-layer resilience where supported and justified.

### 7.3 Inter-VLAN Routing

Layer 3 switching is the preferred inter-VLAN routing method for this campus design.

The core switches can provide SVIs for the campus VLANs, subject to the selected platform and redundancy architecture.

The logical gateway address for each subnet is initially assigned as the first usable IP address.

Where the core switches operate as one logical stack, a single logical SVI gateway can be used. If independent switches provide gateway redundancy instead, an appropriate first-hop redundancy protocol such as HSRP or VRRP must be configured, with additional physical interface addresses reserved.

### 7.4 Inter-Campus Routing

OSPF is proposed as the dynamic routing protocol between the campus edge routers.

- Both WAN links participate in the routing design.
- OSPF advertises the campus aggregates and required internal routes.
- Link failure causes routing to reconverge using the surviving path.
- OSPF metrics should be selected deliberately to control primary and backup behavior.
- Equal-cost paths may be used only if the design and equipment support the intended load-sharing behavior.

The exact OSPF area structure, authentication, timers, and route filtering must be determined during implementation.

## 8. DHCP and Address Management

A centralized or distributed DHCP service may be used, depending on the institution's infrastructure.

Recommended practices:

1. Reserve gateway addresses outside the DHCP pool.
2. Reserve static infrastructure addresses in a documented range.
3. Use DHCP reservations for devices that require stable addresses but should remain centrally managed.
4. Use DHCP relay on Layer 3 interfaces where the DHCP server is in another subnet.
5. Keep guest DHCP scopes separate from internal network scopes.
6. Monitor scope utilization and lease consumption.
7. Document exclusions, reservations, and lease durations.

Infrastructure addressing should cover:

- Core and access switch management interfaces.
- Wireless access points and controllers.
- Servers and network services.
- Printers.
- Firewalls and WAN equipment.
- CCTV management and recording systems.
- Monitoring and management systems.

A final address register should be created after the actual device inventory is available.

## 9. Inter-VLAN Security Policy

VLAN separation alone does not enforce security. Traffic between VLANs must be controlled through ACLs or firewall policies.

| Source | Destination | Recommended Policy |
|---|---|---|
| Staff | Approved internal services | Allow required services |
| Staff | Student networks | Restrict by default |
| Students | Internet | Allow |
| Students | Staff and management networks | Deny by default |
| Laboratories | Approved academic services | Allow required services |
| Laboratories | Management networks | Restrict |
| Examination | Approved examination servers | Allow required services only |
| Examination | General Internet | Restrict according to examination requirements |
| CCTV | Authorized monitoring systems | Allow required traffic only |
| CCTV | Student and guest networks | Deny |
| Guest Wi-Fi | Internet | Allow |
| Guest Wi-Fi | Internal campus networks | Deny |

These are proposed policy intentions, not configured ACLs. Production rules must identify actual source and destination addresses, protocols, ports, and required exceptions.

## 10. Redundancy and Failure Considerations

The design aims to reduce single points of failure in the core and inter-campus connectivity.

| Component | Proposed Resilience | Remaining Consideration |
|---|---|---|
| Main Campus core | Two switches in a supported logical stack or virtual chassis | Stack control plane, power, and hardware failure behavior |
| Satellite Campus core | Two switches in a supported logical stack or virtual chassis | Stack control plane, power, and hardware failure behavior |
| Main access uplinks | Redundant uplinks to separate stack members where supported | Access switch and endpoint failures |
| Satellite access uplinks | Redundant uplinks to separate stack members where supported | Access switch and endpoint failures |
| Inter-campus WAN | Two routed point-to-point links | Physical route and provider diversity |
| Inter-VLAN gateway | Logical SVI gateway on the core stack | Core stack and power-domain failure |
| Internet edge | Redundant firewall or edge equipment recommended | ISP and upstream provider dependencies |

Two links do not provide true path diversity if they share the same duct, cable route, provider equipment, or other common failure point.

The physical design should document the actual path and failure-domain independence of each link.

## 11. Validation and Testing Plan

The design should be validated in a simulator or controlled lab before production deployment.

| Test | Expected Result |
|---|---|
| Verify subnet boundaries | Every network, usable range, and broadcast address is correct |
| Check for overlapping subnets | No overlap between allocated networks |
| Verify VLAN configuration | VLAN IDs and names match the VLAN matrix |
| Test access port membership | Endpoints receive the intended VLAN |
| Test trunk configuration | Only required VLANs are carried |
| Test DHCP allocation | Clients receive correct IP, mask, gateway, and DNS settings |
| Test same-VLAN communication | Permitted devices communicate successfully |
| Test inter-VLAN routing | Approved traffic routes successfully |
| Test ACL enforcement | Unauthorized traffic is blocked |
| Test WAN Link A failure | Inter-campus traffic uses Link B |
| Test WAN Link B failure | Inter-campus traffic uses Link A |
| Test core member failure | Network remains operational according to the supported stack design |
| Test recovery | Routing and switching return to the intended state after restoration |

Testing must record actual results, not simply mark unperformed tests as successful.

## 12. Assumptions and Limitations

1. The overall private address block is `10.20.0.0/16`.
2. The Main Campus uses `10.20.0.0/21`.
3. The Satellite Campus uses `10.20.8.0/22`.
4. The WAN transit allocation is `10.20.16.0/24`.
5. Endpoint counts are illustrative planning estimates.
6. A 20% endpoint growth allowance is included.
7. The selected subnet capacity is intended to keep projected utilization at or below 80%.
8. One usable address per user subnet is initially reserved for the logical default gateway.
9. Additional physical gateway and infrastructure addresses must be reserved after equipment selection.
10. Redundant core switching requires compatible stacking or virtual-chassis hardware.
11. The two WAN paths must be physically diverse to provide meaningful path redundancy.
12. OSPF is proposed, but its final configuration depends on the selected routers and network requirements.
13. No physical survey, hardware inventory, or live deployment is claimed.

## 13. Repository Structure

```text
two-campus-network-design/
│
├── README.md
├── calculations.md
│
└── docs/
    └── topology.md
```

## 14. Conclusion

This design provides a structured foundation for a scalable two-campus network.

VLSM allocates address space according to estimated network requirements, while VLAN segmentation separates different user and device categories. The proposed core architecture and routed inter-campus links introduce redundancy at important points in the network.

The addressing plan includes both endpoint growth and additional subnet capacity headroom. Routing, DHCP, access control, and validation recommendations provide a practical starting point for implementation.

Final deployment should follow a verified device inventory, physical path survey, equipment compatibility review, and controlled configuration testing.

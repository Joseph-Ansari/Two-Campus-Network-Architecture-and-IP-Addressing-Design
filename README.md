# Two-Campus Network Architecture and IP Addressing Design

## 1. Project Overview

This project presents a proposed IP addressing and network segmentation design for a two-campus educational institution. It uses Variable Length Subnet Masking (VLSM) to allocate IP address space efficiently and Virtual Local Area Networks (VLANs) to separate different categories of network devices and users.

The design includes:
- VLSM-based IPv4 subnet allocation.
- Separate VLANs for staff, students, laboratories, examinations, CCTV, and guest Wi-Fi.
- A subnet allocation table with CIDR notation, usable host ranges, and VLAN IDs.
- A VLAN matrix showing the purpose and associated subnet of each VLAN.
- Step-by-step subnetting calculations.
- A proposed two-campus topology with switching and inter-campus redundancy considerations.
- Basic DHCP and inter-VLAN access policy recommendations.

## 2. Network Design Scope

The proposed network covers two locations:

- **Main Campus:** A three-floor campus with staff, student, laboratory, examination, CCTV, and guest network requirements.
- **Satellite Campus:** A smaller campus with the same logical network categories.

The design uses separate VLANs and IP subnets for each campus and network category.

### Addressing Strategy

| Item | Allocation |
|---|---|
| Private address block | `10.20.0.0/16` |
| Main Campus aggregate | `10.20.0.0/21` |
| Satellite Campus aggregate | `10.20.8.0/23` |
| Addressing method | IPv4 VLSM |
| Segmentation method | VLANs |
| Gateway convention | First usable IP in each subnet |
| Growth allowance | 20% of estimated endpoints |

The endpoint figures are planning assumptions because a verified device inventory was not provided. They should be updated before production deployment.

## 3. VLSM Subnet Allocation Table

The following table presents the complete proposed subnet allocation. Each subnet includes its network address, CIDR prefix, subnet mask, usable host range, broadcast address, VLAN ID, and projected endpoint requirement.

| Campus | Network / Purpose | VLAN ID | Network / CIDR | Subnet Mask | Usable Host Range | Broadcast | Projected Endpoints |
|---|---|---:|---|---|---|---|---:|
| Main | Students | 11 | `10.20.0.0/23` | `255.255.254.0` | `10.20.0.1 - 10.20.1.254` | `10.20.1.255` | 360 |
| Main | Laboratories | 12 | `10.20.2.0/24` | `255.255.255.0` | `10.20.2.1 - 10.20.2.254` | `10.20.2.255` | 144 |
| Main | Guest Wi-Fi | 15 | `10.20.3.0/25` | `255.255.255.128` | `10.20.3.1 - 10.20.3.126` | `10.20.3.127` | 120 |
| Main | Staff | 10 | `10.20.3.128/25` | `255.255.255.128` | `10.20.3.129 - 10.20.3.254` | `10.20.3.255` | 72 |
| Main | CCTV | 14 | `10.20.4.0/26` | `255.255.255.192` | `10.20.4.1 - 10.20.4.62` | `10.20.4.63` | 60 |
| Main | Examination | 13 | `10.20.4.64/27` | `255.255.255.224` | `10.20.4.65 - 10.20.4.94` | `10.20.4.95` | 24 |
| Satellite | Students | 21 | `10.20.8.0/25` | `255.255.255.128` | `10.20.8.1 - 10.20.8.126` | `10.20.8.127` | 120 |
| Satellite | Laboratories | 22 | `10.20.8.128/26` | `255.255.255.192` | `10.20.8.129 - 10.20.8.190` | `10.20.8.191` | 48 |
| Satellite | Guest Wi-Fi | 25 | `10.20.8.192/26` | `255.255.255.192` | `10.20.8.193 - 10.20.8.254` | `10.20.8.255` | 48 |
| Satellite | Staff | 20 | `10.20.9.0/27` | `255.255.255.224` | `10.20.9.1 - 10.20.9.30` | `10.20.9.31` | 24 |
| Satellite | CCTV | 24 | `10.20.9.32/27` | `255.255.255.224` | `10.20.9.33 - 10.20.9.62` | `10.20.9.63` | 24 |
| Satellite | Examination | 23 | `10.20.9.64/28` | `255.255.255.240` | `10.20.9.65 - 10.20.9.78` | `10.20.9.79` | 12 |

**Address allocation convention:** The first usable address in each subnet is reserved as the default gateway. Remaining usable addresses are available for endpoint allocation, subject to infrastructure reservations and DHCP planning.

## 4. VLAN Matrix

| Campus | VLAN ID | VLAN Name | Purpose | Associated Subnet |
|---|---:|---|---|---|
| Main | 10 | MAIN-STAFF | Administrative and academic staff devices | `10.20.3.128/25` |
| Main | 11 | MAIN-STUDENTS | Student devices | `10.20.0.0/23` |
| Main | 12 | MAIN-LABS | Computer laboratory devices | `10.20.2.0/24` |
| Main | 13 | MAIN-EXAM | Examination systems and devices | `10.20.4.64/27` |
| Main | 14 | MAIN-CCTV | Surveillance cameras and related devices | `10.20.4.0/26` |
| Main | 15 | MAIN-GUEST | Guest wireless access | `10.20.3.0/25` |
| Satellite | 20 | SAT-STAFF | Administrative and academic staff devices | `10.20.9.0/27` |
| Satellite | 21 | SAT-STUDENTS | Student devices | `10.20.8.0/25` |
| Satellite | 22 | SAT-LABS | Computer laboratory devices | `10.20.8.128/26` |
| Satellite | 23 | SAT-EXAM | Examination systems and devices | `10.20.9.64/28` |
| Satellite | 24 | SAT-CCTV | Surveillance cameras and related devices | `10.20.9.32/27` |
| Satellite | 25 | SAT-GUEST | Guest wireless access | `10.20.8.192/26` |

VLAN IDs are assigned in separate ranges for the two campuses to make identification and administration easier.

## 5. Proposed Inter-VLAN Access Policy

VLAN separation provides logical network segmentation. Communication between VLANs should be controlled through Layer 3 routing and appropriate access control lists (ACLs) or firewall rules.

| Source Network | Destination Network | Recommended Policy |
|---|---|---|
| Staff | Internal services | Allow required services |
| Staff | Student | Restrict; allow only approved services |
| Students | Internet | Allow |
| Students | Staff | Deny by default |
| Laboratories | Approved academic services | Allow |
| Laboratories | Management networks | Restrict |
| Examination | Approved examination servers | Allow only required services |
| Examination | Internet | Restrict according to examination requirements |
| CCTV | Authorized monitoring systems | Allow required traffic only |
| CCTV | Student and guest networks | Deny |
| Guest Wi-Fi | Internet | Allow |
| Guest Wi-Fi | Internal campus networks | Deny |

These are proposed policies, not configured firewall rules. Final rules should be based on the institution's actual application and security requirements.

## 6. DHCP and Gateway Planning

The first usable address in each subnet is reserved as the default gateway.

A suggested allocation approach is:

- Reserve gateway addresses outside the DHCP pool.
- Use DHCP for staff, student, laboratory, and guest endpoints where appropriate.
- Use static addresses or DHCP reservations for infrastructure, CCTV, and examination equipment where operationally necessary.
- Document reserved addresses for switches, access points, printers, servers, and network management devices.
- Use DHCP relay where DHCP servers are located in a different subnet from the clients.

If a first-hop redundancy protocol such as HSRP or VRRP is implemented, account for the additional physical Layer 3 interface addresses on participating gateway devices as well as the virtual gateway address.

## 7. Network Topology

The proposed topology illustrates the logical separation of the two campuses, access switching, core switching, and redundant inter-campus connectivity.

The detailed diagram is available in:

`docs/topology.md`

## 8. Subnetting Calculations

The complete VLSM calculations, including endpoint growth, subnet sizing, prefix selection, and address-range validation, are documented in:

`calculations.md`

## 9. Design Assumptions and Limitations

1. The design uses the private IPv4 address block `10.20.0.0/16`.
2. The Main Campus is allocated `10.20.0.0/21`.
3. The Satellite Campus is allocated `10.20.8.0/23`.
4. Endpoint counts are illustrative planning estimates, not verified inventory figures.
5. A 20% growth allowance is applied to each estimated endpoint count.
6. One usable IP address per subnet is initially reserved for the default gateway.
7. Additional infrastructure addresses and redundant gateway interface addresses must be accounted for after a detailed inventory.
8. Redundancy is proposed at the logical design level. Actual implementation depends on hardware capabilities, physical cabling, and configuration.
9. Two inter-campus links provide meaningful path redundancy only when their physical routes and relevant upstream infrastructure are sufficiently independent.

## 10. Validation Checklist

- [x] Separate address ranges for both campuses.
- [x] VLSM subnet allocation.
- [x] CIDR notation and subnet masks.
- [x] Usable host ranges and broadcast addresses.
- [x] Unique VLAN IDs.
- [x] VLAN purpose and subnet mapping.
- [x] Endpoint growth allowance.
- [x] Step-by-step subnetting calculations.
- [x] Proposed two-campus topology.
- [x] Redundancy and security considerations.

## 11. Repository Structure

```text
two-campus-network-design/
│
├── README.md
├── calculations.md
│
└── docs/
    └── topology.md
```

## 12. Conclusion

This design provides a structured starting point for a segmented two-campus network. VLSM allows address space to be allocated according to estimated network requirements, while VLANs separate users and systems into manageable logical networks.

The proposed architecture also considers inter-campus connectivity, switching redundancy, DHCP planning, and access control. Before production deployment, the design should be validated against actual endpoint inventories, equipment capabilities, physical cabling, and institutional security requirements.

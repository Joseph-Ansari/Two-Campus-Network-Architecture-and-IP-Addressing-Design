# Network Segmentation and Redundant Switching for Ezitech College Campus

**Project:** Two-Campus VLSM IPv4 Addressing and VLAN Design  
**Client:** Ezitech College  
**Technology:** Networking  
**Scope of this submission:** VLSM IP scheme, VLAN matrix, two-campus logical topology, and documented calculations.

## 1. Project overview

Ezitech College operates a main campus with three floors and a smaller satellite campus. The project brief describes an existing flat LAN in which student devices can reach examination-office systems and CCTV equipment. It also identifies single-switch and inter-campus connectivity failures as operational risks.

This design divides the network into separate VLANs and IPv4 subnets for six required groups at each campus:

- Staff
- Students
- Computer laboratories
- Examination office
- CCTV
- Guest Wi-Fi

The design uses Variable Length Subnet Masking (VLSM) to allocate address space according to the estimated host requirements of each group.

## 2. Planning assumptions and limitations

**The project brief does not provide actual device counts.** The host counts below are planning estimates created for this design. They are not measurements or figures supplied by Ezitech. They should be replaced if the supervisor or client provides verified counts.

| Network group | Main campus endpoints | Satellite campus endpoints |
|---|---:|---:|
| Staff | 60 | 20 |
| Students | 300 | 100 |
| Computer laboratories | 120 | 40 |
| Examination office | 20 | 10 |
| CCTV | 50 | 20 |
| Guest Wi-Fi | 100 | 40 |
| **Total endpoints** | **650** | **230** |

Address sizing includes one additional address per subnet for its default gateway. The first usable address in every subnet is reserved as that gateway. The remaining usable addresses are available for endpoints.

Other design assumptions:

- Private address block: `10.20.0.0/16` (RFC 1918 private IPv4 space).
- Each campus has its own subnet for each network group.
- VLAN IDs are unique across both campuses.
- Subnets are allocated largest-first and on valid network boundaries.
- No Layer 2 VLAN is stretched between campuses; the campuses use distinct VLAN IDs and subnets.
- Routing, DHCP scopes, ACLs, redundancy protocols, and device configurations are implementation work beyond this addressing-documentation task.
- No dedicated management or server VLAN is added because the task specifically requests the six listed groups.

## 3. Addressing plan

The following table is the authoritative subnet allocation. All ranges are inclusive.

| Campus | Network group | VLAN | Network / CIDR | Subnet mask | Usable host range | Default gateway | Broadcast |
|---|---|---:|---|---|---|---|---|
| Main | Students | 11 | `10.20.0.0/23` | `255.255.254.0` | `10.20.0.1–10.20.1.254` | `10.20.0.1` | `10.20.1.255` |
| Main | Laboratories | 12 | `10.20.2.0/25` | `255.255.255.128` | `10.20.2.1–10.20.2.126` | `10.20.2.1` | `10.20.2.127` |
| Main | Guest Wi-Fi | 15 | `10.20.2.128/25` | `255.255.255.128` | `10.20.2.129–10.20.2.254` | `10.20.2.129` | `10.20.2.255` |
| Main | Staff | 10 | `10.20.3.0/26` | `255.255.255.192` | `10.20.3.1–10.20.3.62` | `10.20.3.1` | `10.20.3.63` |
| Main | CCTV | 14 | `10.20.3.64/26` | `255.255.255.192` | `10.20.3.65–10.20.3.126` | `10.20.3.65` | `10.20.3.127` |
| Main | Examination office | 13 | `10.20.3.128/27` | `255.255.255.224` | `10.20.3.129–10.20.3.158` | `10.20.3.129` | `10.20.3.159` |
| Satellite | Students | 21 | `10.20.4.0/25` | `255.255.255.128` | `10.20.4.1–10.20.4.126` | `10.20.4.1` | `10.20.4.127` |
| Satellite | Laboratories | 22 | `10.20.4.128/26` | `255.255.255.192` | `10.20.4.129–10.20.4.190` | `10.20.4.129` | `10.20.4.191` |
| Satellite | Guest Wi-Fi | 25 | `10.20.4.192/26` | `255.255.255.192` | `10.20.4.193–10.20.4.254` | `10.20.4.193` | `10.20.4.255` |
| Satellite | Staff | 20 | `10.20.5.0/27` | `255.255.255.224` | `10.20.5.1–10.20.5.30` | `10.20.5.1` | `10.20.5.31` |
| Satellite | CCTV | 24 | `10.20.5.32/27` | `255.255.255.224` | `10.20.5.33–10.20.5.62` | `10.20.5.33` | `10.20.5.63` |
| Satellite | Examination office | 23 | `10.20.5.64/28` | `255.255.255.240` | `10.20.5.65–10.20.5.78` | `10.20.5.65` | `10.20.5.79` |

**Host-range interpretation:** The usable host range includes the reserved gateway. The gateway column identifies the first usable address; endpoint devices should use the remaining addresses or receive them from DHCP.

## 4. VLAN matrix

| Campus | VLAN ID | VLAN name | Purpose | Associated subnet |
|---|---:|---|---|---|
| Main | 10 | MAIN-STAFF | Faculty and administrative staff | `10.20.3.0/26` |
| Main | 11 | MAIN-STUDENTS | Student wired/wireless access | `10.20.0.0/23` |
| Main | 12 | MAIN-LABS | Computer laboratory devices | `10.20.2.0/25` |
| Main | 13 | MAIN-EXAM | Examination-office systems | `10.20.3.128/27` |
| Main | 14 | MAIN-CCTV | CCTV cameras and recording devices | `10.20.3.64/26` |
| Main | 15 | MAIN-GUEST | Guest wireless clients | `10.20.2.128/25` |
| Satellite | 20 | SAT-STAFF | Faculty and administrative staff | `10.20.5.0/27` |
| Satellite | 21 | SAT-STUDENTS | Student wired/wireless access | `10.20.4.0/25` |
| Satellite | 22 | SAT-LABS | Computer laboratory devices | `10.20.4.128/26` |
| Satellite | 23 | SAT-EXAM | Examination-office systems | `10.20.5.64/28` |
| Satellite | 24 | SAT-CCTV | CCTV cameras and recording devices | `10.20.5.32/27` |
| Satellite | 25 | SAT-GUEST | Guest wireless clients | `10.20.4.192/26` |

## 5. Segmentation and access-control recommendations

VLAN separation creates distinct Layer 2 broadcast domains; it does not, by itself, prevent communication after inter-VLAN routing is enabled. Apply routing ACLs or firewall policies during implementation.

Recommended policy baseline:

- **Guest Wi-Fi:** Permit internet access only. Deny access to private campus networks and internal management interfaces.
- **Students:** Permit approved learning resources and internet access. Deny direct access to examination-office and CCTV subnets.
- **Laboratories:** Permit required academic services and internet access. Restrict access to administrative, examination, and CCTV systems unless explicitly authorized.
- **Examination office:** Allow access only to authorized staff and required application, authentication, backup, and management services.
- **CCTV:** Permit camera traffic only to authorized recording/monitoring systems and management hosts. Deny general student and guest access.
- **Staff:** Permit only the internal services required for staff duties, subject to least-privilege rules.

These are policy recommendations, not configured or tested controls.

## 6. Topology

See [`docs/topology.md`](docs/topology.md) for the Mermaid logical topology of the main and satellite campuses.

## 7. VLSM calculations

See [`calculations.md`](calculations.md) for the host-capacity calculations, prefix selection, allocation order, and verification.

## 8. Validation summary

- 12 required campus/group combinations have been assigned.
- 12 unique VLAN IDs have been assigned.
- Every subnet has a network address, prefix, mask, usable range, gateway, and broadcast address.
- All allocations are within `10.20.0.0/16`.
- Subnet boundaries are correctly aligned.
- No allocated subnets overlap.
- The address plan reserves the first usable address in each subnet for its gateway.

## 9. Scope boundary

This submission documents the VLSM and VLAN design requested by the current portal task. It does not claim that a Packet Tracer network has been built, that switch/router configurations have been deployed, or that redundancy and ACL policies have been tested. Those require implementation and verification in the relevant project stages.

---
*Prepared as a planning design using explicitly stated host-count assumptions. Confirm the estimates with the supervisor before treating them as final client requirements.*

# Two-Campus Network Topology

## 1. Overview

This document presents the proposed logical network topology for the Main Campus and Satellite Campus.

The topology uses VLAN-based segmentation, access-layer switching, core switching, and redundant inter-campus connectivity.

The Main Campus is represented as a three-floor building. The Satellite Campus is represented as a smaller independent site.

## 2. Logical Network Diagram

```mermaid
flowchart TB
    INTERNET((Internet))
    FW[Firewall / Internet Gateway]

    INTERNET --> FW

    subgraph MAIN["MAIN CAMPUS - 3 FLOORS"]
        direction TB

        MC1["Main Core Switch 1"]
        MC2["Main Core Switch 2"]

        MC1 --- MC2

        subgraph FLOOR1["Floor 1"]
            F1["Access Switch - Floor 1"]
            F1V["Staff VLAN 10<br/>Students VLAN 11<br/>Labs VLAN 12"]
            F1 --- F1V
        end

        subgraph FLOOR2["Floor 2"]
            F2["Access Switch - Floor 2"]
            F2V["Examination VLAN 13<br/>CCTV VLAN 14<br/>Guest VLAN 15"]
            F2 --- F2V
        end

        subgraph FLOOR3["Floor 3"]
            F3["Access Switch - Floor 3"]
            F3V["Staff / Student / Lab<br/>Access as required"]
            F3 --- F3V
        end

        MC1 --> F1
        MC2 --> F1
        MC1 --> F2
        MC2 --> F2
        MC1 --> F3
        MC2 --> F3
    end

    subgraph SATELLITE["SATELLITE CAMPUS"]
        direction TB

        SC1["Satellite Core Switch"]
        SA1["Satellite Access Switch"]

        SC1 --> SA1

        SAV["Staff VLAN 20<br/>Students VLAN 21<br/>Labs VLAN 22<br/>Examination VLAN 23<br/>CCTV VLAN 24<br/>Guest VLAN 25"]

        SA1 --> SAV
    end

    FW --> MC1
    FW --> MC2

    MC1 == "Inter-Campus Path 1" ==> SC1
    MC2 == "Inter-Campus Path 2" ==> SC1
```

## 3. Main Campus Design

The Main Campus contains three floors.

Each floor has an access switch to connect endpoint devices such as:
- Desktop computers.
- Student devices.
- Laboratory computers.
- Wireless access points.
- CCTV cameras.
- Printers and other approved devices.

The access switches connect to the Main Campus core layer.

The core layer provides the logical point for inter-VLAN routing, campus network aggregation, and connectivity toward the firewall and Satellite Campus.

VLAN assignments are based on the type of device or user rather than simply the physical floor.

This allows the same logical network category to be maintained across different floors.

## 4. Satellite Campus Design

The Satellite Campus uses a separate core and access switching arrangement.

It has its own VLAN and subnet assignments:

| VLAN ID | Network | Subnet |
|---:|---|---|
| 20 | Staff | `10.20.9.0/27` |
| 21 | Students | `10.20.8.0/25` |
| 22 | Laboratories | `10.20.8.128/26` |
| 23 | Examination | `10.20.9.64/28` |
| 24 | CCTV | `10.20.9.32/27` |
| 25 | Guest Wi-Fi | `10.20.8.192/26` |

The Satellite Campus can use local Layer 3 routing or an appropriate routed connection toward the Main Campus, depending on the selected equipment and operational requirements.

## 5. VLAN and Switching Design

The proposed access switches carry the VLANs required by their connected devices.

Recommended configuration principles:

- Configure endpoint-facing ports as access ports in the appropriate VLAN.
- Configure switch uplinks as 802.1Q trunks where multiple VLANs must traverse the link.
- Allow only required VLANs on trunk links.
- Disable unused switch ports.
- Use a dedicated management VLAN or management network.
- Apply port security and other appropriate access-layer protections.
- Use consistent VLAN names and numbering across the network.

## 6. Inter-VLAN Routing

Different VLANs belong to different IP subnets. Communication between them therefore requires Layer 3 routing.

Inter-VLAN routing may be implemented using:
- Layer 3 switches with switched virtual interfaces (SVIs); or
- Router-on-a-stick where suitable for a smaller deployment.

For this proposed architecture, Layer 3 core switches are the preferred approach because they provide a suitable foundation for campus network aggregation and routing.

Access control lists or firewall policies should control communication between sensitive network segments.

## 7. Redundancy Considerations

The topology proposes two inter-campus paths to reduce dependence on a single physical connection.

However, two logical links do not automatically guarantee physical redundancy.

For genuine path diversity:
- The paths should use physically separate routes where possible.
- They should avoid sharing the same conduit, duct, or vulnerable cable route.
- Separate carrier services should be considered where practical.
- Shared upstream devices and other common failure points should be identified.

### Core and Access Switch Redundancy

The Main Campus diagram shows two core switches.

If access switches are Layer 2 devices connected to both core switches, the implementation must use a supported redundancy design.

Possible approaches include:
- Spanning Tree Protocol (STP), with deliberately configured primary and secondary root bridges.
- A supported switch stack or virtual chassis.
- Multi-chassis link aggregation where supported by the selected platform.

Ordinary EtherChannel cannot simply combine links connected to two independent, non-stacked switches. The equipment must support the selected multi-chassis or virtualized switching technology.

The exact design depends on the capabilities of the selected switches and their software.

## 8. Security Recommendations

| Network | Recommended Security Measure |
|---|---|
| Staff | Restrict access to administrative systems |
| Students | Prevent unauthorized access to staff and management networks |
| Laboratories | Restrict access to approved academic services |
| Examination | Limit access to authorized examination systems |
| CCTV | Permit communication only with approved monitoring systems |
| Guest Wi-Fi | Internet-only access with isolation from internal networks |

Additional recommendations:
- Use ACLs or firewall policies between VLANs.
- Apply strong administrative credentials.
- Use SSH instead of Telnet for switch management.
- Disable unused switch ports.
- Restrict management access to authorized administrators.
- Monitor network equipment and important infrastructure events.

## 9. Implementation Notes and Limitations

This topology is a logical proposal, not a completed physical deployment.

The diagram does not establish:
- Exact switch models or port counts.
- Exact fiber or copper cable routes.
- Link speeds or bandwidth requirements.
- Physical carrier diversity.
- Final gateway redundancy configuration.
- Firewall vendor or rule implementation.

These details must be confirmed during detailed network planning.

The endpoint counts and subnet sizes are planning assumptions and should be validated against a real device inventory.

## 10. Conclusion

The proposed topology separates the Main Campus and Satellite Campus into manageable network segments.

VLANs provide logical separation, VLSM provides appropriately sized IP subnets, and the proposed core and inter-campus connections provide a foundation for a scalable network.

The redundancy design must be implemented using compatible hardware, correct switching protocols, and genuinely independent physical paths to provide the intended resilience.

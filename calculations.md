# VLSM Subnetting Calculations

## 1. Objective

This document explains the IPv4 subnet allocation for the Main Campus and Satellite Campus.

The design uses Variable Length Subnet Masking (VLSM) to allocate different subnet sizes according to estimated endpoint requirements.

The calculations include:

- Estimated endpoint counts.
- A 20% growth allowance.
- One initial logical gateway reservation per user subnet.
- A target maximum utilization of 80% of usable host capacity.
- CIDR prefix selection.
- Subnet masks, network addresses, usable ranges, and broadcast addresses.
- Separate point-to-point WAN transit networks.

## 2. Addressing Blocks

| Purpose | Network | Prefix |
|---|---|---:|
| Overall private allocation | `10.20.0.0` | /16 |
| Main Campus | `10.20.0.0` | /21 |
| Satellite Campus | `10.20.8.0` | /22 |
| WAN transit allocation | `10.20.16.0` | /24 |

The Main Campus aggregate covers `10.20.0.0` through `10.20.7.255`.

The Satellite Campus aggregate covers `10.20.8.0` through `10.20.11.255`.

The WAN transit allocation is separate from both campus aggregates.

## 3. Calculation Method

### Step 1: Apply the Growth Allowance

The projected endpoint count is calculated using:

\[
P=\lceil E\times1.20\rceil
\]

Where:

- \(P\) = projected endpoints.
- \(E\) = estimated current endpoints.
- \(1.20\) = 20% growth factor.

### Step 2: Reserve a Gateway Address

One usable address is initially reserved for the logical default gateway.

\[
R=P+1
\]

Where \(R\) is the number of required usable addresses.

### Step 3: Apply the Utilization Target

The design aims to keep projected utilization at or below 80%.

\[
C_{\text{target}}=\frac{R}{0.80}
\]

The selected subnet must provide at least this many usable host addresses.

### Step 4: Calculate Subnet Capacity

\[
U=2^h-2
\]

Where:

- \(U\) = usable host addresses.
- \(h\) = number of host bits.
- 2 addresses are reserved for the network and broadcast addresses.

### Step 5: Calculate the CIDR Prefix

\[
\text{Prefix}=32-h
\]

The subnet must be allocated on a valid network boundary and must not overlap another subnet.

---

## 4. Main Campus Calculations

### 4.1 Students - VLAN 11

**Input:**

- Estimated endpoints: 300
- Growth allowance: 20%

**Projected endpoints:**

\[
P=\lceil300\times1.20\rceil=360
\]

Add one gateway reservation:

\[
R=360+1=361
\]

Apply the 80% utilization target:

\[
C_{\text{target}}=\frac{361}{0.80}=451.25
\]

The next suitable subnet capacity is 512 total addresses.

\[
2^9=512
\]

\[
U=512-2=510
\]

The /23 subnet provides 510 usable addresses.

**Allocation:**

| Property | Value |
|---|---|
| VLAN | 11 |
| Network | `10.20.0.0/23` |
| Subnet mask | `255.255.254.0` |
| Total addresses | 512 |
| Usable addresses | 510 |
| Usable range | `10.20.0.1 - 10.20.1.254` |
| Broadcast | `10.20.1.255` |
| Projected endpoints | 360 |
| Gateway reservation | 1 |
| Projected utilization | 70.78% |

### 4.2 Laboratories - VLAN 12

**Input:**

- Estimated endpoints: 120
- Growth allowance: 20%

\[
P=\lceil120\times1.20\rceil=144
\]

\[
R=144+1=145
\]

\[
C_{\text{target}}=\frac{145}{0.80}=181.25
\]

The next suitable subnet contains 256 total addresses.

\[
2^8=256
\]

\[
U=256-2=254
\]

**Allocation:**

| Property | Value |
|---|---|
| VLAN | 12 |
| Network | `10.20.2.0/24` |
| Subnet mask | `255.255.255.0` |
| Total addresses | 256 |
| Usable addresses | 254 |
| Usable range | `10.20.2.1 - 10.20.2.254` |
| Broadcast | `10.20.2.255` |
| Projected endpoints | 144 |
| Gateway reservation | 1 |
| Projected utilization | 57.09% |

### 4.3 Guest Wi-Fi - VLAN 15

**Input:**

- Estimated endpoints: 100
- Growth allowance: 20%

\[
P=\lceil100\times1.20\rceil=120
\]

\[
R=120+1=121
\]

\[
C_{\text{target}}=\frac{121}{0.80}=151.25
\]

A /25 provides 126 usable addresses, which is insufficient for the target.

The next suitable subnet is /24.

\[
2^8-2=254
\]

**Allocation:**

| Property | Value |
|---|---|
| VLAN | 15 |
| Network | `10.20.3.0/24` |
| Subnet mask | `255.255.255.0` |
| Total addresses | 256 |
| Usable addresses | 254 |
| Usable range | `10.20.3.1 - 10.20.3.254` |
| Broadcast | `10.20.3.255` |
| Projected endpoints | 120 |
| Gateway reservation | 1 |
| Projected utilization | 47.64% |

### 4.4 Staff - VLAN 10

**Input:**

- Estimated endpoints: 60
- Growth allowance: 20%

\[
P=\lceil60\times1.20\rceil=72
\]

\[
R=72+1=73
\]

\[
C_{\text{target}}=\frac{73}{0.80}=91.25
\]

A /26 provides only 62 usable addresses, so it is insufficient.

A /25 provides 126 usable addresses.

**Allocation:**

| Property | Value |
|---|---|
| VLAN | 10 |
| Network | `10.20.4.0/25` |
| Subnet mask | `255.255.255.128` |
| Total addresses | 128 |
| Usable addresses | 126 |
| Usable range | `10.20.4.1 - 10.20.4.126` |
| Broadcast | `10.20.4.127` |
| Projected endpoints | 72 |
| Gateway reservation | 1 |
| Projected utilization | 57.94% |

### 4.5 CCTV - VLAN 14

**Input:**

- Estimated endpoints: 50
- Growth allowance: 20%

\[
P=\lceil50\times1.20\rceil=60
\]

\[
R=60+1=61
\]

\[
C_{\text{target}}=\frac{61}{0.80}=76.25
\]

A /26 provides 62 usable addresses, which is insufficient for the 80% target.

A /25 provides 126 usable addresses.

**Allocation:**

| Property | Value |
|---|---|
| VLAN | 14 |
| Network | `10.20.4.128/25` |
| Subnet mask | `255.255.255.128` |
| Total addresses | 128 |
| Usable addresses | 126 |
| Usable range | `10.20.4.129 - 10.20.4.254` |
| Broadcast | `10.20.4.255` |
| Projected endpoints | 60 |
| Gateway reservation | 1 |
| Projected utilization | 48.41% |

### 4.6 Examination - VLAN 13

**Input:**

- Estimated endpoints: 20
- Growth allowance: 20%

\[
P=\lceil20\times1.20\rceil=24
\]

\[
R=24+1=25
\]

\[
C_{\text{target}}=\frac{25}{0.80}=31.25
\]

A /27 provides 30 usable addresses, which is insufficient for the target.

A /26 provides 62 usable addresses.

**Allocation:**

| Property | Value |
|---|---|
| VLAN | 13 |
| Network | `10.20.5.0/26` |
| Subnet mask | `255.255.255.192` |
| Total addresses | 64 |
| Usable addresses | 62 |
| Usable range | `10.20.5.1 - 10.20.5.62` |
| Broadcast | `10.20.5.63` |
| Projected endpoints | 24 |
| Gateway reservation | 1 |
| Projected utilization | 40.32% |

---

## 5. Satellite Campus Calculations

### 5.1 Students - VLAN 21

**Input:**

- Estimated endpoints: 100
- Growth allowance: 20%

\[
P=\lceil100\times1.20\rceil=120
\]

\[
R=120+1=121
\]

\[
C_{\text{target}}=\frac{121}{0.80}=151.25
\]

A /25 provides 126 usable addresses, so a /24 is selected.

\[
2^8-2=254
\]

**Allocation:**

| Property | Value |
|---|---|
| VLAN | 21 |
| Network | `10.20.8.0/24` |
| Subnet mask | `255.255.255.0` |
| Total addresses | 256 |
| Usable addresses | 254 |
| Usable range | `10.20.8.1 - 10.20.8.254` |
| Broadcast | `10.20.8.255` |
| Projected endpoints | 120 |
| Gateway reservation | 1 |
| Projected utilization | 47.64% |

### 5.2 Laboratories - VLAN 22

**Input:**

- Estimated endpoints: 40
- Growth allowance: 20%

\[
P=\lceil40\times1.20\rceil=48
\]

\[
R=48+1=49
\]

\[
C_{\text{target}}=\frac{49}{0.80}=61.25
\]

A /26 provides 62 usable addresses, which is insufficient for the target.

A /25 provides 126 usable addresses.

**Allocation:**

| Property | Value |
|---|---|
| VLAN | 22 |
| Network | `10.20.9.0/25` |
| Subnet mask | `255.255.255.128` |
| Total addresses | 128 |
| Usable addresses | 126 |
| Usable range | `10.20.9.1 - 10.20.9.126` |
| Broadcast | `10.20.9.127` |
| Projected endpoints | 48 |
| Gateway reservation | 1 |
| Projected utilization | 38.89% |

### 5.3 Guest Wi-Fi - VLAN 25

**Input:**

- Estimated endpoints: 40
- Growth allowance: 20%

\[
P=\lceil40\times1.20\rceil=48
\]

\[
R=48+1=49
\]

\[
C_{\text{target}}=\frac{49}{0.80}=61.25
\]

A /26 provides 62 usable addresses, which is insufficient for the target.

A /25 provides 126 usable addresses.

**Allocation:**

| Property | Value |
|---|---|
| VLAN | 25 |
| Network | `10.20.9.128/25` |
| Subnet mask | `255.255.255.128` |
| Total addresses | 128 |
| Usable addresses | 126 |
| Usable range | `10.20.9.129 - 10.20.9.254` |
| Broadcast | `10.20.9.255` |
| Projected endpoints | 48 |
| Gateway reservation | 1 |
| Projected utilization | 38.89% |

### 5.4 Staff - VLAN 20

**Input:**

- Estimated endpoints: 20
- Growth allowance: 20%

\[
P=\lceil20\times1.20\rceil=24
\]

\[
R=24+1=25
\]

\[
C_{\text{target}}=\frac{25}{0.80}=31.25
\]

A /27 provides 30 usable addresses, which is insufficient for the target.

A /26 provides 62 usable addresses.

**Allocation:**

| Property | Value |
|---|---|
| VLAN | 20 |
| Network | `10.20.10.0/26` |
| Subnet mask | `255.255.255.192` |
| Total addresses | 64 |
| Usable addresses | 62 |
| Usable range | `10.20.10.1 - 10.20.10.62` |
| Broadcast | `10.20.10.63` |
| Projected endpoints | 24 |
| Gateway reservation | 1 |
| Projected utilization | 40.32% |

### 5.5 CCTV - VLAN 24

**Input:**

- Estimated endpoints: 20
- Growth allowance: 20%

\[
P=\lceil20\times1.20\rceil=24
\]

\[
R=24+1=25
\]

\[
C_{\text{target}}=\frac{25}{0.80}=31.25
\]

A /27 provides 30 usable addresses, which is insufficient for the target.

A /26 provides 62 usable addresses.

**Allocation:**

| Property | Value |
|---|---|
| VLAN | 24 |
| Network | `10.20.10.64/26` |
| Subnet mask | `255.255.255.192` |
| Total addresses | 64 |
| Usable addresses | 62 |
| Usable range | `10.20.10.65 - 10.20.10.126` |
| Broadcast | `10.20.10.127` |
| Projected endpoints | 24 |
| Gateway reservation | 1 |
| Projected utilization | 40.32% |

### 5.6 Examination - VLAN 23

**Input:**

- Estimated endpoints: 10
- Growth allowance: 20%

\[
P=\lceil10\times1.20\rceil=12
\]

\[
R=12+1=13
\]

\[
C_{\text{target}}=\frac{13}{0.80}=16.25
\]

A /28 provides 14 usable addresses, which is insufficient for the target.

A /27 provides 30 usable addresses.

**Allocation:**

| Property | Value |
|---|---|
| VLAN | 23 |
| Network | `10.20.10.128/27` |
| Subnet mask | `255.255.255.224` |
| Total addresses | 32 |
| Usable addresses | 30 |
| Usable range | `10.20.10.129 - 10.20.10.158` |
| Broadcast | `10.20.10.159` |
| Projected endpoints | 12 |
| Gateway reservation | 1 |
| Projected utilization | 43.33% |

---

## 6. WAN Transit Calculations

Two routed point-to-point connections are proposed between the campus edge routers.

A /30 subnet contains four total addresses:

\[
2^2=4
\]

\[
4-2=2\text{ usable addresses}
\]

This provides one usable address for each end of the point-to-point connection.

### WAN Link A

| Property | Value |
|---|---|
| Network | `10.20.16.0/30` |
| Subnet mask | `255.255.255.252` |
| Main Campus edge address | `10.20.16.1` |
| Satellite Campus edge address | `10.20.16.2` |
| Broadcast | `10.20.16.3` |

### WAN Link B

| Property | Value |
|---|---|
| Network | `10.20.16.4/30` |
| Subnet mask | `255.255.255.252` |
| Main Campus edge address | `10.20.16.5` |
| Satellite Campus edge address | `10.20.16.6` |
| Broadcast | `10.20.16.7` |

These are private transit addresses for the proposed routed links. They are not user VLANs.

---

## 7. Final Subnet Summary

| Campus | Network | VLAN | CIDR | Usable Hosts | Projected Endpoints | Utilization |
|---|---|---:|---:|---:|---:|---:|
| Main | Students | 11 | /23 | 510 | 360 | 70.78% |
| Main | Laboratories | 12 | /24 | 254 | 144 | 57.09% |
| Main | Guest Wi-Fi | 15 | /24 | 254 | 120 | 47.64% |
| Main | Staff | 10 | /25 | 126 | 72 | 57.94% |
| Main | CCTV | 14 | /25 | 126 | 60 | 48.41% |
| Main | Examination | 13 | /26 | 62 | 24 | 40.32% |
| Satellite | Students | 21 | /24 | 254 | 120 | 47.64% |
| Satellite | Laboratories | 22 | /25 | 126 | 48 | 38.89% |
| Satellite | Guest Wi-Fi | 25 | /25 | 126 | 48 | 38.89% |
| Satellite | Staff | 20 | /26 | 62 | 24 | 40.32% |
| Satellite | CCTV | 24 | /26 | 62 | 24 | 40.32% |
| Satellite | Examination | 23 | /27 | 30 | 12 | 43.33% |

Utilization is calculated using projected endpoints plus one logical gateway reservation, divided by usable host capacity.

## 8. Addressing Validation

The proposed allocations satisfy the following checks:

- All twelve user subnets have valid network boundaries.
- No user subnets overlap.
- Main Campus user subnets fall within `10.20.0.0/21`.
- Satellite Campus user subnets fall within `10.20.8.0/22`.
- WAN transit links fall within `10.20.16.0/24`.
- Campus aggregates and WAN transit allocations do not overlap.
- Each user subnet provides sufficient capacity for projected endpoints and the gateway reservation.
- Projected subnet utilization remains at or below 80%.
- VLAN IDs are unique across the design.

## 9. Infrastructure Address Reservations

The calculations above reserve one logical gateway address per user subnet.

They do not allocate every infrastructure device address individually.

Before deployment, the address register must also account for:

- Physical Layer 3 interface addresses on independent redundant gateways, if applicable.
- Switch management interfaces.
- Wireless access points and controllers.
- Servers and network services.
- Printers.
- Firewall interfaces.
- WAN router interfaces.
- Monitoring and management systems.

If the core switches operate as one logical stack, the gateway SVI is configured on that logical system. If independent switches use HSRP or VRRP, the virtual gateway and each physical interface address must be reserved separately.

## 10. Conclusion

The VLSM plan uses a 20% growth allowance and an 80% utilization target to avoid allocating subnets that are too small for expected demand.

The result is a non-overlapping addressing structure for both campuses, with separate WAN transit networks and enough planned capacity for projected endpoints.

All allocations must still be compared with a verified device inventory before implementation.

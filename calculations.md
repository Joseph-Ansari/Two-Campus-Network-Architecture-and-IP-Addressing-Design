# VLSM Subnetting Calculations

## 1. Objective

This document explains the subnetting process used to allocate IPv4 address space for the Main Campus and Satellite Campus.

The design uses Variable Length Subnet Masking (VLSM) to allocate different subnet sizes according to the estimated number of endpoints in each network.

## 2. Addressing Plan

| Item | Address Range |
|---|---|
| Overall private address block | `10.20.0.0/16` |
| Main Campus aggregate | `10.20.0.0/21` |
| Satellite Campus aggregate | `10.20.8.0/23` |

The campus aggregates do not overlap and are contained within the overall private address block.

## 3. VLSM Calculation Method

The following steps are applied to each network:

1. Identify the estimated number of endpoints.
2. Calculate the 20% growth allowance.
3. Add one address for the default gateway.
4. Determine the minimum number of host bits.
5. Calculate the required prefix length.
6. Select the appropriate subnet mask.
7. Allocate the subnet on a valid network boundary.
8. Determine the usable host range and broadcast address.

### Formula 1: Growth Allowance

\[
\text{Projected Endpoints}=\lceil \text{Estimated Endpoints}\times1.20\rceil
\]

### Formula 2: Required Host Addresses

\[
\text{Required Hosts}=\text{Projected Endpoints}+1
\]

The additional address is for the default gateway.

### Formula 3: Host Capacity

\[
\text{Usable Hosts}=2^h-2
\]

Where \(h\) is the number of host bits.

The two reserved addresses are the network address and broadcast address.

### Formula 4: CIDR Prefix

\[
\text{Prefix}=32-h
\]

The selected subnet must provide enough usable addresses for the projected endpoints and gateway.

## 4. Main Campus Calculations

### 4.1 Main Campus Students

- Estimated endpoints: 300
- Growth allowance: 300 × 20% = 60
- Projected endpoints: 300 + 60 = 360
- Gateway requirement: 1
- Required usable addresses: 361

The next suitable power of two is 512 addresses.

\[
2^9=512
\]

\[
512-2=510\text{ usable hosts}
\]

Therefore:

- Host bits: 9
- Prefix: /23
- Subnet mask: `255.255.254.0`
- Network: `10.20.0.0/23`
- Usable range: `10.20.0.1 - 10.20.1.254`
- Broadcast: `10.20.1.255`
- VLAN: 11

### 4.2 Main Campus Laboratories

- Estimated endpoints: 120
- Growth allowance: 120 × 20% = 24
- Projected endpoints: 144
- Gateway requirement: 1
- Required usable addresses: 145

The next suitable power of two is 256 addresses.

\[
2^8=256
\]

\[
256-2=254\text{ usable hosts}
\]

Therefore:

- Host bits: 8
- Prefix: /24
- Subnet mask: `255.255.255.0`
- Network: `10.20.2.0/24`
- Usable range: `10.20.2.1 - 10.20.2.254`
- Broadcast: `10.20.2.255`
- VLAN: 12

### 4.3 Main Campus Guest Wi-Fi

- Estimated endpoints: 100
- Growth allowance: 100 × 20% = 20
- Projected endpoints: 120
- Gateway requirement: 1
- Required usable addresses: 121

The next suitable power of two is 128 addresses.

\[
2^7=128
\]

\[
128-2=126\text{ usable hosts}
\]

Therefore:

- Host bits: 7
- Prefix: /25
- Subnet mask: `255.255.255.128`
- Network: `10.20.3.0/25`
- Usable range: `10.20.3.1 - 10.20.3.126`
- Broadcast: `10.20.3.127`
- VLAN: 15

### 4.4 Main Campus Staff

- Estimated endpoints: 60
- Growth allowance: 60 × 20% = 12
- Projected endpoints: 72
- Gateway requirement: 1
- Required usable addresses: 73

The next suitable power of two is 128 addresses.

\[
2^7=128
\]

\[
128-2=126\text{ usable hosts}
\]

Therefore:

- Host bits: 7
- Prefix: /25
- Subnet mask: `255.255.255.128`
- Network: `10.20.3.128/25`
- Usable range: `10.20.3.129 - 10.20.3.254`
- Broadcast: `10.20.3.255`
- VLAN: 10

### 4.5 Main Campus CCTV

- Estimated endpoints: 50
- Growth allowance: 50 × 20% = 10
- Projected endpoints: 60
- Gateway requirement: 1
- Required usable addresses: 61

The next suitable power of two is 64 addresses.

\[
2^6=64
\]

\[
64-2=62\text{ usable hosts}
\]

Therefore:

- Host bits: 6
- Prefix: /26
- Subnet mask: `255.255.255.192`
- Network: `10.20.4.0/26`
- Usable range: `10.20.4.1 - 10.20.4.62`
- Broadcast: `10.20.4.63`
- VLAN: 14

### 4.6 Main Campus Examination

- Estimated endpoints: 20
- Growth allowance: 20 × 20% = 4
- Projected endpoints: 24
- Gateway requirement: 1
- Required usable addresses: 25

The next suitable power of two is 32 addresses.

\[
2^5=32
\]

\[
32-2=30\text{ usable hosts}
\]

Therefore:

- Host bits: 5
- Prefix: /27
- Subnet mask: `255.255.255.224`
- Network: `10.20.4.64/27`
- Usable range: `10.20.4.65 - 10.20.4.94`
- Broadcast: `10.20.4.95`
- VLAN: 13

## 5. Satellite Campus Calculations

### 5.1 Satellite Campus Students

- Estimated endpoints: 100
- Growth allowance: 100 × 20% = 20
- Projected endpoints: 120
- Gateway requirement: 1
- Required usable addresses: 121

\[
2^7=128
\]

\[
128-2=126\text{ usable hosts}
\]

Therefore:

- Host bits: 7
- Prefix: /25
- Subnet mask: `255.255.255.128`
- Network: `10.20.8.0/25`
- Usable range: `10.20.8.1 - 10.20.8.126`
- Broadcast: `10.20.8.127`
- VLAN: 21

### 5.2 Satellite Campus Laboratories

- Estimated endpoints: 40
- Growth allowance: 40 × 20% = 8
- Projected endpoints: 48
- Gateway requirement: 1
- Required usable addresses: 49

\[
2^6=64
\]

\[
64-2=62\text{ usable hosts}
\]

Therefore:

- Host bits: 6
- Prefix: /26
- Subnet mask: `255.255.255.192`
- Network: `10.20.8.128/26`
- Usable range: `10.20.8.129 - 10.20.8.190`
- Broadcast: `10.20.8.191`
- VLAN: 22

### 5.3 Satellite Campus Guest Wi-Fi

- Estimated endpoints: 40
- Growth allowance: 40 × 20% = 8
- Projected endpoints: 48
- Gateway requirement: 1
- Required usable addresses: 49

\[
2^6=64
\]

\[
64-2=62\text{ usable hosts}
\]

Therefore:

- Host bits: 6
- Prefix: /26
- Subnet mask: `255.255.255.192`
- Network: `10.20.8.192/26`
- Usable range: `10.20.8.193 - 10.20.8.254`
- Broadcast: `10.20.8.255`
- VLAN: 25

### 5.4 Satellite Campus Staff

- Estimated endpoints: 20
- Growth allowance: 20 × 20% = 4
- Projected endpoints: 24
- Gateway requirement: 1
- Required usable addresses: 25

\[
2^5=32
\]

\[
32-2=30\text{ usable hosts}
\]

Therefore:

- Host bits: 5
- Prefix: /27
- Subnet mask: `255.255.255.224`
- Network: `10.20.9.0/27`
- Usable range: `10.20.9.1 - 10.20.9.30`
- Broadcast: `10.20.9.31`
- VLAN: 20

### 5.5 Satellite Campus CCTV

- Estimated endpoints: 20
- Growth allowance: 20 × 20% = 4
- Projected endpoints: 24
- Gateway requirement: 1
- Required usable addresses: 25

\[
2^5=32
\]

\[
32-2=30\text{ usable hosts}
\]

Therefore:

- Host bits: 5
- Prefix: /27
- Subnet mask: `255.255.255.224`
- Network: `10.20.9.32/27`
- Usable range: `10.20.9.33 - 10.20.9.62`
- Broadcast: `10.20.9.63`
- VLAN: 24

### 5.6 Satellite Campus Examination

- Estimated endpoints: 10
- Growth allowance: 10 × 20% = 2
- Projected endpoints: 12
- Gateway requirement: 1
- Required usable addresses: 13

\[
2^4=16
\]

\[
16-2=14\text{ usable hosts}
\]

Therefore:

- Host bits: 4
- Prefix: /28
- Subnet mask: `255.255.255.240`
- Network: `10.20.9.64/28`
- Usable range: `10.20.9.65 - 10.20.9.78`
- Broadcast: `10.20.9.79`
- VLAN: 23

## 6. Final Subnet Summary

| Campus | VLAN | Network | CIDR | Usable Hosts | Projected Endpoints |
|---|---:|---|---:|---:|---:|
| Main Students | 11 | `10.20.0.0` | /23 | 510 | 360 |
| Main Labs | 12 | `10.20.2.0` | /24 | 254 | 144 |
| Main Guest | 15 | `10.20.3.0` | /25 | 126 | 120 |
| Main Staff | 10 | `10.20.3.128` | /25 | 126 | 72 |
| Main CCTV | 14 | `10.20.4.0` | /26 | 62 | 60 |
| Main Examination | 13 | `10.20.4.64` | /27 | 30 | 24 |
| Satellite Students | 21 | `10.20.8.0` | /25 | 126 | 120 |
| Satellite Labs | 22 | `10.20.8.128` | /26 | 62 | 48 |
| Satellite Guest | 25 | `10.20.8.192` | /26 | 62 | 48 |
| Satellite Staff | 20 | `10.20.9.0` | /27 | 30 | 24 |
| Satellite CCTV | 24 | `10.20.9.32` | /27 | 30 | 24 |
| Satellite Examination | 23 | `10.20.9.64` | /28 | 14 | 12 |

## 7. Address Allocation Validation

The following checks were applied to the proposed addressing plan:

- All twelve subnets have unique network allocations.
- No allocated subnets overlap.
- Main Campus subnets fall within `10.20.0.0/21`.
- Satellite Campus subnets fall within `10.20.8.0/23`.
- Both campus aggregates fall within `10.20.0.0/16`.
- Every subnet provides enough usable addresses for the projected endpoints plus one gateway address.
- Each VLAN has a unique ID.

## 8. Important Implementation Considerations

The calculations reserve one usable IP address for the default gateway. They do not separately reserve addresses for every switch, access point, printer, server, controller, or other infrastructure device.

If HSRP, VRRP, or another first-hop redundancy mechanism is implemented, the design must account for:
- The virtual gateway address.
- The physical Layer 3 interface or SVI address on each participating gateway device.
- Any additional infrastructure addresses required by the deployment.

The endpoint inventory and address allocations should therefore be reviewed before production implementation.

## 9. Conclusion

The VLSM plan allocates address space according to the estimated size of each network. Larger networks receive larger subnets, while smaller networks receive appropriately sized subnets.

This approach reduces unnecessary address consumption, maintains separation between the two campuses, and provides a structured foundation for VLAN-based network segmentation.

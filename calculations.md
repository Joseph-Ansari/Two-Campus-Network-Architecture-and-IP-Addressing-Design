# VLSM Calculations

## 1. Address block and method

The design uses the private IPv4 block `10.20.0.0/16`.

VLSM allocates different subnet sizes according to the number of hosts required. For each network group:

1. Start with the estimated endpoint count.
2. Add one address for the default gateway.
3. Find the smallest power of two that can contain the required total addresses.
4. Subtract 2 from the subnet's total addresses to determine usable host addresses (network and broadcast addresses are not assignable).
5. Convert the resulting block size to a CIDR prefix.
6. Allocate networks from largest to smallest, observing the required subnet boundaries.

Formula:

`Required addresses = endpoint devices + 1 gateway`

`Usable host addresses = 2^(32 - prefix) - 2`

## 2. Prefix selection

| Campus | Group | Endpoints (assumption) | Gateway addresses | Required addresses | Selected prefix | Total addresses | Usable addresses | Spare usable after gateway and endpoints |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Main | Students | 300 | 1 | 301 | /23 | 512 | 510 | 209 |
| Main | Laboratories | 120 | 1 | 121 | /25 | 128 | 126 | 5 |
| Main | Guest Wi-Fi | 100 | 1 | 101 | /25 | 128 | 126 | 25 |
| Main | Staff | 60 | 1 | 61 | /26 | 64 | 62 | 1 |
| Main | CCTV | 50 | 1 | 51 | /26 | 64 | 62 | 11 |
| Main | Examination office | 20 | 1 | 21 | /27 | 32 | 30 | 9 |
| Satellite | Students | 100 | 1 | 101 | /25 | 128 | 126 | 25 |
| Satellite | Laboratories | 40 | 1 | 41 | /26 | 64 | 62 | 21 |
| Satellite | Guest Wi-Fi | 40 | 1 | 41 | /26 | 64 | 62 | 21 |
| Satellite | Staff | 20 | 1 | 21 | /27 | 32 | 30 | 9 |
| Satellite | CCTV | 20 | 1 | 21 | /27 | 32 | 30 | 9 |
| Satellite | Examination office | 10 | 1 | 11 | /28 | 16 | 14 | 3 |

### Worked examples

**Main campus students**

- Endpoints: 300
- Gateway: 1
- Required assignable addresses: 301
- A /24 has 256 total and 254 usable addresses, so it is too small.
- A /23 has 512 total and 510 usable addresses, so it is sufficient.
- Selected subnet: `10.20.0.0/23`.

**Main campus laboratories**

- Endpoints: 120
- Gateway: 1
- Required assignable addresses: 121
- A /26 has 62 usable addresses, so it is too small.
- A /25 has 126 usable addresses, so it is sufficient.
- Selected subnet: `10.20.2.0/25`.

**Satellite examination office**

- Endpoints: 10
- Gateway: 1
- Required assignable addresses: 11
- A /29 has 6 usable addresses, so it is too small.
- A /28 has 14 usable addresses, so it is sufficient.
- Selected subnet: `10.20.5.64/28`.

## 3. Allocation order and address boundaries

Subnets are allocated largest-first. Each next network begins at the next available address that is correctly aligned to its block size.

| Order | Network | Prefix | Block size | Address span |
|---:|---|---:|---:|---|
| 1 | Main students | /23 | 512 | `10.20.0.0–10.20.1.255` |
| 2 | Main laboratories | /25 | 128 | `10.20.2.0–10.20.2.127` |
| 3 | Main guest Wi-Fi | /25 | 128 | `10.20.2.128–10.20.2.255` |
| 4 | Main staff | /26 | 64 | `10.20.3.0–10.20.3.63` |
| 5 | Main CCTV | /26 | 64 | `10.20.3.64–10.20.3.127` |
| 6 | Main examination | /27 | 32 | `10.20.3.128–10.20.3.159` |
| 7 | Satellite students | /25 | 128 | `10.20.4.0–10.20.4.127` |
| 8 | Satellite laboratories | /26 | 64 | `10.20.4.128–10.20.4.191` |
| 9 | Satellite guest Wi-Fi | /26 | 64 | `10.20.4.192–10.20.4.255` |
| 10 | Satellite staff | /27 | 32 | `10.20.5.0–10.20.5.31` |
| 11 | Satellite CCTV | /27 | 32 | `10.20.5.32–10.20.5.63` |
| 12 | Satellite examination | /28 | 16 | `10.20.5.64–10.20.5.79` |

The allocations are contiguous where possible, correctly aligned, and do not overlap. The unused portion of `10.20.0.0/16` remains available for future expansion.

## 4. Subnet-by-subnet calculations

| Network | Network address | Prefix / mask | First usable (gateway) | Last usable | Broadcast |
|---|---|---|---|---|---|
| Main students | `10.20.0.0` | /23 · `255.255.254.0` | `10.20.0.1` | `10.20.1.254` | `10.20.1.255` |
| Main laboratories | `10.20.2.0` | /25 · `255.255.255.128` | `10.20.2.1` | `10.20.2.126` | `10.20.2.127` |
| Main guest Wi-Fi | `10.20.2.128` | /25 · `255.255.255.128` | `10.20.2.129` | `10.20.2.254` | `10.20.2.255` |
| Main staff | `10.20.3.0` | /26 · `255.255.255.192` | `10.20.3.1` | `10.20.3.62` | `10.20.3.63` |
| Main CCTV | `10.20.3.64` | /26 · `255.255.255.192` | `10.20.3.65` | `10.20.3.126` | `10.20.3.127` |
| Main examination | `10.20.3.128` | /27 · `255.255.255.224` | `10.20.3.129` | `10.20.3.158` | `10.20.3.159` |
| Satellite students | `10.20.4.0` | /25 · `255.255.255.128` | `10.20.4.1` | `10.20.4.126` | `10.20.4.127` |
| Satellite laboratories | `10.20.4.128` | /26 · `255.255.255.192` | `10.20.4.129` | `10.20.4.190` | `10.20.4.191` |
| Satellite guest Wi-Fi | `10.20.4.192` | /26 · `255.255.255.192` | `10.20.4.193` | `10.20.4.254` | `10.20.4.255` |
| Satellite staff | `10.20.5.0` | /27 · `255.255.255.224` | `10.20.5.1` | `10.20.5.30` | `10.20.5.31` |
| Satellite CCTV | `10.20.5.32` | /27 · `255.255.255.224` | `10.20.5.33` | `10.20.5.62` | `10.20.5.63` |
| Satellite examination | `10.20.5.64` | /28 · `255.255.255.240` | `10.20.5.65` | `10.20.5.78` | `10.20.5.79` |

## 5. Verification

The following checks should pass:

- Each subnet's usable capacity is at least the endpoint count plus one gateway.
- Each subnet starts on a valid boundary for its prefix.
- The broadcast address is the final address in its allocated block.
- No network or broadcast address is assigned to an endpoint.
- No two allocated subnets overlap.
- Every subnet belongs to the selected private `10.20.0.0/16` address block.
- Every campus/group subnet maps to exactly one VLAN ID in the VLAN matrix.

The subnet table in `README.md` is the presentation summary; this file records the sizing and allocation reasoning behind it.

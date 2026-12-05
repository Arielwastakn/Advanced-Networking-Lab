# Campus IP Addressing Plan

**Status:** The wired networks in all three buildings and the Outdoor Common Area wireless deployment are implemented. Campus-wide indoor Wi-Fi coverage is in place and has passed client DHCP, gateway, and DNS checks. Public-web access from campus remains unresolved and is deferred for final troubleshooting. The current prototype uses the Building A `10.50.0.0/22` address space for its configured VLANs and has passed initial inter-VLAN, inter-building, and DNS tests.

## Addressing assumptions

- Campus private address block: `10.50.0.0/16`.
- Reserve `10.50.0.0/22` for Building A, `10.50.4.0/22` for Building B, `10.50.8.0/22` for Building C, and `10.50.12.0/22` for shared campus infrastructure and routed links. These are aggregate reservations for growth and route summarization, not VLAN subnets.
- The department allocation is a documented design assumption because the assignment gives building totals but does not map each room or office to a department:
  - Computer Lab A (20 PCs): Computer Science.
  - Computer Lab B (10 PCs): Business.
  - Of the remaining 10 classrooms, five are Computer Science and five are Business.
  - Of the 18 offices, five are Computer Science, five are Business, five are Administration, and three are IT.
  - Printers use a separate VLAN.
- Place Computer Lab A on Floor 1 and Computer Lab B on Floor 2. Each floor has six classrooms total (one lab and five lecture rooms) and nine offices. The 10 lecture rooms are split evenly between Computer Science and Business campuswide; the precise room-to-floor and office-to-floor department assignments can follow the final floor plan.
- Floor 1 uses three 24-port access switches and Floor 2 uses two. Assuming one FastEthernet uplink per access switch, this provides 69 and 46 endpoint ports respectively. Floor 1 needs 43 wired endpoint ports plus two indoor AP ports and one outdoor AP port (46 total); with 25% wired-endpoint growth and the same AP count, it needs about 57 ports, leaving 12 spare. Floor 2 needs 33 wired endpoint ports plus two indoor AP ports (35 total); with 25% wired-endpoint growth and the same AP count, it needs about 44 ports, leaving 2 spare.
- Use two indoor APs per floor and one outdoor AP as the initial coverage proposal. Packet Tracer does not model RF coverage realistically, so show the intended placement and coverage areas with labels and topology documentation.
- Use a 25% growth allowance for ordinary endpoint groups and 50% for IT, server, management, and sandbox groups. Building A wireless is provisioned for an estimated 50 simultaneous clients plus 25% growth.
- Subnet sizes include the default-gateway address. The gateway is the first usable address unless otherwise noted.

## Building A endpoint estimates

| Network | Current endpoints used for sizing | Growth allowance | Planned usable-host requirement, including gateway |
|---|---:|---:|---:|
| Computer Science | 30 | 25% | 39 |
| Business | 20 | 25% | 26 |
| Administration | 5 | 25% | 8 |
| IT staff | 4 (3 workstations and 1 KMS admin access device) | 50% | 7 |
| IT Sandbox | 10 assumed test devices | 50% | 16 |
| Printers | 18 | 25% | 24 |
| Servers | 7 (six specified server/NAS roles plus an internal DNS service) | 50% | 12 |
| Network management | 15 estimated infrastructure interfaces | 50% | 24 |
| Wireless clients | 50 assumed concurrent clients | 25% | 64 |
| DMZ | 2 servers | 50% | 4 (3 server addresses plus gateway) |

For each network, choose the smallest subnet where `2^host_bits - 2` is at least the planned usable-host requirement. The prefix is `32 - host_bits`.

## Building A VLSM table

| VLAN | Department / purpose | Network address | Prefix | Subnet mask | Default gateway | Usable host range | Broadcast |
|---:|---|---|---:|---|---|---|---|
| 90 | Building A wireless clients | `10.50.0.0` | `/25` | `255.255.255.128` | `10.50.0.1` | `10.50.0.1` - `10.50.0.126` | `10.50.0.127` |
| 10 | Computer Science | `10.50.0.128` | `/26` | `255.255.255.192` | `10.50.0.129` | `10.50.0.129` - `10.50.0.190` | `10.50.0.191` |
| 20 | Business | `10.50.0.192` | `/27` | `255.255.255.224` | `10.50.0.193` | `10.50.0.193` - `10.50.0.222` | `10.50.0.223` |
| 70 | Printers | `10.50.0.224` | `/27` | `255.255.255.224` | `10.50.0.225` | `10.50.0.225` - `10.50.0.254` | `10.50.0.255` |
| 50 | IT Sandbox | `10.50.1.0` | `/27` | `255.255.255.224` | `10.50.1.1` | `10.50.1.1` - `10.50.1.30` | `10.50.1.31` |
| 80 | Network management | `10.50.1.32` | `/27` | `255.255.255.224` | `10.50.1.33` | `10.50.1.33` - `10.50.1.62` | `10.50.1.63` |
| 30 | Administration | `10.50.1.64` | `/28` | `255.255.255.240` | `10.50.1.65` | `10.50.1.65` - `10.50.1.78` | `10.50.1.79` |
| 40 | IT staff | `10.50.1.80` | `/28` | `255.255.255.240` | `10.50.1.81` | `10.50.1.81` - `10.50.1.94` | `10.50.1.95` |
| 60 | Internal servers | `10.50.1.96` | `/28` | `255.255.255.240` | `10.50.1.97` | `10.50.1.97` - `10.50.1.110` | `10.50.1.111` |
| 150 | DMZ (firewall interface is gateway) | `10.50.1.112` | `/29` | `255.255.255.248` | `10.50.1.113` | `10.50.1.113` - `10.50.1.118` | `10.50.1.119` |

The listed subnets are non-overlapping and all fall within the Building A aggregate `10.50.0.0/22`.

## Building B endpoint estimates

Building B uses the `10.50.4.0/22` aggregate. The rubric does not assign rooms or offices to departments, so use these working assumptions:

- Put Computer Lab C and four lecture rooms on Floor 1; put the other five lecture rooms on Floor 2.
- Put seven faculty/staff offices on each floor.
- Assign Computer Lab C, four lecture rooms, and seven offices to Engineering. Assign the remaining five lecture rooms and seven offices to Mathematics and Science.
- Use a separate VLAN for office printers. The campus-wide wireless requirement is addressed in the wireless plan below.

| Network | Current endpoints used for sizing | Growth allowance | Planned usable-host requirement, including gateway |
|---|---:|---:|---:|
| Engineering | 26 (15 lab PCs, 4 lecture PCs, 7 office workstations) | 25% | 34 |
| Mathematics and Science | 12 (5 lecture PCs, 7 office workstations) | 25% | 16 |
| Printers | 14 | 25% | 19 |
| Wireless clients | 50 assumed concurrent clients | 25% | 64 |

This layout has 33 wired endpoints on Floor 1 and 19 on Floor 2, for 52 total wired endpoints.

## Building B VLSM table

| VLAN | Department / purpose | Network address | Prefix | Subnet mask | Default gateway | Usable host range | Broadcast |
|---:|---|---|---:|---|---|---|---|
| 110 | Engineering | `10.50.4.0` | `/26` | `255.255.255.192` | `10.50.4.1` | `10.50.4.1` - `10.50.4.62` | `10.50.4.63` |
| 120 | Mathematics and Science | `10.50.4.64` | `/27` | `255.255.255.224` | `10.50.4.65` | `10.50.4.65` - `10.50.4.94` | `10.50.4.95` |
| 170 | Printers | `10.50.4.96` | `/27` | `255.255.255.224` | `10.50.4.97` | `10.50.4.97` - `10.50.4.126` | `10.50.4.127` |
| 90 | Wireless clients | `10.50.4.128` | `/25` | `255.255.255.128` | `10.50.4.129` | `10.50.4.129` - `10.50.4.254` | `10.50.4.255` |

These endpoint subnets do not overlap and fall within the Building B aggregate. The wireless subnet is sized for the campus-wide wireless requirement.

For the current DHCP setup, reserve `10.50.4.1` - `10.50.4.10` in Engineering and `10.50.4.65` - `10.50.4.70` in Mathematics and Science. DHCP clients use `10.50.4.11` - `10.50.4.62` and `10.50.4.71` - `10.50.4.94`, respectively. Assign the 14 printers static addresses `10.50.4.98` - `10.50.4.111`, with gateway `10.50.4.97`.

## Building B switch layout and verification

The Floor 1 closet contains `Central_Switch_Building_B` and two access switches. The Floor 2 closet contains one access switch. Router_B provides the department and printer VLAN gateways. Use this access-port map:

| Switch | Ports | Assignment |
|---|---|---|
| `BLDGB-F1-SW1` | Fa0/1 | Trunk to central switch |
| `BLDGB-F1-SW1` | Fa0/2 - Fa0/16 | Lab C PCs 01 - 15, VLAN 110 |
| `BLDGB-F1-SW1` | Fa0/17 - Fa0/20 | Engineering lecture PCs 01 - 04, VLAN 110 |
| `BLDGB-F1-SW1` | Fa0/21 - Fa0/24 | Engineering office PCs 01 - 04, VLAN 110 |
| `BLDGB-F1-SW2` | Fa0/1 | Trunk to central switch |
| `BLDGB-F1-SW2` | Fa0/2 - Fa0/4 | Engineering office PCs 05 - 07, VLAN 110 |
| `BLDGB-F1-SW2` | Fa0/5 - Fa0/11 | Printers 01 - 07, VLAN 170 |
| `BLDGB-F2-SW1` | Fa0/1 | Trunk to central switch |
| `BLDGB-F2-SW1` | Fa0/2 - Fa0/6 | Math & Science lecture PCs 01 - 05, VLAN 120 |
| `BLDGB-F2-SW1` | Fa0/7 - Fa0/13 | Math & Science office PCs 01 - 07, VLAN 120 |
| `BLDGB-F2-SW1` | Fa0/14 - Fa0/20 | Printers 08 - 14, VLAN 170 |

Central switch Fa0/1 - Fa0/3 are trunks to the access switches; Fa0/4 is the trunk to Router_B. The unused Gi0/1 trunk configuration on access switches is not part of this port map.

Router_B also provides wireless VLAN 90 (`10.50.4.128/25`, gateway `10.50.4.129`) and DHCP with campus DNS. The Outdoor Common Area AP is connected to Central_Switch_Building_B Fa0/5, an access port in VLAN 90. Building B indoor standalone APs use `BLDGB-F1-SW2` Fa0/12 and `BLDGB-F2-SW1` Fa0/21, also in VLAN 90. Initial wired validation passed: Engineering DHCP assigned `10.50.4.11` with gateway `10.50.4.1`; Math & Science DHCP assigned `10.50.4.71` with gateway `10.50.4.65`; both clients pinged their gateways; inter-VLAN ping between the departments succeeded; and an Engineering client reached printer `10.50.4.98`. Outdoor and both-floor wireless clients reached the Building B gateway and campus DNS.

## Building C endpoint and VLAN plan

Building C uses the `10.50.8.0/22` aggregate. The assignment specifies eight classrooms and eleven faculty/staff offices across two floors, with one networked computer per classroom and one workstation plus one printer per office. Use four classrooms per floor, five offices on Floor 1, and six on Floor 2. As a working department split, assign four classrooms and six offices to Humanities; assign four classrooms and five offices to Arts and Communication. Each department therefore has four classroom PCs plus its assigned office workstations. This gives Floor 1 fourteen wired endpoints and Floor 2 sixteen, including printers.

| VLAN | Department / purpose | Current endpoints | Growth allowance | Planned usable-host requirement, including gateway |
|---:|---|---:|---:|---:|
| 130 | Humanities | 10 PCs | 25% | 14 |
| 140 | Arts and Communication | 9 PCs | 25% | 13 |
| 180 | Printers | 11 printers | 25% | 15 |
| 90 | Wireless clients | 50 assumed concurrent clients | 25% | 64 |

## Building C VLSM table

| VLAN | Department / purpose | Network address | Prefix | Subnet mask | Default gateway | Usable host range | Broadcast |
|---:|---|---|---:|---|---|---|---|
| 130 | Humanities | `10.50.8.0` | `/28` | `255.255.255.240` | `10.50.8.1` | `10.50.8.1` - `10.50.8.14` | `10.50.8.15` |
| 140 | Arts and Communication | `10.50.8.16` | `/28` | `255.255.255.240` | `10.50.8.17` | `10.50.8.17` - `10.50.8.30` | `10.50.8.31` |
| 180 | Printers | `10.50.8.32` | `/27` | `255.255.255.224` | `10.50.8.33` | `10.50.8.33` - `10.50.8.62` | `10.50.8.63` |
| 90 | Wireless clients | `10.50.8.128` | `/25` | `255.255.255.128` | `10.50.8.129` | `10.50.8.129` - `10.50.8.254` | `10.50.8.255` |

Use DHCP for the 19 classroom and office computers, excluding each department gateway. Assign the 11 printers static addresses `10.50.8.34` - `10.50.8.44`. The building topology should use one central 2960 switch, one 2960 access switch per floor, and a 2911 Router_C. Connect both floor switches to the central switch with trunks, Router_C G0/0 to the central switch as a VLAN trunk, and Router_C G0/1 as a routed link to Campus_Core.

The Building C infrastructure is in place: VLANs 90, 130, 140, and 180 are active on the central and floor switches; Router_C provides all four VLAN gateways and DHCP pools; and the `10.50.12.4/30` routed link to Campus_Core is running OSPF area 0. Router_B and Router_C have learned the Building C and campus routes, including the default route. Standalone APs use `BLDGC-F1-SW1` Fa0/16 and `BLDGC-F2-SW1` Fa0/18 as access ports in VLAN 90. Both floor test clients received Building C wireless addresses and passed local gateway/DNS validation.

| Access switch | Ports | Assignment |
|---|---|---|
| `BLDGC-F1-SW1` | Fa0/1 | Trunk to central switch |
| `BLDGC-F1-SW1` | Fa0/2 - Fa0/3 | Humanities classroom PCs 01 - 02, VLAN 130 |
| `BLDGC-F1-SW1` | Fa0/4 - Fa0/5 | Arts and Communication classroom PCs 01 - 02, VLAN 140 |
| `BLDGC-F1-SW1` | Fa0/6 - Fa0/8 | Humanities office workstations 01 - 03, VLAN 130 |
| `BLDGC-F1-SW1` | Fa0/9 - Fa0/10 | Arts and Communication office workstations 01 - 02, VLAN 140 |
| `BLDGC-F1-SW1` | Fa0/11 - Fa0/15 | Printers 01 - 05, VLAN 180 |
| `BLDGC-F2-SW1` | Fa0/1 | Trunk to central switch |
| `BLDGC-F2-SW1` | Fa0/2 - Fa0/3 | Humanities classroom PCs 03 - 04, VLAN 130 |
| `BLDGC-F2-SW1` | Fa0/4 - Fa0/5 | Arts and Communication classroom PCs 03 - 04, VLAN 140 |
| `BLDGC-F2-SW1` | Fa0/6 - Fa0/8 | Humanities office workstations 04 - 06, VLAN 130 |
| `BLDGC-F2-SW1` | Fa0/9 - Fa0/11 | Arts and Communication office workstations 03 - 05, VLAN 140 |
| `BLDGC-F2-SW1` | Fa0/12 - Fa0/17 | Printers 06 - 11, VLAN 180 |

Central_Switch_Building_C Fa0/1 and Fa0/2 are trunks to the floor switches; Fa0/4 is the trunk to Router_C G0/0. Router_C G0/1 connects as a routed link to Campus_Core Fa0/1. All 19 PCs use DHCP, and printers use static addresses `10.50.8.34` - `10.50.8.44`.

Initial validation passed: PCs from both departments reached their gateways, a Building C client reached printer `10.50.8.34` and printer `10.50.8.39`, and a Humanities client reached the Arts gateway `10.50.8.17`, the Building B gateway `10.50.4.1`, and `dns.campus.local`.

## Campus-wide wireless plan (Part 9)

The requirement specifies campus-wide coverage but no outdoor-area user count or special client devices. Use phones, tablets, and laptops as representative wireless clients; assume up to 50 concurrent clients per building with 25% growth. Keep the same `Campus-WiFi` SSID and WPA2-PSK/AES security policy on every AP. Reuse VLAN 90 locally in each building, with a different `/25` subnet per building, so wireless client VLANs are routed and not stretched between buildings. Building A uses its existing WLC and controller-managed APs; Building B and C use standalone `AccessPoint-PT` devices with the same SSID/security, locally bridged to VLAN 90. These standalone APs do not expose a management IP setting.

| Location | WLAN VLAN | Client subnet | Gateway | AP connection |
|---|---:|---|---|---|
| Building A | 90 | `10.50.0.0/25` (existing) | `10.50.0.1` | WLC APs on Floor 2; standalone AP-A-F1 uses access VLAN 90 |
| Building B | 90 | `10.50.4.128/25` | `10.50.4.129` | Standalone APs use local access ports in VLAN 90 |
| Building C | 90 | `10.50.8.128/25` | `10.50.8.129` | Standalone APs use local access ports in VLAN 90 |
| Outdoor common area | 90 | Building B's `10.50.4.128/25` | `10.50.4.129` | Standalone AP on Central_Switch_Building_B Fa0/5 |

Place at least one indoor AP on each floor of all three buildings, plus at least one outdoor AP in the common area. Building A has two controller-managed APs on Floor 2 and a standalone AP on Floor 1. Building B has one standalone AP per floor plus the outdoor AP. Building C has one standalone AP per floor. All use the common SSID and WPA2-PSK/AES policy.

Part 9 status: Indoor AP coverage exists on both floors of all three buildings, plus the Outdoor Common Area AP. Building A Floor 2 clients were validated with the common SSID, WPA2-PSK/AES, DHCP, gateway, DNS-server, and DNS-name tests. AP-A-F1's local wireless path was verified using a temporary diagnostic SSID; the AP was then restored to `Campus-WiFi` and WPA2-PSK/AES. Outdoor and Building B clients passed DHCP, gateway, and campus DNS tests; Building C clients on both floors passed local DHCP, gateway, and DNS validation. Simulated-Internet access is not yet verified: campus access to the public-side host `198.51.100.10` previously timed out and remains a required follow-up test.

## Routed-link reservations

These are point-to-point networks, not VLANs. Use `/30` links for compatibility with the Packet Tracer devices and routing configuration selected for the lab.

| Link purpose | Network address | Prefix | Subnet mask | Usable addresses | Broadcast |
|---|---|---:|---|---|---|
| Building A router to campus core | `10.50.1.120` | `/30` | `255.255.255.252` | `10.50.1.121` - `10.50.1.122` | `10.50.1.123` |
| Building A router to firewall inside interface (configured) | `10.50.1.128` | `/30` | `255.255.255.252` | `10.50.1.129` - `10.50.1.130` | `10.50.1.131` |
| Building B router to campus core | `10.50.12.0` | `/30` | `255.255.255.252` | `10.50.12.1` - `10.50.12.2` | `10.50.12.3` |
| Building C router to campus core | `10.50.12.4` | `/30` | `255.255.255.252` | `10.50.12.5` - `10.50.12.6` | `10.50.12.7` |

Campus integration is implemented. Use `10.50.1.121` on the core SVI for VLAN 100 and `10.50.1.122` on Router_A subinterface `G0/0.100`. VLAN 100 is native on the Router_A-facing trunk at Central_Switch_Building_A Fa0/1 and on Router_A `G0/0.100`; VLANs 10–90 remain tagged on that trunk. The Central A-to-core link uses access VLAN 100. Use `10.50.12.1` on the core routed `G0/1` and `10.50.12.2` on Router_B routed `G0/1`. Building C uses `10.50.12.5` on Campus_Core Fa0/1 and `10.50.12.6` on Router_C G0/1. OSPF area 0 is configured between Router_A, Campus_Core, Router_B, and Router_C; Router_A originates its existing default route toward the ASA. Verified OSPF neighbors are `FULL`, and all three building routers learn campus routes and the OSPF default route. From Building B, the Building A gateway `10.50.0.129` replied 4/4; DNS server `10.50.1.98` replied 4/4 on repeat (initial ping was 3/4), and `ping dns.campus.local` resolved to `10.50.1.98` with 4/4 replies. From Building C, both department gateways, the Building B gateway `10.50.4.1`, and `dns.campus.local` were reachable.

## Static and dynamic address policy

- Use static addresses or reservations for router, switch, firewall, IDS/IPS, UPS, AP management, and server interfaces.
- Use DHCP for client workstations, lab computers, and wireless clients.
- Exclude each subnet's gateway and statically assigned range from DHCP. Record the final DHCP ranges after device addresses are assigned.
- The DMZ web and proxy servers use static private addresses; Internet publication should use firewall NAT rather than placing internal addresses directly on the Internet.

## Subnet calculation worksheet

For endpoint VLANs, calculate the required usable addresses as `ceil(current endpoints × (1 + growth allowance)) + 1 gateway`. Choose the smallest host-bit count `h` for which `2^h - 2` meets that requirement; the prefix is `32 - h`. The VLSM tables above provide the resulting network address, mask, gateway, usable range, and broadcast address.

### Building A

| VLAN | Purpose | Current endpoints | Growth | Required usable addresses | Host bits and capacity | Selected prefix |
|---:|---|---:|---:|---:|---|---:|
| 10 | Computer Science | 30 | 25% | 39 | 6 bits: 62 usable | `/26` |
| 20 | Business | 20 | 25% | 26 | 5 bits: 30 usable | `/27` |
| 30 | Administration | 5 | 25% | 8 | 4 bits: 14 usable | `/28` |
| 40 | IT staff | 4 | 50% | 7 | 4 bits: 14 usable | `/28` |
| 50 | IT Sandbox | 10 assumed | 50% | 16 | 5 bits: 30 usable | `/27` |
| 60 | Internal servers | 7 | 50% | 12 | 4 bits: 14 usable | `/28` |
| 70 | Printers | 18 | 25% | 24 | 5 bits: 30 usable | `/27` |
| 80 | Network management | 15 estimated | 50% | 24 | 5 bits: 30 usable | `/27` |
| 90 | Wireless clients | 50 concurrent assumed | 25% | 64 | 7 bits: 126 usable | `/25` |
| 150 | DMZ | 2 servers | 50% | 4 (3 server addresses plus gateway) | 3 bits: 6 usable | `/29` |

### Building B

| VLAN | Purpose | Current endpoints | Growth | Required usable addresses | Host bits and capacity | Selected prefix |
|---:|---|---:|---:|---:|---|---:|
| 110 | Engineering | 26 | 25% | 34 | 6 bits: 62 usable | `/26` |
| 120 | Mathematics and Science | 12 | 25% | 16 | 5 bits: 30 usable | `/27` |
| 170 | Printers | 14 | 25% | 19 | 5 bits: 30 usable | `/27` |
| 90 | Wireless clients | 50 concurrent assumed | 25% | 64 | 7 bits: 126 usable | `/25` |

### Building C

| VLAN | Purpose | Current endpoints | Growth | Required usable addresses | Host bits and capacity | Selected prefix |
|---:|---|---:|---:|---:|---|---:|
| 130 | Humanities | 10 | 25% | 14 | 4 bits: 14 usable | `/28` |
| 140 | Arts and Communication | 9 | 25% | 13 | 4 bits: 14 usable | `/28` |
| 180 | Printers | 11 | 25% | 15 | 5 bits: 30 usable | `/27` |
| 90 | Wireless clients | 50 concurrent assumed | 25% | 64 | 7 bits: 126 usable | `/25` |

### Routed and simulated-provider networks

Each `/30` point-to-point link requires two usable interface addresses, so it uses 2 host bits and provides exactly 2 usable addresses. The routed-link table above lists each link's network, mask, endpoints, and broadcast address. The ISP transit `203.0.113.0/30` uses `203.0.113.1` and `203.0.113.2`. The simulated public service network is `198.51.100.0/24` (gateway `198.51.100.1`, web host `198.51.100.10`); it is an instructor/lab-provided external segment, not part of the campus private address plan.

The endpoint subnets above do not overlap within their reserved building aggregates. This plan keeps VLAN 100 for the documented core/transit path and proposes VLAN 150 for the DMZ; the DMZ subnet is `10.50.1.112/29` with gateway `10.50.1.113`. Observed `Central_Switch_Building_A` output identifies VLAN 100 as `CAMPUS_CORE` and shows no VLAN 150. The ASA output shows `Vlan100` unassigned/admin-down, with no active DMZ interface confirmed. Locate the actual DMZ/ASA connection before configuring VLAN 150; it may attach through a different switch or directly to the firewall.

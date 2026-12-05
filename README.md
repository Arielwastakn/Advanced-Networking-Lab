# Advanced Networking Campus LAN

This repository documents a Cisco Packet Tracer campus network for three academic buildings, an outdoor common area, shared campus services, and a simulated ISP/Internet edge. It includes the addressing plan, design decisions made with GitHub Copilot, configuration notes, and a validation record.

## Design summary

- **Buildings and routing:** Building A, B, and C each have a local router and access switching. A campus core connects the buildings. OSPF area 0 provides inter-building routes; the campus edge advertises the default route toward the buildings.
- **Switching and VLANs:** Department, administration, IT, sandbox, server, printer, management, and wireless traffic are separated into VLANs. See [ip-addressing.md](./ip-addressing.md) for all VLAN/subnet assignments, host calculations, gateways, and port plans.
- **Addressing:** Private campus allocations use `10.50.0.0/16`, with `/22` building reservations. Department networks use VLSM; point-to-point router links use `/30`.
- **Wireless:** The common SSID is `Campus-WiFi` with WPA2-PSK/AES. AP coverage is planned on both floors of all three buildings and in the outdoor common area. Wireless VLAN 90 uses a separate `/25` per building, with local DHCP and routing.
- **Internet edge and DMZ:** An ASA/firewall connects the campus edge to the simulated ISP. The private DMZ is planned on VLAN 150 at `10.50.1.112/29`; the simulated public service host is `198.51.100.10`. Campus-to-public-host access is unresolved and must not be reported as passing.
- **Security:** VLAN separation, firewall/NAT policy, and restricted sandbox/administrative access are part of the design. Negative-policy tests still need evidence where marked in [verification.md](./verification.md).

## VLAN overview

| Building | VLANs and purposes |
|---|---|
| A | 10 Computer Science; 20 Business; 30 Administration; 40 IT; 50 IT Sandbox; 60 servers; 70 printers; 80 management; 90 wireless; 100 core transit; 150 DMZ |
| B | 110 Engineering; 120 Mathematics and Science; 170 printers; 90 wireless |
| C | 130 Humanities; 140 Arts and Communication; 180 printers; 90 wireless |

**Configuration check needed:** The plan reserves VLAN 100 for Building A's core/transit path and proposes VLAN 150 for the DMZ. The observed `Central_Switch_Building_A` output shows VLAN 100 as `CAMPUS_CORE` and no VLAN 150. The ASA output shows `Vlan100` unassigned/admin-down, so an active DMZ has not been confirmed. Locate the DMZ's actual ASA/switch connection before configuring VLAN 150.

## Project files

- [ip-addressing.md](./ip-addressing.md) — VLSM plans, calculations, port plans, and current addressing caveats.
- [copilot-design-log.md](./copilot-design-log.md) — meaningful Copilot interactions, decisions, and technical reasons.
- [verification.md](./verification.md) — test matrix, observed results, and remaining evidence.
- [config-excerpts.md](./config-excerpts.md) — known configuration excerpts and settings to verify against the saved project.
- [evidence/README.md](./evidence/README.md) — screenshot capture checklist.

## Submission status

The wireless deployment and several DHCP, gateway, DNS, and inter-building checks are documented. The DMZ interface, simulated-Internet access, and several required security-policy tests are not yet verified. The current Packet Tracer project is `ADVANCE NETWORKING FINAL PROJECT FINALLY.pkt`; include it in the repository/submission if permitted by course file-size rules. The existing `image.png` also needs to be checked and given a meaningful evidence filename/caption before submission.

Do not commit passwords, wireless passphrases, API keys, access tokens, or other credentials. Change any credential that was accidentally written into a local project file before publishing the repository.
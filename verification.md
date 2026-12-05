# Connectivity and Validation Record

This record distinguishes prior reported results from tests still requiring a fresh run or screenshot. A test is not submission-ready until its Packet Tracer evidence is saved under `evidence/` and identified in the last column. Do not mark a test PASS based only on an expected design outcome.

## Test matrix

| ID | Required test | Source → destination | Result so far | Evidence to capture / notes |
|---|---|---|---|---|
| T01 | Department workstation → local default gateway | Building B Engineering client `10.50.4.11` → `10.50.4.1`; Math & Science client `10.50.4.71` → `10.50.4.65` | **PASS reported**; both gateway pings succeeded | Capture client IP config and successful ping; `evidence/T01-department-gateways.png` |
| T02 | Department workstation → permitted device in another building | Building B client → Building A gateway `10.50.0.129`; Building C client → Building B gateway `10.50.4.1` | **PASS reported**; Building B→A was 4/4, Building C reachability reported | Capture one routed test from each building if time allows; `evidence/T02-interbuilding.png` |
| T03 | Department workstation → permitted campus server | Building B Engineering client → DNS server `10.50.1.98` | **PASS reported**; repeat ping was 4/4 | Capture ping and, if possible, hostname lookup; `evidence/T03-campus-dns-server.png` |
| T04 | Wireless client → wireless gateway | B outdoor/F1/F2 clients, C F1/F2 clients, and A F2 clients → local wireless gateway | **PASS reported** for B, C, outdoor, and A F2. A F1 local path passed with a temporary diagnostic SSID; shared-SSID association was not conclusively isolated because the client roamed. | Capture DHCP details and gateway ping for representative floors; `evidence/T04-wireless-gateways.png` |
| T05 | Wireless client → campus server | Wireless clients → `10.50.1.98` / `dns.campus.local` | **PASS reported** for Building B/outdoor, Building C, and Building A F2 | Capture a wireless client resolving and reaching campus DNS; `evidence/T05-wireless-campus-service.png` |
| T06 | Wireless client → simulated Internet | Wireless client → `198.51.100.10` | **NOT VERIFIED; prior campus web/ping attempt timed out** | Run browser and ping from one wireless client; preserve failure output if still failing. Do not claim completion. `evidence/T06-wireless-internet.png` |
| T07 | Administrative workstation → permitted server-room device | Admin workstation → instructor-approved server-room host | **NOT VERIFIED in the available project notes** | Run and capture the allowed connection; record exact source/destination. `evidence/T07-admin-to-server.png` |
| T08 | IT workstation → permitted infrastructure device | IT workstation → approved router/switch management address | **NOT VERIFIED in the available project notes** | Run only the authorized management test and capture the result. `evidence/T08-it-to-infrastructure.png` |
| T09 | Internal workstation → Internet | Internal workstation → `198.51.100.10` (HTTP/ping as required) | **NOT VERIFIED; public-side access remains unresolved** | Capture the actual result after the wireless test; `evidence/T09-internal-internet.png` |
| T10 | External Internet host → public DMZ Web server | Simulated external host → published DMZ service | **NOT VERIFIED**; confirm which public IP/port maps to the private DMZ server | Capture successful HTTP access and the relevant NAT/public mapping; `evidence/T10-external-to-dmz.png` |
| T11 | External Internet host → internal workstation must fail | Simulated external host → internal client | **NOT VERIFIED** | Capture the blocked attempt and the firewall/NAT policy that prevents unsolicited inbound access; `evidence/T11-external-blocked.png` |
| T12 | IT Sandbox → prohibited administrative resource must fail | Sandbox client → protected admin host | **NOT VERIFIED** | Capture the failed attempt and the ACL/security policy responsible; `evidence/T12-sandbox-block.png` |
| T13 | Appropriate inter-building routing / OSPF | Routers and clients across A/B/C | **PASS reported**; OSPF neighbors were FULL and routes learned; inter-building gateways reachable | Capture `show ip ospf neighbor`, `show ip route`, and a client ping; `evidence/T13-ospf-routing.png` |
| T14 | DHCP assignment | Wired and wireless clients in A/B/C | **PASS reported** for B departments and B/C wireless; Building C wired clients also used DHCP | Capture `ipconfig /all` (or Packet Tracer equivalent) with address, mask, gateway, and DNS; `evidence/T14-dhcp.png` |
| T15 | DNS / hostname resolution | Client → `dns.campus.local` | **PASS reported**; Building B resolved to `10.50.1.98` and received 4/4 replies; Building C resolution also reported | Capture lookup and connectivity; `evidence/T15-dns.png` |

## Security-failure interpretation

T11 and T12 are supposed to fail only if the intended policy blocks them. Record the source, destination, observed failure, and matching firewall/ACL rule. A timeout alone is not sufficient proof of correct security behavior; verify that the permitted path works and that the specific deny rule is responsible.

## Evidence status

No named Packet Tracer screenshots were available in the evidence folder when this document was prepared. The test-specific filenames above are a capture checklist, not claims that those files already exist. Save readable screenshots without credentials or passphrases. The loose `image.png` in the project root needs to be inspected and renamed/captioned if it is relevant evidence.
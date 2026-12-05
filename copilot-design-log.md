# GitHub Copilot Design Log

The prompts below are reconstructed from the project conversation; wording is paraphrased where the original message is not available verbatim. Confirm or refine the wording before submission. No passwords or wireless passphrases are recorded here.

## Interaction 1 — Building A switching and router choice

- **Prompt:** “For Building A, should I start with the router and switches, and about how many do I need per floor?”
- **Copilot recommendation:** Plan access switching by floor and use a router to provide the required VLAN gateways/routing; size switch ports against endpoints and growth.
- **Decision:** Accepted with the project’s floor-by-floor port plan.
- **Technical reason:** Floor-based access switches simplify cabling and port mapping, while the router/core design supports separate department subnets and routed campus connectivity.

## Interaction 2 — 2960 and 2911 compatibility

- **Prompt:** “Does the central switch 2960 work well with a 2911 router?”
- **Copilot recommendation:** They can work together; the 2960 is a Layer 2 switch and the 2911 can route VLANs using 802.1Q subinterfaces (router-on-a-stick) when the switch-router link is configured as a trunk.
- **Decision:** Accepted, subject to correct trunk, VLAN, and subinterface configuration.
- **Technical reason:** The router supplies Layer 3 gateways while the 2960 handles VLAN switching; device compatibility alone does not configure those links.

## Interaction 3 — Outdoor common-area wireless assumptions

- **Prompt:** The assignment has no outdoor-area client description; can phones and laptops be assumed, and should the outdoor AP be done before indoor AP coverage?
- **Copilot recommendation:** Treat phones/tablets/laptops as representative clients, connect an outdoor AP to nearby switching, and use the same campus SSID/security as indoor APs.
- **Decision:** Accepted; Building B was selected as the nearest connection point for the Outdoor Common Area AP.
- **Technical reason:** This makes the unprovided client profile explicit and gives the outdoor AP a local wired path without introducing a separate wireless policy.

## Interaction 4 — Correcting the Building C wireless subnet

- **Prompt:** After the proposed Building C address `10.50.8.65/25` was rejected as overlapping, what subnet should be used?
- **Copilot recommendation:** The initial `/25` suggestion was invalid: `/25` network boundaries in this range are `.0` and `.128`, not `.64`. Use `10.50.8.128/25` with gateway `10.50.8.129`.
- **Decision:** Modified the earlier recommendation and accepted the corrected subnet; the router, DHCP pool, and OSPF network statement were updated accordingly.
- **Technical reason:** A `/25` has a 128-address block size. `10.50.8.64/25` is not a valid network boundary and would overlap the existing Building C subnet; `.128/25` is valid and non-overlapping.

## Interaction 5 — Isolating Building A Floor 1 AP behavior

- **Prompt:** A Building A Floor 1 tablet using the shared SSID obtained a Building B lease/gateway. How can the local AP path be checked without changing the campus design?
- **Copilot recommendation:** Temporarily give the Floor 1 AP a diagnostic SSID, test its DHCP/gateway path, then restore the common campus SSID and security settings.
- **Decision:** Accepted as a temporary diagnostic only; the AP was restored to `Campus-WiFi` with WPA2-PSK/AES.
- **Technical reason:** The isolated test showed that the local AP/VLAN path worked, while avoiding a permanent SSID change that would violate the shared-SSID requirement. Packet Tracer's same-SSID client selection can still roam to another AP, so the final local association needs clear evidence.

## Interaction 6 — Prioritizing remaining work

- **Prompt:** With the deadline approaching, should the work proceed from the outdoor AP to indoor coverage and then troubleshoot remaining issues?
- **Copilot recommendation:** Complete AP coverage and client DHCP/gateway/service tests first, then return to simulated-Internet troubleshooting.
- **Decision:** Accepted for the wireless phase; the user later chose to defer the unresolved ping/web issue and prioritize the repository and submission documents with about 2.5 hours remaining.
- **Technical reason:** The wireless coverage and local-service requirements were a defined project section, while a complete repository and validation record are also explicit submission requirements. The Internet test remains openly marked unresolved rather than being claimed as a pass.
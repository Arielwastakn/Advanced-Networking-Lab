# Configuration Excerpts

These are concise configuration facts/excerpts transcribed from the project notes, not complete device backups. Compare them with the saved Packet Tracer file before submission. Export sanitized running configurations if the instructor requires verbatim configuration evidence. Never include a wireless key or other secret.

## Wireless routing and DHCP

Building B uses wireless VLAN 90, subnet `10.50.4.128/25`, gateway `10.50.4.129`, and campus DNS `10.50.1.98`.

```text
interface GigabitEthernet0/0.90
 encapsulation dot1Q 90
 ip address 10.50.4.129 255.255.255.128

ip dhcp pool B_WIRELESS
 network 10.50.4.128 255.255.255.128
 default-router 10.50.4.129
 dns-server 10.50.1.98
```

Building C uses wireless VLAN 90, subnet `10.50.8.128/25`, gateway `10.50.8.129`, and campus DNS `10.50.1.98`.

```text
interface GigabitEthernet0/0.90
 encapsulation dot1Q 90
 ip address 10.50.8.129 255.255.255.128

ip dhcp pool C_WIRELESS
 network 10.50.8.128 255.255.255.128
 default-router 10.50.8.129
 dns-server 10.50.1.98

router ospf 1
 network 10.50.8.128 0.0.0.127 area 0
```

Confirm the actual OSPF process number and exact running configuration on Router_C before treating this as a verbatim export.

## AP access ports

The AP ports are documented as access ports in VLAN 90:

| Location | Switch port |
|---|---|
| Building A Floor 1 | `BLDGA-F1-SW3 Fa0/24` |
| Building B Outdoor Common Area | `Central_Switch_Building_B Fa0/5` |
| Building B Floor 1 | `BLDGB-F1-SW2 Fa0/12` |
| Building B Floor 2 | `BLDGB-F2-SW1 Fa0/21` |
| Building C Floor 1 | `BLDGC-F1-SW1 Fa0/16` |
| Building C Floor 2 | `BLDGC-F2-SW1 Fa0/18` |

All APs are intended to use SSID `Campus-WiFi` and WPA2-PSK/AES. Do not publish the PSK.

## Routing and consistency checks

- OSPF area 0 connects Router_A, Campus_Core, Router_B, and Router_C; project notes report FULL adjacencies and learned campus routes.
- Private `/30` links: A-to-core `10.50.1.120/30`; A-to-firewall-inside `10.50.1.128/30`; B-to-core `10.50.12.0/30`; C-to-core `10.50.12.4/30`.
- ISP transit is documented as `203.0.113.0/30`; the simulated public host is `198.51.100.10`.
- **Observed on `Central_Switch_Building_A`:** `show vlan brief` lists VLAN 100 as `CAMPUS_CORE` with `Gi0/1`; VLAN 150 is absent. `show interfaces trunk` lists `Fa0/1` as an 802.1Q trunk with native VLAN 100 and VLANs 10-100 allowed; `Fa0/2`-`Fa0/7` have native VLAN 1 and VLANs 10-90 allowed; `Fa0/8` has native VLAN 80 and VLANs 80,90 allowed.
- **Planned VLAN separation:** Keep VLAN 100 for the A-to-core transit. VLAN 150 is only a proposed DMZ VLAN; locate the DMZ's actual ASA/switch connection first, then configure the correct interface, access port, and required trunk path. Do not assume VLAN 150 belongs on `Central_Switch_Building_A`.
- Public Internet access has not been validated. Do not add a successful NAT/firewall claim until an end-to-end test passes.

## ASA interface state observed

The Packet Tracer ASA `show interface ip brief` output showed `Vlan1` at `10.50.1.130` up/up and `Vlan2` at `203.0.113.2` up/up. `Vlan100` was unassigned and administratively down. Physical `Ethernet0/0` and `Ethernet0/1` were up; `Ethernet0/2`-`Ethernet0/7` were down. No active DMZ interface or VLAN 150 was confirmed. Treat the DMZ as not yet verified/configured until its intended physical connection and interface are identified.

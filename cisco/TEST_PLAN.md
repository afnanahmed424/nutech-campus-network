# Test Plan

Run these tests in Packet Tracer after pasting all configs.

## Basic checks

- `show vlan brief` on CORE1 and CORE2.
- `show interfaces trunk` on core and access switches.
- `show standby brief` on CORE1 and CORE2.
- `show ip ospf neighbor` on EDGE1, CORE1 and CORE2.
- `show ip route` on CORE1 and CORE2.
- `show ip dhcp snooping` on access switches.

## DHCP tests

- CS lab PC should get an IP from `10.20.8.0/22`.
- Library PC should get an IP from `10.20.20.0/23`.
- Admin PC should get an IP from `10.20.2.0/23`.
- Hostel PC should get an IP from `10.20.32.0/22` or `10.20.36.0/23`.
- Guest PC should get an IP from `10.20.38.0/23`.

## Connectivity tests

- CS lab PC can ping gateway `10.20.8.1`.
- CS lab PC can ping SERVER1 `10.20.0.10`.
- Library PC can ping library record `library.nutech.local`.
- Admin PC can ping SERVER1.
- Hostel PC can ping LMS/NIMS test address `10.20.0.20`.
- Guest PC can ping DNS `10.20.0.11`.
- Guest PC cannot ping Admin PC.
- Hostel PC cannot ping CCTV/NVR test address `10.20.48.10`.
- Student Wi-Fi PC cannot ping Admin PC.
- CCTV test device can reach NVR `10.20.48.10` only.

## Failover tests

- Shut CORE1 link to EDGE1. CORE2 should still route traffic.
- Shut one access uplink. The other uplink should keep the access switch online.
- Check HSRP active gateway changes when the primary core SVI is shut.
- Check NAT on EDGE1 with `show ip nat translations` after a PC pings the ISP side.

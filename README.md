# NUTECH Campus Network

Cisco Packet Tracer practice project for a complete NUTECH campus network.

This is a practice project for Computer Networks revision. It is not presented as my original semester project.

## Topology

![NUTECH campus network topology](topology.png)

## Files

- `NUTECH_NETWORK_PLAN.md` - full campus networking plan.
- `cisco/README.md` - Packet Tracer device and link guide.
- `cisco/configs/` - Cisco IOS configs for edge, core and access switches.
- `cisco/SERVER_DHCP_DNS.md` - server IP, DHCP pools and DNS records.
- `cisco/TEST_PLAN.md` - tests to run in Packet Tracer.

## Design summary

The design uses two core Layer 3 switches, HSRP gateways, OSPF to the edge router, NAT for internet access, DHCP relay to a central server, and ACLs for guest, hostel, student Wi-Fi and CCTV traffic.

Base private network: `10.20.0.0/16`.

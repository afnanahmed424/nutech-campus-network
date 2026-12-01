# NUTECH Cisco Packet Tracer Project

Practice Cisco project for a complete NUTECH campus network. It is made for Computer Networks revision and is not presented as an original semester project.

## Devices to place in Packet Tracer

- 1 router for ISP side testing: `ISP`
- 1 edge router: `EDGE1` (2911)
- 2 multilayer switches: `CORE1`, `CORE2` (3560 or 3650)
- Access switches: `ACC-CS`, `ACC-ENG`, `ACC-LIB`, `ACC-ADMIN`, `ACC-HOSTEL`, `ACC-SERVER`, `ACC-SECURITY` (2960)
- 1 server: `SERVER1` for DHCP, DNS, NIMS/LMS web test
- Test PCs: CS lab PC, Library PC, Admin PC, Hostel PC, Guest PC, CCTV camera/NVR test PC

## Links

- ISP Gi0/0 to EDGE1 Gi0/0
- EDGE1 Gi0/1 to CORE1 Gi0/1
- EDGE1 Gi0/2 to CORE2 Gi0/1
- CORE1 Gi0/2 to CORE2 Gi0/2
- CORE1/CORE2 Gi0/3-Gi0/9 to access switch Gi0/23-Gi0/24 trunks
- SERVER1 to ACC-SERVER Fa0/1
- Test PCs to their access switches

## Config order

1. Paste `configs/EDGE1.txt` on EDGE1.
2. Paste `configs/CORE1.txt` on CORE1.
3. Paste `configs/CORE2.txt` on CORE2.
4. Paste access switch configs from `configs/`.
5. Set SERVER1 IP to `10.20.0.10/24`, gateway `10.20.0.1`, DNS `10.20.0.11`.
6. Create DHCP pools on SERVER1 from `SERVER_DHCP_DNS.md`.
7. Set test PCs to DHCP and run the tests in `TEST_PLAN.md`.

## Main features

- VLANs for admin, faculty, labs, library, Wi-Fi, hostels, NEIC, CCTV and servers.
- HSRP virtual gateways on CORE1/CORE2.
- OSPF between EDGE1 and core switches.
- NAT on EDGE1 for internet access.
- DHCP relay from core SVIs to SERVER1.
- ACLs for Guest, Hostel, Student Wi-Fi and CCTV traffic.
- DHCP snooping, port security, BPDU guard and Rapid PVST+ on access switches.

# NUTECH Complete Networking Plan

Practice design for a complete campus network for National University of Technology (NUTECH), Islamabad. This is a student practice plan based on public information from the NUTECH website. It is not an official NUTECH design and it is not presented as an original semester project.

## 1. Campus facts used in this plan

- Main campus address used by NUTECH: Karnal Sher Khan Shaheed (IJP Road), Sector I-12, Islamabad.
- Main teaching units shown on the official site: NUSIT, NUSET, NUTL, NUSASH, NIVATS and NKC.
- Computing programs include BS CS, BS SE, BS AI, BS Cyber Security, BS Data Science and BS IT. Engineering programs include Civil, Mechanical, Electrical, Computer Engineering and BET Civil.
- NUTL covers technology labs. The Computer Engineering side includes a Communication, Networks and IoT lab with items such as firewall, Cisco switch, fibre optic media converters and splicing machine. Computer Science and AI labs are described as seven labs with average capacity of 45 computers each.
- Library services include KOHA ILMS, OPAC, digital library access, 40 research computer terminals and 5 discussion rooms with high-speed dual internet facility.
- ICT services include NIMS campus management system, NuLMS, HEC Digital Library access and research computing support.
- Campus facilities include student cafe with Wi-Fi, HBL bank, medical facility, faculty cafe, Alkhawarzmi Hostel for 260 residents, Girls Hostel for 85 residents, sports facility, staff canteen, transport facility, 356 CCTV cameras with control room, RFID/SVAS access systems and fire fighting system.
- NEIC provides incubation, accelerator and Venture Hive programs for startups.

Sources:
- http://www.nutech.edu.pk/
- https://nutech.edu.pk/about/administration-office/
- https://nutech.edu.pk/academic/nutl/
- https://nutech.edu.pk/service/academic-and-research-support/
- https://nutech.edu.pk/service/ilms/
- https://nutech.edu.pk/about/neic-office/
- https://nutech.edu.pk/admission/undergraduate/

## 2. Design goal

The network should support teaching, labs, research, library, hostels, administration, security, incubation and events without mixing sensitive traffic with student or guest traffic.

Main goals:

- Fast and stable internet for classes, labs, LMS, NIMS and research.
- Separate VLANs for students, faculty, admin, labs, servers, CCTV, hostels and guests.
- No single point of failure for core network, firewall, DHCP, DNS and main servers.
- Easy expansion for new labs, classrooms, hostels and Karachi Centre connectivity.
- Central monitoring by ICT so faults are found before users complain.

## 3. Overall topology

```text
ISP-1                 ISP-2
  |                     |
Edge Router-1     Edge Router-2
  |                     |
Firewall HA Pair
  |
Core Switch-1 ===== Core Switch-2
  |                     |
Distribution switches per building/block
  |
Access switches + Wi-Fi APs + lab PCs + office PCs + CCTV + printers
```

Design layers:

- Edge layer: internet links, firewall, NAT, VPN, web filtering and DDoS protection.
- Core layer: two Layer 3 core switches in the main data room.
- Distribution layer: one distribution switch or switch pair per major block.
- Access layer: classroom, lab, office and hostel access switches.
- Wireless layer: controller-based access points for classrooms, library, cafes, hostels and open areas.

## 4. Physical cabling plan

- Main data room/MDF: core switches, firewall, servers, storage, UPS, monitoring system and main patch panels.
- IDF rooms: one per building or floor group, with distribution/access switches and fiber patch panels.
- Backbone: single-mode fiber between MDF and IDF rooms. Use at least two fiber paths for important buildings.
- Horizontal cabling: Cat6A from IDF to wall outlets, access points, cameras and lab benches.
- Lab cabling: separate patch panels for lab PCs so exam/lab networks can be isolated quickly.
- Labeling: every cable, port, patch panel and switch port should have building, room, rack and port ID.
- Racks: locked racks, cable managers, blanking panels, temperature sensor and UPS-backed power.
- Power: dual power supplies for core devices, UPS for network racks, generator backup for MDF and security control room.
- Safety: fire suppression in data room, no water pipes above racks, earthing for racks and surge protection.

## 5. IP addressing plan

Private base network: `10.20.0.0/16`

| VLAN | Zone | Network | Gateway | Use |
|---:|---|---|---|---|
| 5 | Servers / Data Center | 10.20.0.0/24 | 10.20.0.1 | NIMS, NuLMS, DNS, DHCP, file, backup |
| 99 | Network Management | 10.20.1.0/24 | 10.20.1.1 | Switches, APs, firewall, NMS |
| 10 | Admin, Registrar, Finance | 10.20.2.0/23 | 10.20.2.1 | Offices, admissions, exam office |
| 20 | NUSIT Faculty | 10.20.4.0/23 | 10.20.4.1 | CS, SE, AI, Cyber, DS, IT faculty |
| 21 | NUSET Faculty | 10.20.6.0/23 | 10.20.6.1 | Civil, Mechanical, Electrical, Computer Engg faculty |
| 30 | Computing Labs | 10.20.8.0/22 | 10.20.8.1 | CS/AI labs, programming labs |
| 31 | Engineering Labs | 10.20.12.0/22 | 10.20.12.1 | EE, CEN, Civil, Mechanical lab systems |
| 40 | Classrooms | 10.20.16.0/22 | 10.20.16.1 | Smart boards, teacher PCs, classroom AP clients |
| 50 | Library | 10.20.20.0/23 | 10.20.20.1 | Research terminals, discussion rooms, OPAC/Koha clients |
| 60 | Student Wi-Fi | 10.20.24.0/21 | 10.20.24.1 | Student laptops and phones in academic areas |
| 70 | Boys Hostel | 10.20.32.0/22 | 10.20.32.1 | Alkhawarzmi Hostel users |
| 71 | Girls Hostel | 10.20.36.0/23 | 10.20.36.1 | Girls Hostel users |
| 80 | Guest / Events | 10.20.38.0/23 | 10.20.38.1 | Visitors, conferences, admission days |
| 90 | NEIC Startups | 10.20.40.0/23 | 10.20.40.1 | Incubation teams and mentors |
| 91 | NIVATS / Skills | 10.20.44.0/22 | 10.20.44.1 | Vocational and technical skills labs |
| 100 | CCTV / Security | 10.20.48.0/22 | 10.20.48.1 | 356 cameras, NVR, RFID, SVAS, control room |
| 110 | Voice / Intercom | 10.20.52.0/24 | 10.20.52.1 | IP phones and intercom |
| 120 | Printers / IoT / BMS | 10.20.53.0/24 | 10.20.53.1 | Printers, smart devices, building systems |
| 130 | Medical / Bank / Cafe POS | 10.20.54.0/23 | 10.20.54.1 | Sensitive small services, kept separate from students |

Reserved space: `10.20.42.0/23` and `10.20.56.0/23` onwards for future buildings, new labs, Karachi Centre VPN and IPv6 transition testing.

## 6. Routing and switching

- Inter-VLAN routing on core Layer 3 switches using SVIs.
- HSRP or VRRP for gateway redundancy.
- RSTP for loop prevention.
- LACP/EtherChannel for core-to-distribution links.
- OSPF Area 0 in the core if multiple routing blocks are added later. For the first phase, static default route to firewall is enough.
- QoS queues: voice and LMS/NIMS high priority, CCTV medium, student downloads lower priority.
- IPv6 readiness: core and firewall should support IPv6, but student rollout can start after IPv4 is stable.

## 7. Wi-Fi plan

SSIDs:

- `NUTECH-Student`: 802.1X login with student account.
- `NUTECH-Staff`: 802.1X login with staff account.
- `NUTECH-Guest`: captive portal with time limit.
- `NUTECH-IoT`: hidden or restricted SSID for approved devices only.

Coverage areas:

- Classrooms and lecture halls.
- Computer labs and engineering labs.
- Library reading areas and discussion rooms.
- Student cafe and faculty cafe.
- Hostels.
- NEIC and event areas.
- Sports and outdoor sitting areas.

Wi-Fi rules:

- Do an RF survey before AP placement.
- Use Wi-Fi 6 or Wi-Fi 6E access points in dense areas.
- Keep guest traffic internet-only.
- Use per-user bandwidth limits in hostels and guest network.
- Monitor AP load during class change and events.

## 8. Server and service plan

Core services in the server VLAN:

- DHCP failover pair with scopes for every VLAN.
- Internal DNS for campus systems and external DNS forwarding.
- NTP server so logs, CCTV and servers have correct time.
- Active Directory/LDAP or RADIUS for student/staff authentication.
- NIMS application and database servers.
- NuLMS server.
- File server for departments.
- Backup server with daily backup and weekly offline/offsite copy.
- Koha/OPAC library server access for campus and VPN users.
- Monitoring server for switches, APs, servers, UPS and internet links.
- Research computing/storage access for faculty and approved students.

Service rules:

- Servers should not be reachable directly from guest or hostel VLANs except approved web services.
- Admin access to servers only from management VLAN with MFA.
- Database servers should accept connections only from application servers.
- Backup network should be separate from normal student traffic.

## 9. Security plan

Firewall zones:

- Internet zone.
- DMZ zone for public web services.
- Server zone.
- Admin zone.
- Student zone.
- Hostel zone.
- CCTV/security zone.
- Guest zone.

ACL examples:

- Guest can reach internet, DHCP and DNS only.
- Hostel can reach internet, NuLMS, NIMS student portal and library web services, but not Admin or CCTV.
- Students can reach library, LMS, NIMS and internet, but not finance/admin PCs.
- Faculty can reach department file servers and LMS, but not CCTV control systems.
- CCTV cameras can talk only to NVR/control room systems.
- Bank and medical systems stay isolated; bank connectivity should use the bank's own secure link/VPN.
- Lab exam VLAN can be locked to only required servers during exams.

Switch security:

- DHCP snooping.
- Dynamic ARP inspection.
- Port security on access ports.
- 802.1X where possible.
- Disable unused ports.
- Separate management VLAN for device administration.

## 10. Area-wise networking

### Academic blocks and classrooms

- One access switch per classroom cluster.
- Teacher PC and smart board on classroom VLAN.
- Student devices on student Wi-Fi, not on teacher wired ports.
- Spare ports in each room for events and temporary setups.

### Computing labs

- Seven CS/AI labs need high-density wired switching because each lab has about 45 computers.
- Lab PCs should get IPs from DHCP reservations or fixed lab scopes.
- Lab image server should be reachable only from lab VLAN.
- During lab exams, internet can be blocked or limited by ACL.

### Engineering and NUTL labs

- Separate lab VLANs for EE, CEN, Civil and Mechanical systems.
- IoT, PLC, robotics and embedded devices should not mix with student Wi-Fi.
- Communication/Networks/IoT lab should have an isolated practice network for student experiments.
- Fiber splicing and media converter practice should stay inside the lab network, not the production backbone.

### Library

- 40 research terminals on library VLAN.
- Discussion rooms get wired ports plus Wi-Fi.
- OPAC/Koha access from campus and VPN only.
- Printing/scanning devices on printer VLAN with library staff control.

### Administration

- Registrar, admissions, finance, exam office and HR on admin VLAN.
- Exam systems get stricter ACLs and backup priority.
- Public admission counters can use guest/event network for applicants, not admin network.

### Hostels

- Boys and girls hostels get separate VLANs.
- Login-based Wi-Fi with fair-use bandwidth.
- Hostel CCTV stays on CCTV VLAN, not hostel user VLAN.
- Warden office gets admin-lite access, not full admin network.

### Security and control room

- 356 CCTV cameras need a separate CCTV VLAN and enough uplink bandwidth.
- NVR storage should be sized by camera count, resolution and retention days.
- RFID/SVAS and alarm systems should be isolated from student networks.
- Control room gets priority power and monitoring.

### Medical, bank, cafes and daycare

- Medical room systems stay private and separate.
- HBL bank should use bank-controlled connectivity; campus network should not carry bank internal traffic.
- Cafe POS and student cafe Wi-Fi are separate: POS on sensitive services VLAN, students on guest/student Wi-Fi.
- Daycare gets basic staff connectivity only.

### NEIC and events

- NEIC startups get isolated VLAN with internet and meeting-room access.
- Mentors/guests use guest SSID.
- Event streaming needs reserved bandwidth and wired connection for main stage.

### Sports and transport

- Sports areas get event Wi-Fi and CCTV coverage.
- Scoreboard/streaming points should be wired where possible.
- Transport office gets admin access; vehicle tracking, if added later, should be on IoT VLAN.

### Karachi Centre and future campus

- Connect NKC through site-to-site VPN or SD-WAN.
- Use same VLAN and security model, but separate IP block.
- Future campus should reuse this design with fiber backbone and dual core from day one.

## 11. Monitoring and operations

- ICT dashboard for internet links, core switches, APs, servers and UPS.
- Syslog and NetFlow collection for troubleshooting.
- IPAM sheet/system for every subnet, gateway, DHCP scope and static IP.
- Asset register for switches, APs, cameras, servers and UPS.
- Config backup after every change.
- Helpdesk categories: Wi-Fi, lab PC, LMS/NIMS, printer, CCTV, hostel internet.
- Monthly report: uptime, top bandwidth users, failed APs, DHCP pool usage and security alerts.

## 12. Implementation phases

1. Survey: building/floor plans, existing cables, rack locations, user counts, lab PC counts, CCTV locations.
2. Design freeze: VLANs, IP plan, SSIDs, ACL matrix and equipment list.
3. Core build: data room, firewall HA, core switches, server VLAN, DHCP/DNS/NTP.
4. Building rollout: distribution/access switches, fiber links, patch panels, labeling.
5. Wi-Fi rollout: RF survey, AP mounting, controller config, student/staff/guest SSIDs.
6. Services migration: NIMS, NuLMS, library, file servers, backup and monitoring.
7. Security hardening: ACLs, NAC, DHCP snooping, port security, VPN and MFA.
8. Testing: DHCP, DNS, inter-VLAN rules, failover, Wi-Fi roaming, CCTV recording, LMS/NIMS load.
9. Training and handover: ICT SOPs, diagrams, IPAM, passwords vault, spare equipment list.

## 13. Testing checklist

- Every VLAN gets correct DHCP IP, gateway and DNS.
- Student cannot open Admin PC.
- Guest cannot open internal servers.
- Hostel user can open NuLMS but not CCTV.
- Library terminal can open OPAC/Koha and HEC Digital Library.
- Lab exam mode blocks unwanted internet access.
- Core switch failover keeps gateways working.
- One ISP failure shifts traffic to second ISP.
- CCTV cameras record without packet loss.
- Backup restore test succeeds for NIMS/NuLMS data.
- Wi-Fi roaming works between classroom, library and cafe.

## 14. Equipment categories

- Dual edge routers or firewall HA pair.
- Two core Layer 3 switches.
- Distribution switches per building/block.
- PoE access switches for APs, cameras and phones.
- Wi-Fi 6/6E access points and controller.
- Fiber modules, patch panels, racks, UPS and cable management.
- Servers for DHCP/DNS, NIMS, NuLMS, file, backup, monitoring and library systems.
- NVR/storage for CCTV.
- Spare switches, APs, power supplies and fiber modules.

## 15. Assumptions and survey questions

This plan still needs a physical survey before real implementation. ICT should confirm:

- Exact building and floor layout.
- Current ISP links and bandwidth.
- Existing switch/AP inventory.
- Number of students, faculty and staff per block.
- Lab-wise PC count and exam requirements.
- CCTV retention requirement.
- Hostel room count and expected devices per resident.
- Whether NKC needs live integration or only VPN access.

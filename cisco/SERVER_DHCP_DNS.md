# Server Settings

Server name: `SERVER1`

- IP: `10.20.0.10`
- Mask: `255.255.255.0`
- Gateway: `10.20.0.1`
- DNS: `10.20.0.11`

## DHCP pools

Create one pool per user VLAN. Keep the first 20 addresses reserved for static devices.

| Pool | Network | Mask | Gateway | DNS |
|---|---|---|---|---|
| ADMIN | 10.20.2.0 | 255.255.254.0 | 10.20.2.1 | 10.20.0.11 |
| NUSIT_FACULTY | 10.20.4.0 | 255.255.254.0 | 10.20.4.1 | 10.20.0.11 |
| NUSET_FACULTY | 10.20.6.0 | 255.255.254.0 | 10.20.6.1 | 10.20.0.11 |
| CS_LABS | 10.20.8.0 | 255.255.252.0 | 10.20.8.1 | 10.20.0.11 |
| ENG_LABS | 10.20.12.0 | 255.255.252.0 | 10.20.12.1 | 10.20.0.11 |
| CLASSROOMS | 10.20.16.0 | 255.255.252.0 | 10.20.16.1 | 10.20.0.11 |
| LIBRARY | 10.20.20.0 | 255.255.254.0 | 10.20.20.1 | 10.20.0.11 |
| STUDENT_WIFI | 10.20.24.0 | 255.255.248.0 | 10.20.24.1 | 10.20.0.11 |
| BOYS_HOSTEL | 10.20.32.0 | 255.255.252.0 | 10.20.32.1 | 10.20.0.11 |
| GIRLS_HOSTEL | 10.20.36.0 | 255.255.254.0 | 10.20.36.1 | 10.20.0.11 |
| GUEST | 10.20.38.0 | 255.255.254.0 | 10.20.38.1 | 10.20.0.11 |
| NEIC | 10.20.40.0 | 255.255.254.0 | 10.20.40.1 | 10.20.0.11 |
| NIVATS | 10.20.44.0 | 255.255.252.0 | 10.20.44.1 | 10.20.0.11 |

## DNS records

- `nims.nutech.local` -> `10.20.0.20`
- `lms.nutech.local` -> `10.20.0.20`
- `library.nutech.local` -> `10.20.0.30`
- `dns.nutech.local` -> `10.20.0.11`

In Packet Tracer, one server can be used for DHCP and DNS testing. In a real campus, DHCP/DNS should be redundant.

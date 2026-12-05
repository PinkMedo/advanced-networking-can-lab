# IPv4 Addressing and VLAN Plan

Campus address block: `10.50.0.0/16`

The design uses VLSM so larger departments receive larger subnets and smaller departments do not waste addresses.

| VLAN | Department/Purpose | Hosts + Growth | Network | CIDR | Mask | Gateway | Usable Range | Broadcast |
|---:|---|---:|---|---:|---|---|---|---|
| 10 | Computer Science | 50 | 10.50.0.0 | /26 | 255.255.255.192 | 10.50.0.1 | 10.50.0.1–10.50.0.62 | 10.50.0.63 |
| 20 | Business | 45 | 10.50.0.64 | /26 | 255.255.255.192 | 10.50.0.65 | 10.50.0.65–10.50.0.126 | 10.50.0.127 |
| 30 | Engineering | 35 | 10.50.0.128 | /26 | 255.255.255.192 | 10.50.0.129 | 10.50.0.129–10.50.0.190 | 10.50.0.191 |
| 40 | Mathematics and Science | 30 | 10.50.0.192 | /26 | 255.255.255.192 | 10.50.0.193 | 10.50.0.193–10.50.0.254 | 10.50.0.255 |
| 50 | Humanities | 20 | 10.50.1.0 | /27 | 255.255.255.224 | 10.50.1.1 | 10.50.1.1–10.50.1.30 | 10.50.1.31 |
| 60 | Arts and Communication | 20 | 10.50.1.32 | /27 | 255.255.255.224 | 10.50.1.33 | 10.50.1.33–10.50.1.62 | 10.50.1.63 |
| 70 | Administration | 40 | 10.50.1.64 | /26 | 255.255.255.192 | 10.50.1.65 | 10.50.1.65–10.50.1.126 | 10.50.1.127 |
| 80 | IT Sandbox | 20 | 10.50.1.128 | /27 | 255.255.255.224 | 10.50.1.129 | 10.50.1.129–10.50.1.158 | 10.50.1.159 |
| 90 | Campus Servers | 20 | 10.50.1.160 | /27 | 255.255.255.224 | 10.50.1.161 | 10.50.1.161–10.50.1.190 | 10.50.1.191 |
| 100 | Wireless Clients | 200 | 10.50.2.0 | /24 | 255.255.255.0 | 10.50.2.1 | 10.50.2.1–10.50.2.254 | 10.50.2.255 |
| 110 | Network Management | 20 | 10.50.3.0 | /27 | 255.255.255.224 | 10.50.3.1 | 10.50.3.1–10.50.3.30 | 10.50.3.31 |
| DMZ | Public Services | 10 | 10.50.4.0 | /28 | 255.255.255.240 | 10.50.4.1 | 10.50.4.1–10.50.4.14 | 10.50.4.15 |

## Subnet Calculations

- `/26` provides 62 usable host addresses.
- `/27` provides 30 usable host addresses.
- `/24` provides 254 usable host addresses.
- `/28` provides 14 usable host addresses.

The first usable address in each subnet is reserved as the default gateway. Infrastructure devices use static addresses, while normal workstations and wireless clients use DHCP. All listed networks are non-overlapping.

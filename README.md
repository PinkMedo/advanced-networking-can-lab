# Advanced Networking Campus Area Network

This project designs and implements a Campus Area Network for three two-story academic buildings and an outdoor student common area.

## Campus Design

The campus includes:

- Building A: Administration and Technology
- Building B: Science and Engineering
- Building C: Humanities and Communication
- Outdoor wireless common area
- Central server room in Building A
- Internet edge and DMZ

## Major Devices

The topology includes:

- Core multilayer switch
- Six building access switches
- Firewall
- Edge router and ISP router
- Seven wireless access points
- Application, file, backup, print, NAS, IDS/IPS, web, and proxy servers

## VLAN Strategy

Separate VLANs were created for Computer Science, Business, Engineering, Mathematics and Science, Humanities, Arts and Communication, Administration, IT Sandbox, Servers, Wireless, and Network Management.

## Addressing

The campus uses the private address block `10.50.0.0/16` with VLSM subnetting. Larger departments receive larger subnets, while smaller networks use smaller prefixes.

## Routing and DHCP

The multilayer core switch provides inter-VLAN routing and DHCP services. Access switches use trunk links to carry VLAN traffic to the core.

## Wireless

All access points use the common SSID `CampusWiFi` with WPA2-PSK security. Wireless clients receive addresses from the wireless DHCP pool.

## Security and DMZ

The firewall separates the campus network, outside network, and DMZ. The DMZ contains a public web server and proxy server. Internal workstations are not intended to accept unsolicited Internet connections.

## Verification

Testing confirmed successful VLAN gateway connectivity, DHCP assignment, wireless association, wireless DHCP, and connectivity between the core and firewall. Additional ASA/NAT troubleshooting is documented in `verification.md`.

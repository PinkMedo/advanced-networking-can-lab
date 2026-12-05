# Advanced Networking Campus Area Network

This project presents a Campus Area Network for three two-story academic buildings and an outdoor student common area.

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
- ASA firewall
- Edge router and ISP router
- Seven wireless access points
- Application, file, backup, print, NAS, IDS/IPS, web, and proxy servers

## VLAN Strategy

Separate VLANs were created for Computer Science, Business, Engineering, Mathematics and Science, Humanities, Arts and Communication, Administration, IT Sandbox, Servers, Wireless, and Network Management.

## Addressing

The campus uses `10.50.0.0/16` with VLSM subnetting. Larger departments use larger subnets, while smaller departments use smaller prefixes.

## Routing and DHCP

The multilayer core switch provides inter-VLAN routing and DHCP services. Access switches use trunk links to carry VLAN traffic to the core.

## Wireless

All access points use the common SSID `CampusWiFi` with WPA2-PSK security. Wireless clients receive addresses from the wireless DHCP pool.

## Security and DMZ

The firewall separates the campus network, outside network, and DMZ. The DMZ contains a public web server and proxy server. Internal workstations are separated from the DMZ through VLANs and firewall design.

## Verification Status

DHCP, VLAN gateway connectivity, wired connectivity, wireless association, wireless DHCP, and DMZ web-server access were tested successfully. The public web server was successfully opened by a dedicated DMZ test host. ASA Internet-to-DMZ port forwarding was not fully validated in Packet Tracer.

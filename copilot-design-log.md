# GitHub Copilot Design Log

## Interaction 1: VLAN Planning

**Prompt:** Design VLANs for Computer Science, Business, Engineering, Mathematics and Science, Humanities, Arts and Communication, Administration, IT Sandbox, Servers, Wireless, and Management.

**Recommendation:** Use separate VLANs for each department and additional VLANs for servers, wireless clients, and management.

**Decision:** Accepted.

**Reason:** Separate VLANs improve security, reduce broadcast domains, and support inter-VLAN routing.

## Interaction 2: VLSM Addressing

**Prompt:** Create a VLSM addressing plan using 10.50.0.0/16.

**Recommendation:** Use /26 networks for larger departments, /27 networks for smaller departments, a /24 for wireless clients, and a /28 for the DMZ.

**Decision:** Accepted with validation.

**Reason:** The prefixes provide enough usable addresses while avoiding unnecessary /24 networks everywhere.

## Interaction 3: Wireless Design

**Prompt:** Design wireless coverage for three two-story buildings and an outdoor common area.

**Recommendation:** Use one common SSID with access points on both floors of each building and one outdoor access point.

**Decision:** Accepted.

**Reason:** A common SSID allows clients to move between coverage areas without manually selecting a different network.

## Interaction 4: Security Review

**Prompt:** Review the proposed campus design for security problems.

**Recommendation:** Separate public services into a DMZ, restrict unsolicited Internet traffic, and isolate the IT Sandbox from administrative resources.

**Decision:** Accepted.

**Reason:** Public servers should not be placed directly on internal departmental VLANs.

## Interaction 5: Firewall and NAT

**Prompt:** Develop a Packet Tracer firewall and NAT design for internal users, a DMZ, and an ISP connection.

**Recommendation:** Use an ASA firewall with inside, outside, and DMZ interfaces and dynamic NAT for internal clients.

**Decision:** Modified.

**Reason:** The Packet Tracer ASA license limited the number of named interfaces, so the DMZ required an isolated VLAN configuration. Internet NAT was documented as requiring additional troubleshooting.

## AI Validation

AI-generated recommendations were checked against Packet Tracer commands, subnet calculations, interface status, DHCP results, and ping tests. Commands that did not work were corrected instead of being accepted blindly.

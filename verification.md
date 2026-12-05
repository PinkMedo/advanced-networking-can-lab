# Network Verification

## Successful Tests

| Test | Result | Evidence |
|---|---|---|
| CS-PC1 received DHCP | Passed | Received 10.50.0.11 with gateway 10.50.0.1 |
| CS-PC1 reached local gateway | Passed | Ping to 10.50.0.1 succeeded |
| BUS-PC1 received DHCP | Passed | Received 10.50.0.66 with gateway 10.50.0.65 |
| Wireless laptop associated | Passed | Connected to CampusWiFi using WPA2-PSK |
| Wireless laptop received DHCP | Passed | Received 10.50.2.23 with gateway 10.50.2.1 |
| Core reached firewall inside interface | Passed | Ping to 10.50.5.2 succeeded |
| ISP router reached Internet test host | Passed | Ping to 203.0.113.2 succeeded |
| DMZ web server reached its gateway | Passed | WEB-DMZ1 successfully reached 10.50.4.1 |
| DMZ web server opened in browser | Passed | DMZ test host opened http://10.50.4.10 |

## DMZ Web Test

The DMZ web server used the following configuration:

- WEB-DMZ1: `10.50.4.10`
- Subnet mask: `255.255.255.240`
- Default gateway: `10.50.4.1`
- HTTP service: Enabled

A test host connected to the DMZ successfully opened the Cisco Packet Tracer web page from `http://10.50.4.10`.

## Incomplete Tests

| Test | Result | Explanation |
|---|---|---|
| Internal workstation to Internet test host | Incomplete | The final ASA-based Internet forwarding path was not fully validated. |
| ASA Internet-to-DMZ port forwarding | Incomplete | The Packet Tracer ASA version did not accept the required port-forwarding syntax. |
| External host to internal workstation | Blocked by design | Internal workstations should not accept unsolicited inbound connections. |
| IT Sandbox to administrative resources | Restricted by design | The IT Sandbox uses a separate VLAN for future ACL enforcement. |

## Summary

The VLAN, DHCP, gateway, wired, wireless, firewall-interface, and DMZ web-server tests passed. The DMZ web server was successfully opened from a dedicated DMZ test host. ASA Internet-to-DMZ port forwarding remains incomplete and is documented honestly.

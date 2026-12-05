# Network Verification

## Successful Tests

| Test | Result | Evidence |
|---|---|---|
| CS-PC1 received DHCP | Passed | IP address 10.50.0.11, gateway 10.50.0.1 |
| CS-PC1 reached local gateway | Passed | Ping 10.50.0.1 returned 0% loss |
| BUS-PC1 received DHCP | Passed | IP address 10.50.0.66, gateway 10.50.0.65 |
| Wireless laptop associated with campus Wi-Fi | Passed | Connected to CampusWiFi using WPA2-PSK |
| Wireless laptop received DHCP | Passed | IP address 10.50.2.23, gateway 10.50.2.1 |
| Core reached firewall inside interface | Passed | Ping 10.50.5.2 succeeded |
| ISP router reached Internet test PC | Passed | Ping 203.0.113.2 succeeded |

## Security and Failure Tests

| Test | Result | Explanation |
|---|---|---|
| Internal workstation to Internet test PC | Incomplete | The ASA/NAT forwarding path was not fully operational during testing. |
| External host to internal workstation | Blocked | Internal workstations are not intended to accept unsolicited inbound traffic. |
| IT Sandbox to administrative resources | Restricted by design | The IT Sandbox is separated into VLAN 80 for future ACL enforcement. |

## DHCP Evidence

DHCP successfully provided:

- Computer Science: `10.50.0.11/26`
- Business: `10.50.0.66/26`
- Wireless: `10.50.2.23/24`

## Summary

The VLAN, trunking, DHCP, wired gateway, wireless association, and firewall-interface tests were completed successfully. Internet forwarding through the ASA requires additional troubleshooting.

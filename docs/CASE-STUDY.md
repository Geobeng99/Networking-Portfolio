# Case Study: Sterling Ridge Enterprise Network

## Project brief

Build and assess a simulated enterprise network serving three locations: New York headquarters, a Georgia branch, and a Texas data center. The design groups users by department, uses a WAN router and multilayer distribution switch at each site, and places shared services in Texas.

The work is documented in the repository’s [full design review](../Sterling_Bridge_Enterprise_Network_Portfolio_Writeup.pdf), with a [topology screenshot](../Screenshot%20%281%29.png) and [Packet Tracer walkthrough](../Screen%20Recording%202026-11-09%20020159.mp4).

## Architecture

- **New York:** HR and Operations access switches, IT endpoints, MLS-NY, and RTR-NY.
- **Georgia:** Sales and Marketing access switches, MLS-GA, and RTR-GA.
- **Texas:** IT and server access switches, MLS-TX, and RTR-TX. The server roles include DNS, web/FTP, and a public file server.
- **WAN:** Cisco 2911 routers with serial PPP links using CHAP; OSPF provides dynamic routing between sites.
- **Campus:** Catalyst 3560 multilayer distribution switches and 2960-series access switches form a three-tier-lite layout.

This inventory is based on the submitted review and topology evidence; switch configurations and full endpoint reachability were not independently re-tested for this portfolio write-up.

## Troubleshooting and remediation

The initial review noted red WAN links in the topology view. Follow-up CLI diagnostics showed that the active links could reach OSPF `FULL` after remediation; the red diagram rendering did not accurately reflect live interface and adjacency state. The investigation found a duplicate OSPF router ID on RTR-NY and RTR-GA, which was corrected by assigning RTR-GA a unique ID and restarting its OSPF process.

Other changes recorded as completed:

1. Removed stale/stray CHAP peer accounts and synchronized peer credentials for the actual WAN links. CHAP users were set to privilege 0.
2. Applied VTY access-class ACLs on all three routers to limit SSH sources to the documented internal address ranges.
3. Corrected misleading WAN interface descriptions on the affected routers.
4. Saved the running configurations to startup configuration and saved the Packet Tracer project.

The report’s verification basis includes running-config, interface, CDP, and OSPF neighbor checks on the routers during the remediation pass.

## Security and platform considerations

- SSH-only VTY access and management ACLs are useful controls, but the listed internal `/16` ranges are broad; a dedicated management subnet would provide tighter scope.
- Privilege 0 reduces the risk from CHAP accounts, but PPP peer accounts still exist in the local user database used for interactive login.
- Inbound WAN ACLs and anti-spoofing filters are not documented as completed.
- The simulated IOS image rejected the Type 9 scrypt secret command; the report records this limitation rather than claiming modern credential hashing is in place.
- The simulation is a learning artifact and is not represented as a production security baseline.

## Remaining work

- Inspect MLS-NY, MLS-GA, and MLS-TX configurations for VLAN design, trunk allow-lists, STP root/priority, and access-port security.
- Review stale OSPF network statements on RTR-NY and RTR-TX.
- Confirm intended use before changing the duplicated address on RTR-NY’s unused serial interface.
- Narrow management access, design and verify WAN ingress filtering, and align the project’s “Sterling Bridge” filename with its Sterling Ridge domain and banner.
- Add the editable `.pkt` file if it is available and appropriate to share.

## Evidence and scope

The review directly verifies router configuration and operational state as described above. Device roles, models, and endpoint groupings for the campus switches are primarily diagram-observed. Switch-level configuration, end-to-end application tests, and a clean-room reproduction have not been independently completed for this repository. The source `.pkt` file is not currently included, so the existing screenshot, recording, and report are the available review artifacts.

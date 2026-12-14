# Sterling Ridge Enterprise Network

**A three-site Cisco Packet Tracer network design, documented as an employer-facing case study.**

This project models a distributed enterprise with headquarters in New York, a Georgia branch, and a Texas data center. It demonstrates multi-site routing, departmental LANs, network services, and a practical review-and-remediation workflow. The accompanying design review records what was verified, what was changed, and what still needs work rather than presenting the simulation as production-ready.

![Sterling Ridge Packet Tracer topology](Screenshot%20%281%29.png)

## At a glance

| | |
|---|---|
| **Platform** | Cisco Packet Tracer 9.0.1; simulated Cisco 2911 routers and Catalyst 3560/2960 switches |
| **Sites** | New York (HQ), Georgia (branch), Texas (data center) |
| **Routing and WAN** | OSPF, PPP with CHAP authentication, point-to-point serial links |
| **Network services** | DNS, web/FTP, and public file-server roles represented in the topology |
| **Evidence** | [Topology screenshot](Screenshot%20%281%29.png) · [Packet Tracer walkthrough](Screen%20Recording%202026-11-09%20020159.mp4) · [Full design review PDF](Sterling_Bridge_Enterprise_Network_Portfolio_Writeup.pdf) |

## What the project demonstrates

- **Enterprise topology design:** a three-tier-lite layout with WAN edge routers, multilayer distribution switches, and department/server access switches.
- **Multi-site routing:** OSPF adjacencies across the WAN, with a duplicate router ID identified during live troubleshooting and corrected.
- **WAN troubleshooting:** checking interface and neighbor state, validating PPP/CHAP peer settings, and confirming active links reach OSPF `FULL`.
- **Management-plane controls:** SSH-only VTY access and management source ACLs applied on the three routers.
- **Configuration hygiene:** removing stale peer accounts, correcting misleading WAN interface descriptions, and saving router configurations.
- **Technical communication:** a review that separates CLI-verified findings from topology-based observations and calls out platform limitations and remaining work.

## Sites and segmentation

| Site | Design |
|---|---|
| **New York — HQ** | HR and Operations access networks, IT endpoints, a multilayer distribution switch, and the WAN router |
| **Georgia — branch** | Sales and Marketing access networks, a multilayer distribution switch, and the WAN router |
| **Texas — data center** | IT and server access networks, a multilayer distribution switch, and the WAN router; DNS, web/FTP, and public file-server roles |

The topology screenshot shows the intended device groupings and links. The detailed report identifies which inventory details were observed from the diagram and which router findings were verified at the CLI.

## Remediation documented

The review records these completed changes on RTR-NY, RTR-TX, and RTR-GA:

- Reissued matching CHAP peer credentials for the actual WAN peers; removed stray or stale peer accounts and set CHAP-only users to privilege 0.
- Resolved a duplicate OSPF router ID between RTR-NY and RTR-GA; the Georgia router now uses a unique router ID and the OSPF process was restarted.
- Applied VTY management ACLs on all three routers, restricting SSH sources to the documented internal ranges.
- Corrected misleading WAN descriptions and saved each router configuration.
- Verified WAN/CHAP and OSPF neighbor state from router CLI output, including an OSPF `FULL` adjacency.

These are simulated-lab changes, not a claim of production deployment. CHAP users still share the local account database; privilege 0 mitigates interactive access but does not fully separate authentication systems. The VTY ACL ranges are broad internal `/16`s, and inbound WAN filtering remains open work.

## Known gaps and next steps

- Finish a console-level audit of the multilayer switches: VLANs, trunk allow-lists, STP root placement, and access-port security.
- Review and clean up stale OSPF statements on RTR-NY and RTR-TX.
- Resolve the duplicate address on the unused RTR-NY serial interface after confirming its intended use.
- Define and apply suitable inbound WAN filtering; assess whether SSH should be restricted to a narrower management subnet.
- Revisit credential hashing on a platform that supports stronger secret algorithms; the Packet Tracer IOS image rejected the Type 9 command used in the review.
- Align the original Packet Tracer project name (“Sterling Bridge”) with the Sterling Ridge project branding.

**Reproducibility note:** the repository currently contains the review PDF, screenshots, and a walkthrough recording; it does not contain the editable `.pkt` project file. The report describes the lab as inspected in Packet Tracer 9.0.1.

## Suggested résumé bullet

> Designed and troubleshot a three-site Cisco Packet Tracer enterprise network using OSPF and PPP/CHAP; diagnosed a duplicate OSPF router ID, restored verified WAN adjacencies, applied SSH management ACLs, and documented remediation with explicit verification limits.

## Interview walkthrough

1. Trace a path from a departmental endpoint through its access and distribution layers to the WAN router.
2. Explain how OSPF neighbor state and router IDs helped isolate the WAN adjacency problem.
3. Describe what the CHAP account changes and VTY ACLs improve—and what they do not solve.
4. Walk through the report’s open items and explain how you would verify them before calling the design complete.

---

**Detailed write-up:** [Network Design Review & Remediation Report](Sterling_Bridge_Enterprise_Network_Portfolio_Writeup.pdf) · [Case study notes](docs/CASE-STUDY.md)

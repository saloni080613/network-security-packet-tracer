# Secure Hybrid Cloud Network Design

**PROJECT REQUIREMENTS DOCUMENT (PRD)**

*College On-Premises ↔ Public-Cloud (Kubernetes) Hybrid Architecture — Implemented & Simulated in Cisco Packet Tracer 9.0.0*

Prepared for: Cisco Virtual Internship — Team Capstone Submission

Document Version 1.1 (updated for Packet Tracer 9.0.0)

Team Size: 3 — Equal Individual Contribution Model

# 1. Executive Summary

This Project Requirements Document defines the design, task ownership, and delivery plan for a Secure Hybrid Datacenter Network project, built and demonstrated in Cisco Packet Tracer 9.0.0 (build 9.0.0.0810) for the Cisco Virtual Internship 2026 (Cyber Security track) submission. The design connects a college's private datacenter with public-cloud, Kubernetes-style hybrid application workloads through an encrypted transit interconnect, enforces multi-tier and multi-application (multi-VPC) segmentation so a breach in one application cannot spread into other applications, other VPCs, or the enterprise network, applies IAM and security-group-based least privilege, and provides secure, uninterrupted remote access for faculty.

The work is divided into three equally weighted, independently ownable zones — On-Prem Campus, Cloud-Simulated Environment (two isolated application VPCs), and Transit/IAM/Remote-Access/Monitoring — so that each of the three team members builds, configures, secures, tests, and documents a complete slice of the architecture. This maps naturally onto the three stakeholder lenses named in the official problem statement (network designer, Kubernetes/cloud platform engineer, application developer) and produces clear, individually attributable evidence of contribution while the three slices interlock into one working topology.

# 2. Official Problem Statement — Restated

Source: Cisco Virtual Internship 2026, Student Problem Statements – Cyber Security.

Applications are increasingly hybrid, spanning the private datacenter and public cloud, and increasingly built on Kubernetes-orchestrated microservices that can run on-prem (e.g., OpenShift) or in public cloud (GKE/EKS/AKS). Because data must leave the private datacenter to reach the public cloud, strong network security and segmentation are required, with cloud constructs such as AWS Security Groups and IAM as significant factors. Faculty need uninterrupted, secure access to hybrid teaching and research services from campus or home. The task: design a secure hybrid datacenter network that answers how IAM should function, what security groups are needed, and how applications can be segmented across VPCs so a single compromised application cannot spread into other applications, other VPCs, or the enterprise network — while balancing simplicity, security, and scale.

# 3. Design Answers to the Official Problem Statement

## 3.1 How Should IAM Function?

IAM is layered by persona rather than a single flat login: human faculty/staff use SSO against the campus identity provider with MFA for any remote session; network/cluster admins get role-scoped, MFA-gated device access; and application workloads get short-lived, scoped identity instead of shared static credentials — conceptually equivalent to AWS IAM Roles for Service Accounts or GCP Workload Identity, so a compromised web-tier workload never holds credentials valid for the database tier.

| **Persona / Identity Type**                             | **Access Model**                                                                                                                                           | **Enforcement Point**                                                                                                |
|---------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| Faculty / Staff (human, campus or remote)               | SSO via campus IdP (LDAP/AD) with SAML/OIDC to internal apps; MFA required for remote sessions                                                             | AAA/RADIUS on campus edge + Remote-Access VPN profile (Member A + Member C)                                          |
| Network / Cluster Admins (human)                        | Role-based console/VTY access, least privilege per device tier, MFA on privileged EXEC                                                                     | RADIUS/TACACS+ AAA on all routers/switches/firewalls (all zones)                                                     |
| Application Workloads (Public-subnet web/LB)            | Workload identity / service-account style scoped credentials — no shared static secrets; only the ports/protocols the security group allows                | Cloud edge NGFW + named ACL per subnet interface (Member B)                                                          |
| Application Workloads (Private-subnet app/microservice) | Short-lived, scoped identity to call the Restricted-subnet DB only — conceptually equivalent to AWS IAM Roles for Service Accounts / GCP Workload Identity | ACL/security-group rule limited to the DB port; documented as a conceptual mapping since PT cannot issue real tokens |
| Database Tier (Restricted subnet)                       | No inbound identity accepted except from the specific app-tier identity above; no direct internet or cross-VPC path                                        | Restricted-subnet ACL + no NAT/route to internet (Member B)                                                          |

## 3.2 What Security Groups Must Be Used?

Each subnet tier gets its own security group with explicit allow-lists rather than one shared perimeter rule; groups reference each other (not open CIDR ranges) so the rule itself encodes the intended call path. In Packet Tracer these are implemented as named/extended ACLs applied per subnet interface — documented explicitly as the security-group equivalent.

| **Security Group (SG)** | **Inbound Allowed**                                                       | **Outbound Allowed**                               |
|-------------------------|---------------------------------------------------------------------------|----------------------------------------------------|
| SG-Public-Web           | TCP 443 from Internet/campus only                                         | TCP to SG-Private-App on app port only             |
| SG-Private-App          | App port from SG-Public-Web only                                          | DB port to SG-Restricted-DB only                   |
| SG-Restricted-DB        | DB port from SG-Private-App only                                          | None (no internet, no cross-VPC)                   |
| SG-App2-VPC             | App port from Transit-authorized sources only (never directly from VPC-1) | Replies only; no initiation toward VPC-1 or campus |
| SG-Campus-Admin         | RDP/SSH from VLAN 20 (Admin) only, MFA-gated                              | Management traffic to in-scope devices only        |

## 3.3 How Are Applications Segmented Across VPCs to Contain Spread?

Three concentric containment boundaries are used: (1) tier-to-tier within one application's VPC (Public cannot reach Restricted directly, only via Private); (2) VPC-to-VPC between different applications (VPC-1 and the lightweight App-2 VPC have no direct route — all traffic is forced through the Transit hub, where policy can inspect and block lateral movement); and (3) VPC-to-enterprise (the Transit hub, not a flat peering mesh, is the only path from any cloud VPC back into the campus network, so a compromised cloud application cannot reach campus systems except through an explicitly permitted, logged path).

This directly answers the official question: a compromised Public-subnet server in App-1's VPC can reach only its own Private tier on its own app port; it cannot reach App-1's Restricted DB directly, cannot reach App-2's VPC at all, and cannot reach the campus network except through Transit-enforced, logged rules.

## 3.4 Balancing Simplicity, Security, and Scale

- Simplicity: one hub (Transit) instead of a full mesh — adding a third application VPC later means one new spoke link, not new peerings with every existing zone.

- Security: least-privilege security groups/ACLs at every tier boundary, no flat routing between VPCs, and centralized logging so lateral movement attempts are visible.

- Scale: the VPC-per-application pattern (demonstrated with App-1 and the lightweight App-2 VPC) is a repeatable template — onboarding a new hybrid application means cloning the pattern and adding one Transit spoke, not redesigning the network.

## 3.5 Stakeholder Alignment

The official problem statement names application developers, network designers, and Kubernetes platform engineers as the stakeholders a real deployment must satisfy. The table below maps each to what this design gives them and who on the team owns delivering it.

| **Stakeholder (per official PS)**    | **What They Need From This Design**                                                                                  | **Primary Owner**                                               |
|--------------------------------------|----------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| Network Designer                     | Segmentation plan, IP/VLAN scheme, transit routing, blast-radius containment between zones                           | Member A (campus topology) + shared design in Section 3         |
| Kubernetes / Cloud Platform Engineer | VPC-per-application pattern, security-group rules per tier, isolation between app workloads/VPCs                     | Member B (cloud VPC-1 and VPC-2 build)                          |
| Application Developer                | Predictable, documented ports/paths their app is allowed to use; clear boundary of what they cannot reach            | Security Group table (Section 3) + Member B's ACL documentation |
| Faculty / End User                   | Seamless secure access to hybrid apps from campus or home, without needing to understand the underlying segmentation | Member C (Remote-Access VPN + IAM/SSO)                          |

# 4. Packet Tracer Feasibility Mapping

Packet Tracer 9.0.0 is an additive update focused on industrial/OT simulation (new ISA-3000 firewall, IE-3400 switch, rugged routers, Data Historian/Cyber Observer servers) — it does not remove or change the ASA, ISR, Catalyst, or Server-PT devices this design relies on. Packet Tracer cannot run real cloud infrastructure or Kubernetes regardless of version. The table below maps each concept from the source architecture to how it will be represented in the simulation, so grading reviewers understand what is simulated versus what is documented conceptually.

| **Real-World Concept**                        | **Packet Tracer 9.0.0 Simulation Approach**                                                                                | **Limitation / Note**                                                                                       |
|-----------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| AWS/Azure public cloud + Kubernetes (EKS/AKS) | A dedicated router + 3 switches represent a simulated VPC with tiered subnets; generic Servers represent microservice pods | PT has no native container/K8s emulation — clearly label this as a logical stand-in in the report           |
| AWS Direct Connect / Transit Gateway          | A hub router running as the transit point, using static/OSPF routing to interconnect campus and cloud-sim routers          | No MPLS/Direct Connect object exists; IPsec-secured link over simulated WAN is used instead                 |
| Site-to-Site IPsec VPN                        | Native support via router crypto ISAKMP/IPsec commands on ISR-series routers                                               | Fully supported in PT 9.0.0 (ISR crypto/IPsec unaffected by the 9.0 update) — use this as the flagship demo |
| Security Groups / K8s NetworkPolicies         | Extended/Named Access Control Lists (ACLs) applied per-subnet interface                                                    | PT ACLs approximate stateless security groups; note the simplification                                      |
| Zero Trust / Client VPN (AnyConnect)          | AAA (RADIUS/TACACS+) authentication + a Remote-Access VPN/dial profile on the edge router                                  | PT's AnyConnect emulation is limited; document the intended behavior even if partially simulated            |
| Service Mesh / mTLS (Istio/Cilium)            | Not simulated — documented conceptually in the report only                                                                 | Out of PT's scope; call this out explicitly as a design-only element                                        |
| SIEM (Splunk/Elastic/CloudWatch)              | A Syslog Server device collecting logs from routers/switches/firewall via 'logging' commands                               | PT's Syslog server gives log capture, not analytics — note as a stand-in                                    |

# 5. High-Level Network Architecture

The diagram below shows the three ownership zones and how they interconnect. Each zone is a complete, independently buildable unit; the Transit zone is the only shared dependency, which keeps integration risk low and ownership boundaries clean.

![Secure Hybrid Cloud Network — Logical Architecture Diagram](architecture_diagram.png)

# 6. IP Addressing & VLAN Plan

| **Zone**    | **VLAN/Segment**                     | **Subnet**       | **Gateway**   | **Owner** |
|-------------|--------------------------------------|------------------|---------------|-----------|
| Campus      | VLAN 10 – Faculty/Staff              | 10.10.10.0/24    | 10.10.10.1    | Member A  |
| Campus      | VLAN 20 – Admin                      | 10.10.20.0/24    | 10.10.20.1    | Member A  |
| Campus      | VLAN 30 – Research DB (Restricted)   | 10.10.30.0/24    | 10.10.30.1    | Member A  |
| Transit     | WAN Link Campus↔Transit              | 192.168.100.0/30 | 192.168.100.1 | Member C  |
| Transit     | WAN Link Transit↔Cloud               | 192.168.100.4/30 | 192.168.100.5 | Member C  |
| Transit     | WAN Link Transit↔App-2 VPC           | 192.168.100.8/30 | 192.168.100.9 | Member C  |
| Transit     | Remote-Access VPN Pool               | 172.16.50.0/24   | 172.16.50.1   | Member C  |
| Cloud VPC-1 | Public Subnet (Web/LB)               | 172.20.10.0/24   | 172.20.10.1   | Member B  |
| Cloud VPC-1 | Private Subnet (App/Microservices)   | 172.20.20.0/24   | 172.20.20.1   | Member B  |
| Cloud VPC-1 | Restricted Subnet (Cloud DB)         | 172.20.30.0/24   | 172.20.30.1   | Member B  |
| Cloud VPC-2 | App-2 VPC (isolated 2nd application) | 172.21.10.0/24   | 172.21.10.1   | Member B  |

# 7. Team Structure & Equal-Contribution Model

Because this project will be graded/reviewed as a Cisco Virtual Internship submission requiring demonstrable individual effort, the workload is split by full vertical ownership rather than by difficulty tier. Each member owns build, security configuration, verification, and documentation for their zone — not just one activity type — so contribution is equal in scope and independently provable.

| **Member** | **Zone Owned**                                      | **Role Title**                     | **Contribution Weight** |
|------------|-----------------------------------------------------|------------------------------------|-------------------------|
| Member A   | On-Prem Campus Data Center                          | Campus Network & Identity Lead     | 33.3%                   |
| Member B   | Cloud-Simulated Environment (VPC)                   | Cloud Segmentation & Firewall Lead | 33.3%                   |
| Member C   | Transit / Interconnect / Remote Access / Monitoring | Connectivity & Observability Lead  | 33.3%                   |

# 8. Detailed Workload Breakdown

## MEMBER A — On-Prem Campus Network & Identity Lead

*Owns the entire on-premises campus data center slice end-to-end: build, security, identity, and its own verification — a complete, independently demonstrable unit of work.*

**Devices to Build (Packet Tracer topology)**

- 1x Layer-3 Core Switch (or Multilayer Switch) acting as campus router

- 2x Access/Distribution switches trunked to the core

- 3x VLANs: 10 (Faculty/Staff), 20 (Admin), 30 (Research DB – restricted)

- 1x Campus firewall (ASA / zone-based ISR firewall) at the campus edge

- 1x Server representing AD/RADIUS + DHCP/DNS

- 1x Server representing the Research Database (restricted VLAN)

- 3–4x PC/laptop end devices distributed across VLANs 10 and 20

**Configuration Tasks**

- Configure inter-VLAN routing (SVIs) and trunk links between switches

- Configure DHCP pools per VLAN and static DNS on the campus server

- Configure AAA (RADIUS) authentication for console/VTY/admin access, tied to the identity server

- Write extended ACLs restricting VLAN 30 (Research DB) so only Admin VLAN + authorized app-tier traffic can reach it — least-privilege enforcement

- Configure the campus firewall's inbound/outbound zone rules for traffic leaving toward the Transit zone

- Set NTP client + logging (syslog host pointed at Member C's Syslog server) on all campus devices

**Testing & Verification (owned by this member)**

- Verify VLAN isolation: Faculty VLAN cannot ping Research DB directly (only via allowed path)

- Verify RADIUS-authenticated login succeeds for a test admin account

- Verify DHCP leases are issued correctly per VLAN

- Verify campus devices can reach the Transit router but not the cloud DB subnet directly

**Individual Documentation Owed for Report**

- Campus VLAN/IP addressing table with justification

- ACL rule table with rationale per rule (least privilege mapping)

- AAA/RADIUS configuration screenshots + explanation

- Screenshot-backed test log for all campus-zone verification steps

**Effort estimate:** ~30% of total build effort, calibrated to match Member B and C — 7 devices, 6 config domains, 4 verification tests, 4 report artifacts.

## MEMBER B — Cloud-Simulated Environment & Segmentation Lead

*Owns the simulated public-cloud / Kubernetes-style VPC slice end-to-end: tiered subnet build, firewall/security-group policy, and its own verification.*

**Devices to Build (Packet Tracer topology)**

- 1x Cloud edge router (simulated VPC gateway) with NGFW / zone-based firewall feature set

- 3x Switches representing Public, Private, and Restricted subnets

- 1x Web server in the Public subnet (ingress/load-balancer stand-in)

- 2x Servers in the Private subnet representing app/microservice workloads

- 1x Database server in the Restricted subnet (no direct internet route)

- 1–2x simulated 'developer/operator' end devices for access-testing

- App-2 VPC (isolation proof): 1x lightweight edge router + 1x combined app/DB server, connected only to the Transit hub — never directly to App-1's VPC

**Configuration Tasks**

- Configure the 3-tier subnet addressing and inter-subnet routing on the cloud edge router

- Configure the cloud edge NGFW/zone-based firewall: only HTTPS inbound to Public subnet; Public→Private allowed on app ports only; Private→Restricted allowed on DB port only; no direct Public→Restricted route

- Write named ACLs on subnet interfaces functioning as security-group equivalents (documented mapping to AWS Security Groups / K8s NetworkPolicies in the report)

- Configure NAT/PAT (or static routing, depending on PT capability) so Public-subnet server is externally reachable while Private/Restricted stay internal

- Set NTP client + logging (syslog host pointed at Member C's Syslog server) on all cloud-zone devices

- Document the Kubernetes-microservice mapping (which PT server = which logical pod/service) since PT cannot run real containers

- Build the App-2 VPC and apply an ACL that blocks any direct App-1↔App-2 route — all traffic between the two applications must transit the hub

**Testing & Verification (owned by this member)**

- Verify Public subnet server is reachable from outside; Private and Restricted are not

- Verify Private-subnet server can reach Restricted DB server only on the DB port, nothing else

- Verify a blocked cross-subnet flow is actually dropped (screenshot of failed ping/traceroute as evidence of enforcement)

- Verify App-1's VPC cannot reach App-2's VPC directly (only via Transit, and only if explicitly permitted) — this is the key blast-radius-across-applications proof

- Verify cloud zone reaches the Transit router and, through it, the campus zone only via allowed paths

**Individual Documentation Owed for Report**

- Cloud VPC subnet/IP addressing table with tier rationale, covering both VPC-1 and App-2 VPC

- Firewall/ACL rule table mapped explicitly to 'Security Group' and 'NetworkPolicy' equivalents (Section 3.2)

- Blast-radius explanation: what an attacker gains if the Public-subnet server is compromised, why they cannot pivot into Restricted DB, and why they cannot reach App-2's VPC at all

- Screenshot-backed test log for all cloud-zone verification steps, including the VPC-to-VPC isolation test

**Effort estimate:** ~33% of total build effort — 9 devices across two VPCs, 7 config domains, 5 verification tests, 4 report artifacts.

## MEMBER C — Interconnect, Remote Access & Monitoring Lead

*Owns the glue that makes the hybrid design real: the encrypted interconnect, remote faculty access, and the shared observability layer — plus coordinating the end-to-end integration test.*

**Devices to Build (Packet Tracer topology)**

- 1x Transit router (hub) connecting Campus, Cloud-sim, and Remote-Access segments

- Site-to-Site IPsec VPN tunnel configuration between Campus edge and Cloud edge routers

- 1x Remote-access VPN termination point on the Transit or Campus-facing router

- 1x remote/off-campus client device simulating a faculty member working from home

- 1x Syslog/SIEM server + 1x NTP server (shared logging destination for all three zones)

**Configuration Tasks**

- Configure the Transit router as the routing hub (static routes or single-area OSPF) between Campus, Cloud-sim, and remote pool — avoiding full-mesh peering

- Configure IKE Phase 1 / IPsec Phase 2 (ISAKMP policy, transform-set, crypto map) for the Campus↔Cloud Site-to-Site tunnel; verify traffic is encrypted, not just routed

- Configure remote-access VPN (AAA-authenticated dial/tunnel profile) so the remote client only reaches explicitly permitted campus/cloud applications, not the full internal network

- Deploy the Syslog server and configure 'logging host' on every device across all three zones (coordinating with Member A and Member B)

- Configure NTP so all device timestamps are synchronized for coherent log correlation

- Design and run the end-to-end integration test matrix across all three zones and produce the consolidated test report

**Testing & Verification (owned by this member)**

- Verify the Campus↔Cloud tunnel is actually encrypting traffic (show crypto session / IPsec SA state)

- Verify the remote client can reach only its permitted application(s), and is blocked from everything else

- Verify Syslog server is receiving log entries from devices in all three zones with correct timestamps

- Run and document the full cross-zone connectivity/blocked-path matrix (owns the consolidated integration test, built from each member's individual test evidence)

**Individual Documentation Owed for Report**

- IPsec tunnel configuration walkthrough with phase-by-phase screenshots

- Remote-access policy table: who gets access to what, and why

- Consolidated end-to-end test matrix (pulls together all three members' verification evidence)

- Monitoring/logging architecture write-up: what is logged, where it goes, and how an incident would be traced across zones

**Effort estimate:** ~33% of total build effort — 5 core builds + full integration/testing coordination, 6 config domains, 4 verification tasks, 4 report artifacts.

# 9. Shared / Joint Responsibilities

The following are explicitly shared so no single member carries integration risk alone:

- Initial topology, IP/VLAN plan, and naming-convention lock-in (Day 1 morning) — all three.

- Final end-to-end integration test across all zones — each member supplies their zone's evidence; Member C compiles the consolidated matrix.

- Final report assembly, executive summary, and diagram review — all three; each member writes their own contribution statement.

- Single shared .pkt file — merged and version-checked jointly before submission.

# 10. 3-Day Sprint Plan for Parallel Execution

Two ways to actually work at the same time in Packet Tracer, given the 3-day window:

- Option 1 — Multiuser (MU) mode: one member hosts a Multiuser session (File → New → Multiuser, or Extensions → Multiuser) and the other two connect their own PT instances to it over the same network/VPN, editing a shared live topology together. Fastest when it works, but connectivity/firewall issues between members' machines can eat time — test it in the first 15 minutes of Day 1, and fall back to Option 2 if it is not stable within 15 minutes.

- Option 2 (recommended default) — Independent files + scheduled merges: each member builds and configures their own zone in a separate .pkt file, completely decoupled, using the naming convention and IP/VLAN plan locked in the Day-1 morning session so nothing collides. Packet Tracer supports copy-pasting selected devices/links between two open instances, so the three zones are merged into one master file at two checkpoints (end of Day 2, and a final check on Day 3) rather than continuously — this is what removes the dependency between members and is what makes true parallel work possible in 3 days.

The schedule below assumes Option 2, with short paired sync points to connect zone boundaries early rather than only at the final merge.

| **Block**    | **Member A (Campus)**                                                                                                                     | **Member B (Cloud VPCs)**                                                                     | **Member C (Transit/IAM/Monitor)**                                                                              |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Day 1 AM     | Joint (45 min): lock IP/VLAN plan, hostname/interface naming convention, security-group & IAM matrix                                      | same joint session                                                                            | same joint session                                                                                              |
| Day 1 PM     | Build core switch + 3 VLANs + trunking + AD/RADIUS/DB servers in own .pkt file                                                            | Build cloud edge router + 3-tier subnets + Public/Private/Restricted servers in own .pkt file | Build Transit hub router + Syslog/NTP server + placeholder links in own .pkt file                               |
| Day 1 End    | 30-min sync: share screenshots of progress, flag blockers                                                                                 | same                                                                                          | same                                                                                                            |
| Day 2 AM     | Configure inter-VLAN routing, DHCP, RADIUS AAA login                                                                                      | Configure NGFW/zone rules + named ACLs (security-group equivalents) per subnet                | Configure Site-to-Site IPsec VPN Phase 1/2 (test on isolated 2-router pair first)                               |
| Day 2 Midday | 15-min pairing w/ Member C: connect Campus↔Transit link, verify route                                                                     | Build App-2 VPC (edge router + combined server) to prove VPC↔VPC isolation                    | Same pairing w/ Member A, then 15-min pairing w/ Member B for Cloud↔Transit link                                |
| Day 2 PM     | Apply least-privilege ACLs restricting Research-DB VLAN; set logging host to Member C's Syslog server                                     | Apply ACLs blocking direct App-1↔App-2 VPC traffic (transit-routed only); set logging host    | Configure Remote-Access VPN profile + AAA; deploy Syslog/NTP; set logging on Transit devices                    |
| Day 2 End    | Merge session (all 3, ~1 hr): copy-paste each zone into one master .pkt file; resolve any IP/name collisions                              | same merge session                                                                            | same merge session — Member C owns the merged master file                                                       |
| Day 3 AM     | Re-verify VLAN isolation + RADIUS login on the merged master file; capture final screenshots                                              | Re-verify subnet + VPC-to-VPC isolation on the merged master file; capture final screenshots  | Run full end-to-end test matrix on merged file: VPN encryption, remote-access scope, blocked paths, log arrival |
| Day 3 Midday | Write Campus-zone report section using final screenshots                                                                                  | Write Cloud/VPC-segmentation + Security-Group report section                                  | Write IAM, VPN, and Monitoring report sections; compile integration test matrix                                 |
| Day 3 PM     | Joint (1 hr): assemble final report, executive summary, individual contribution statements, final diagram check, submit .pkt + PRD/report | same                                                                                          | same                                                                                                            |

# 11. Final Deliverables Checklist

| **Deliverable**                                               | **Format**       | **Owner**                                      |
|---------------------------------------------------------------|------------------|------------------------------------------------|
| Single shared Packet Tracer topology file (.pkt)              | .pkt             | Joint                                          |
| Campus zone configs + VLAN/AAA/ACL documentation              | Word/PDF section | Member A                                       |
| Cloud-sim zone configs + tiered-subnet/firewall documentation | Word/PDF section | Member B                                       |
| IPsec VPN + remote-access + monitoring documentation          | Word/PDF section | Member C                                       |
| Consolidated architecture diagram                             | PNG/Visio/PPT    | Joint (drafted by Member C, reviewed by all)   |
| End-to-end integration test matrix with screenshots           | Word/PDF section | Joint (compiled by Member C)                   |
| Executive summary + individual contribution statement         | Word/PDF section | Joint — each member writes their own paragraph |

# 12. Risks & Mitigations

- Risk: Only 3 days for design, build, security config, integration, and documentation. Mitigation: the Day-1 morning naming/IP lock-in is non-negotiable — skipping it is the single biggest cause of merge conflicts later; independent-file work only stays parallel if that convention holds.

- Risk: Packet Tracer 9.0.0 file compatibility is one-way — a file saved in 9.0.0 will not open in 8.2.x. Mitigation: all three members confirm the exact build (9.0.0.0810) via Help → About and confirm Skills for All login works, before Day 1 starts — not mid-sprint.

- Risk: Merging three independently built .pkt files causes IP/hostname collisions or broken links. Mitigation: the Day-2-end merge session is scheduled and joint (not left informal); Member C owns the resulting master file and re-verifies each boundary link immediately after merge.

- Risk: IPsec tunnel misconfiguration blocks integration testing. Mitigation: Member C validates the tunnel in isolation (two routers only) before wiring it into the full topology, on Day 2 morning — not Day 3.

- Risk: Uneven perceived contribution during grading. Mitigation: each member's ACL/config screenshots and test evidence are kept in clearly labeled per-owner sections of the final report, tied to the effort estimates in Section 8.

- Risk: Scope creep trying to fully replicate AWS/K8s behavior. Mitigation: Section 4's feasibility table is the agreed boundary — anything beyond it (service mesh, real container orchestration, full SIEM analytics) is documented conceptually only, not built.

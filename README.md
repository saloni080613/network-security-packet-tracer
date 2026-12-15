# Secure Hybrid Cloud Network Architecture (Cisco Packet Tracer 9.0.0)

A simulated, enterprise-grade **Secure Hybrid Datacenter Network** connecting an on-premises college campus network with multi-VPC public cloud workloads (Kubernetes/EKS/AKS logical simulation) via an encrypted transit hub. Built and validated in **Cisco Packet Tracer 9.0.0 (Build 9.0.0.0810)** as part of the Cisco Virtual Internship 2026 (Cyber Security Track).

## 📋 Table of Contents

* [Repository Structure](#-repository-structure)
* [Overview & Problem Statement](#-overview--problem-statement)
* [Key Architectural Features](#-key-architectural-features)
* [Network Topology & Architecture](#-network-topology--architecture)
* [IP Addressing & VLAN Plan](#-ip-addressing--vlan-plan)
* [Security Controls (IAM, Security Groups & Segmentation)](#-security-controls-iam-security-groups--segmentation)
* [Prerequisites & Setup Guide](#-prerequisites--setup-guide)
* [Verification & Testing Guide](#-verification--testing-guide)
* [Simulation Scope & Limitations](#-simulation-scope--limitations)
* [Team & Ownership Model](#-team--ownership-model)

## 📁 Repository Structure

```text
network-security-packet-tracer/
├── network-security.pkt          # Master Cisco Packet Tracer 9.0.0 simulation file
├── docs/
│   └── Secure_Hybrid_Cloud_Network_PRD.md   # Project Requirements Document & design specs
├── report/
│   ├── Member_A_Campus_Report.pdf           # Campus Network & Identity implementation report
│   ├── Member_B_Cloud_Report.pdf            # Cloud VPC & Firewall segmentation report
│   └── Member_C_Transit_Report.pdf          # Transit, IPsec VPN & Monitoring report
└── README.md                     # Project overview and usage guide
```

> *Note: Check the `docs/` and `report/` folders for detailed CLI configurations, test screenshots, and individual member deliverables.*

## 🎯 Overview & Problem Statement

Modern enterprise and academic applications span private datacenters and public clouds, often orchestrated as microservices. Extending traffic outside the private campus perimeter introduces lateral movement risks.

This project addresses three core security design challenges:

1. **Identity & Access Management (IAM):** Enforcing layered, persona-based access (SSO/MFA for faculty, RADIUS/TACACS+ for admins, and scoped workload identities for microservices).
2. **Micro-Segmentation & Security Groups:** Implementing least-privilege Security Group equivalents (via Named/Extended ACLs and Zone-Based Firewalls) at every subnet boundary.
3. **Blast-Radius Containment:** Isolating applications across separate VPCs (`VPC-1` and `VPC-2`) routed strictly through a central Transit hub so a compromised web server cannot pivot to databases, adjacent VPCs, or the internal campus network.

## ✨ Key Architectural Features

* **Hub-and-Spoke Transit Architecture:** Eliminates flat peering meshes; all inter-zone traffic passes through a central Transit Router for policy enforcement and inspection.
* **Site-to-Site IPsec VPN:** Secures data-in-transit between the On-Premises Campus Edge and the Cloud Gateway using IKE Phase 1 / IPsec Phase 2 encryption.
* **Multi-VPC Cloud Isolation:** Simulates a 3-tier Cloud VPC (`Public Web`, `Private App`, `Restricted DB`) alongside an isolated secondary application (`App-2 VPC`).
* **Faculty Remote-Access VPN:** Provides AAA-authenticated, least-privilege remote access for off-campus faculty without exposing the broader internal network.
* **Centralized Observability:** Unified **Syslog** and **NTP** synchronization across all three network zones for coherent security event correlation.

## 🗺️ Network Topology & Architecture

The topology is divided into three modular zones:

1. **On-Premises Campus Data Center:** Layer-3 Core Switch, Access Switches, ASA/Zone-Based Edge Firewall, AD/RADIUS/DHCP/DNS Server, and a restricted Research Database.
2. **Cloud-Simulated Environment (AWS/K8s Stand-in):** Cloud Edge NGFW/Router managing `VPC-1` (3-tier subnets) and `VPC-2` (isolated 2nd application).
3. **Transit & Observability Hub:** Central Transit Router, Site-to-Site IPsec termination, Remote-Access VPN termination, and centralized Syslog/NTP servers.

## 🌐 IP Addressing & VLAN Plan

| Zone | VLAN / Segment | Network Subnet | Default Gateway |
| :--- | :--- | :--- | :--- |
| **Campus** | VLAN 10 – Faculty / Staff | `10.10.10.0/24` | `10.10.10.1` |
| **Campus** | VLAN 20 – Network / Cluster Admin | `10.10.20.0/24` | `10.10.20.1` |
| **Campus** | VLAN 30 – Research DB (Restricted) | `10.10.30.0/24` | `10.10.30.1` |
| **Transit** | WAN Link: Campus ↔ Transit | `192.168.100.0/30` | `192.168.100.1` |
| **Transit** | WAN Link: Transit ↔ Cloud VPC-1 | `192.168.100.4/30` | `192.168.100.5` |
| **Transit** | WAN Link: Transit ↔ Cloud VPC-2 | `192.168.100.8/30` | `192.168.100.9` |
| **Transit** | Remote-Access VPN Client Pool | `172.16.50.0/24` | `172.16.50.1` |
| **Cloud VPC-1** | Public Subnet (Web / Ingress LB) | `172.20.10.0/24` | `172.20.10.1` |
| **Cloud VPC-1** | Private Subnet (App / Microservices) | `172.20.20.0/24` | `172.20.20.1` |
| **Cloud VPC-1** | Restricted Subnet (Cloud DB) | `172.20.30.0/24` | `172.20.30.1` |
| **Cloud VPC-2** | App-2 VPC (Isolated 2nd Application) | `172.21.10.0/24` | `172.21.10.1` |

## 🛡️ Security Controls (IAM, Security Groups & Segmentation)

### Security Group Equivalents (Implemented via Extended/Named ACLs)

| Security Group | Inbound Allowed | Outbound Allowed |
| :--- | :--- | :--- |
| **`SG-Public-Web`** | TCP `443` (HTTPS) from Internet / Campus | App port to `SG-Private-App` only |
| **`SG-Private-App`** | App port from `SG-Public-Web` only | DB port to `SG-Restricted-DB` only |
| **`SG-Restricted-DB`** | DB port from `SG-Private-App` only | None (No internet, no cross-VPC) |
| **`SG-App2-VPC`** | App port from Transit-authorized sources | Established replies only; no initiation |
| **`SG-Campus-Admin`** | SSH/RDP from VLAN 20 (Admin) only | Management traffic to in-scope devices |

### IAM Enforcement Model

* **Human Users (Faculty):** Authenticated via Campus IdP (RADIUS/AD simulation) with MFA enforced on Remote-Access VPN profiles.
* **Administrators:** Role-based CLI/VTY access gated by TACACS+/RADIUS AAA across all routers, switches, and firewalls.
* **Workloads:** Tier-to-tier least privilege restricting database access exclusively to the Private App tier (conceptually mapping to AWS IRSA / GCP Workload Identity).

## 🚀 Prerequisites & Setup Guide

### 1. Software Requirements

* **Cisco Packet Tracer 9.0.0** (specifically **Build 9.0.0.0810** or higher).
  > ⚠️ *Note: Packet Tracer `.pkt` files saved in version 9.0.0 are not backward-compatible with 8.2.x.*
* A valid Cisco Networking Academy / Skills for All account to launch Packet Tracer.

### 2. Running the Simulation

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/network-security-packet-tracer.git
   cd network-security-packet-tracer
   ```
2. Open `network-security.pkt` in Cisco Packet Tracer 9.0.0.
3. Wait ~30–60 seconds (or click **Fast Forward Time** `Alt+D`) for STP convergence, OSPF/static route propagation, and DHCP leases to initialize.

## 🧪 Verification & Testing Guide

Once the topology has converged, you can verify the security controls using the following test cases (detailed test logs and screenshots are available in the `report/` directory):

1. **Verify Campus VLAN Isolation:**
   * Open a PC in **VLAN 10 (`10.10.10.x`)** and attempt to `ping 10.10.30.x` (Research DB). **Expected:** Request timed out / Blocked by ACL.
   * Attempt the same from **VLAN 20 (`10.10.20.x`)**. **Expected:** Success.

2. **Verify Cloud Tier-to-Tier Segmentation:**
   * From the **Public Web Server (`172.20.10.x`)**, attempt to reach the **Restricted DB (`172.20.30.x`)** directly. **Expected:** Dropped by Cloud Edge NGFW/ACL.
   * From the **Private App Server (`172.20.20.x`)**, connect to the **Restricted DB (`172.20.30.x`)** on the designated DB port. **Expected:** Success.

3. **Verify Multi-VPC Blast-Radius Containment:**
   * From `VPC-1` (`172.20.10.x`), attempt to ping or connect directly to `App-2 VPC` (`172.21.10.x`). **Expected:** Blocked; no direct peering exists.

4. **Verify Site-to-Site IPsec VPN Encryption:**
   * Generate traffic between Campus and Cloud Public Web, then run the following on the Campus Edge / Transit Router CLI:
     ```cisco
     show crypto isakmp sa
     show crypto ipsec sa
     ```
   * **Expected:** Active `QM_IDLE` state with incrementing `#pkts encaps` and `#pkts decaps` counters.

5. **Verify Centralized Logging:**
   * Open the **Syslog Server** in the Transit zone → **Services → Syslog**.
   * **Expected:** Timestamped logs arriving from Campus, Cloud, and Transit devices.

## ⚠️ Simulation Scope & Limitations

Because Cisco Packet Tracer is a network simulation tool rather than a cloud hypervisor, real-world cloud constructs are mapped as follows (see `docs/Secure_Hybrid_Cloud_Network_PRD.md` for the full feasibility matrix):

* **Cloud VPCs & Kubernetes Pods:** Represented using dedicated routers, tiered switches, and Server-PT nodes.
* **AWS Security Groups / K8s NetworkPolicies:** Approximated using Extended/Named ACLs and Zone-Based Firewalls (stateless/stateful approximations).
* **Service Mesh / mTLS (Istio/Cilium):** Documented conceptually in the accompanying design report; outside Packet Tracer's native protocol stack.

## 👥 Team & Ownership Model

Built using a vertical-ownership model for the **Cisco Virtual Internship 2026** (see individual reports in `report/`):

* **Member A — Campus Network & Identity Lead:** On-prem VLANs, Inter-VLAN routing, DHCP/DNS, RADIUS AAA, Campus Edge Firewall, Research DB ACLs.
* **Member B — Cloud Segmentation & Firewall Lead:** Cloud Edge NGFW, `VPC-1` 3-tier subnets, `VPC-2` isolation, Security Group ACL mappings.
* **Member C — Connectivity & Observability Lead:** Transit Hub routing, Site-to-Site IPsec VPN, Faculty Remote-Access VPN, centralized Syslog & NTP.

## 📄 License

This project is created for educational and capstone demonstration purposes under the Cisco Virtual Internship 2026 program.
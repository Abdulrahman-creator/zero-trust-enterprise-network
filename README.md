# Enterprise Zero-Trust Network Architecture & Hardening Blueprint

## Project Overview
This repository showcases the end-to-end design, implementation, and cryptographic hardening of a medium-sized enterprise campus network. Built on **Zero-Trust Network Architecture (ZTNA)** principles, this project demonstrates a shift away from traditional perimeter-only security to a model that strictly enforces identity verification, strict structural segmentation, and explicit Layer 2/3 access controls.

---

## Implementation Journey (Progressive Lab Methodology)
To ensure structural integrity and professional configuration management, the network was engineered across 5 distinct, validated lab phases:

*   **Lab 1: Physical Topology & Native 802.1Q Trunking**
    *   Established a scalable, multi-tier switching backbone using a Layer 3 distribution switch (`Core-Switch`) linked to departmental access layers.
    *   Isolated inter-switch administrative control frames by configuring explicit 802.1Q trunks with a dedicated Native VLAN (`VLAN 99`) to mitigate VLAN hopping vulnerabilities.
*   **Lab 2: Data-Link Layer Hardening (Port Security)**
    *   Mitigated unauthorized physical intrusion vectors by enforcing strict MAC-address port security.
    *   Configured access ports to dynamically lock, utilize `sticky` MAC learning parameters, and automatically execute an administrative `shutdown` violation policy upon detection of rogue hardware interfaces.
*   **Lab 3: High-Performance Distribution Routing via SVIs**
    *   Replaced legacy Router-on-a-Stick mechanisms with multi-gigabit hardware-rate routing using **Switch Virtual Interfaces (SVIs)** on the Core layer to minimize latency.
*   **Lab 4: Zero-Trust Network Access (ZTNA) Traffic Control Policies**
    *   Implemented strict lateral movement barriers using Extended Access Control Lists (ACLs). 
    *   Enforced explicit isolation policies: departmental endpoints (`HR_Zone` and `Finance_Zone`) are strictly blocked from inter-departmental visibility and lateral access, possessing restricted egress access exclusively to central infrastructure resources (`AAA-Server`).
*   **Lab 5: Control Plane Hardening & Management Filtering**
    *   Eliminated clear-text management vectors by completely disabling Telnet and enforcing encrypted **SSHv2** sessions across all virtual terminal lines (`VTY`).
    *   Protected the control plane by applying standard access-class filters, restricting terminal access exclusively to the authorized administrative subnet (`IT_Support`).

---

## Network Architecture & Structural Schema

![Network Topology](./topology.png)

### Logical Segmentation Breakdown

| Departmental Security Zone | VLAN ID | Network Subnet | Default Gateway | Policy Constraints |
| :--- | :--- | :--- | :--- | :--- |
| **HR_Zone** | 10 | 192.168.10.0/24 | 192.168.10.1 | Allowed to AAA-Server; Local segmentation active. |
| **Finance_Zone** | 20 | 192.168.20.0/24 | 192.168.20.1 | Allowed to AAA-Server; Isolated from HR. |
| **IT_Support** | 40 | 192.168.40.0/24 | 192.168.40.1 | Unrestricted administrative access. Full SSH clearance. |
| **Central_Services** | 50 | 192.168.50.0/24 | 192.168.50.1 | DMZ identity management core (AAA Server destination). |
| **Out_Of_Band_Mgmt** | 99 | 192.168.99.0/24 | 192.168.99.1 | Secure Native VLAN for infrastructure backbone control. |

---

## Technical Validation & Verification

![Verification Log](./verification.png)

*   **Layer 2 Security Validation:** Confirmed via `show port-security interface` execution showing strict violation operational modes.
*   **Layer 3 Access Control Validation:** Verified via endpoint ICMP testing; unauthorized cross-department packet flows yield immediate `Destination host unreachable` drops.
*   **Control Plane Verification:** Validated secure access parameters via successful administration SSH login from the IT zone, while tracking immediate session rejection from non-authorized subnets.

# Design and Implementation of a Secure Multi-Tier Campus Network for University Department Integration
##  Project Overview
This project presents the comprehensive design, structural configuration, and security enforcement of a hierarchical campus network infrastructure, tailored for academic department integration. Using **Cisco Packet Tracer**, this enterprise-grade network models a real-world university environment, seamlessly integrating three distinct functional sectors while executing strict traffic engineering and access control mechanisms at the network edge.
The project demonstrates mastery over networking methodologies, including V Core/Distribution layer switching routing, Inter-VLAN traffic segmentation, automated dynamic IP addressing, and edge filtering via Extended Access Control Lists (ACLs).
---
##  Network Architecture & Topology Breakdown
The infrastructure follows a classic multi-tier Cisco hierarchical model, ensuring high availability, scalability, and clean traffic domains:
1. **Edge/Gateway Layer (Cisco ISR 4331 Router):** Handled central routing boundaries and executed "Router-on-a-Stick" to facilitate scalable Inter-VLAN communication. It also serves as the structural DHCP server for dynamic subnet environments.
2. **Core / Distribution Layer (Catalyst 3650 Layer 3 Switch):** Configured with IP routing enabled, acting as the high-speed transit node for multi-VLAN trunks connecting lower layers to the primary gateway.
3. **Access Layer (Catalyst 2960 Switch):** Manages end-user edge access, mapping physical ports to designated departmental logical boundaries (VLANs).
4. **Wireless Edge (Home Wireless Router):** Integrates an independent local Wi-Fi cell into the campus backbone, protecting mobile devices through an internal subnet structure while enabling perimeter routing.
### Network Design Diagram
![Network Topology](topology.png)
---
## Core Technical Configurations
### 1. Inter-VLAN Routing & DHCP Pools (Main Router)
Sub-interfaces were established to trunk multi-encapsulation (`dot1q`) data lines. A specialized DHCP pool automates addressing for computational assets inside the IT Lab.
Commands: 
''interface gigabitEthernet 0/0/1.20
 encapsulation dot1Q 20
 ip address 192.168.10.65 255.255.255.192
!
ip dhcp pool IT_LAB_POOL
 network 192.168.10.64 255.255.255.192
 default-router 192.168.10.65
 ip dhcp excluded-address 192.168.10.65''
### 2. Multi-Switch Trunking (Core L3 3650 & Access 2960)
Trunk native validation and allowed list restrictions were hardcoded to guarantee zero-packet leakage across cross-tier connections.
Commands:
''interface gigabitEthernet 1/0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30''
 ### 3. Edge Perimeter Security (Extended Access Control Lists)
An Extended Access Control List (ACL 101) was strategically bound to the inbound interface of VLAN 30. This ensures that wireless nodes cannot run ICMP/IP sweeps or access high-security assets in the Admin Block, keeping critical data safe from unauthorized edge users.
Commands: 
''access-list 101 deny ip 192.168.10.128 0.0.0.63 192.168.10.0 0.0.0.63
access-list 101 permit ip any any
interface gigabitEthernet 0/0/1.30
 ip access-group 101 in''

### Deployment Verification & Network Testing
To ensure full operational capabilities, rigorous endpoint validation tests were conducted:
### 1. Dynamic Addressing Check
The automated IT Lab endpoints fetch their IP properties directly from the Router core. The binding succeeds with 100% precision.
![Dynamic Address](Dynamic Address.png)

### 2. Successful Inter-VLAN Connectivity Test
Running a network echo validation from IT Lab PC 1 to Admin PC 1 displays successful ICMP round trips, proving active multi-tier routing.
![Testing IT Lab Pc1](Testing IT Lab Pc1.png)

### 3. Perimeter Edge Block Validation (ACL Testing)
When executing an echo request from Laptop0 (Wireless) targeting the high-privilege Admin PC 1, the Extended ACL intercepts the datagram at the edge, returning a definitive blocking response.
![After ACL on wireless](After ACL on wireless.png)

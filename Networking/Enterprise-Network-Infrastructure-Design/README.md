# Enterprise Network Infrastructure Design

**University:** University of Houston  
**Course:** CIS 2347  
**Completed:** April 2025  
**Project Type:** Academic Network Design

## Project Overview

Designed an enterprise network infrastructure proposal for an eight-story university residence hall consisting of 162 residential apartments, administrative offices, meeting rooms, and a centralized server room.

The project focused on developing a secure, scalable, and reliable network architecture that supports wired and wireless connectivity while addressing network security, performance, and future expansion.

## Project Highlights

| Component | Specifications |
| --- | --- |
| Building | 8 floors |
| Residential Units | 162 apartments |
| Network Segmentation | 5 VLANs |
| Wired Connectivity | 1 Gbps Ethernet |
| Residential Network Drops | 648 data and VoIP connections |
| Wireless Networks | 2.4 GHz and 5 GHz |
| Backbone | Fiber optic infrastructure |
| Authentication | Separate employee and resident services |

## Project Objectives

- Design LAN infrastructure for all eight floors.
- Develop a hierarchical network architecture.
- Plan wired and wireless network coverage.
- Design VLAN segmentation and IP addressing.
- Establish network security and access control policies.
- Research enterprise networking equipment.
- Develop an equipment and infrastructure cost assessment.

## Technologies and Tools

- Microsoft Visio
- Cisco Catalyst Routers and Switches
- Cisco Firepower Firewall
- TCP/IP and Subnetting
- VLANs and Inter-VLAN Routing
- DHCP and DHCP Relay
- Active Directory
- Voice over IP (VoIP)
- Power over Ethernet (PoE)
- Cat6a Ethernet Cabling
- Fiber Optic Cabling
- Wireless Access Points

## Network Architecture

The proposed network utilizes a hierarchical architecture with core, distribution, and access layers.

The Main Distribution Facility (MDF), located on the first floor, houses the primary networking equipment and centralized servers. Floor-level access switches connect to the backbone infrastructure through fiber optic uplinks.

The proposed infrastructure includes:

- Core and backbone switches
- Floor-level access switches
- Router connecting to the campus backbone
- Network perimeter firewall
- Centralized DHCP server
- Employee and resident Active Directory servers
- Backup and print servers
- UPS power protection

## VLANs and IP Addressing

| VLAN | Purpose | Network Address | Subnet Mask |
| --- | --- | --- | --- |
| 10 | Wired Data | 172.16.64.0/18 | 255.255.192.0 |
| 20 | VoIP | 172.16.128.0/18 | 255.255.192.0 |
| 30 | Employee and Resident Wi-Fi | 172.16.192.0/18 | 255.255.192.0 |
| 40 | Guest Wi-Fi | 192.168.0.0/24 | 255.255.255.0 |
| 50 | Network Management | 172.16.0.0/24 | 255.255.255.0 |

Each VLAN is assigned a dedicated, non-overlapping subnet to support logical network segmentation, traffic management, and access control.

## Security Considerations

- Logical network segmentation using VLANs
- Perimeter firewall protection
- Restricted guest network access
- Separate employee and resident authentication
- Dedicated network management VLAN
- Restricted administrative access
- Centralized IP address management
- Backup and power protection

## Network Diagrams

The project includes detailed physical network diagrams illustrating equipment placement, structured cabling, wireless access point placement, and estimated wireless coverage.

- First Floor Network Layout
- Second Floor Network Layout
- Residential Floors 3–8
- West Wing Network Layout
- East Wing Network Layout
- MDF and Server Room Architecture
- High-Level Backbone Topology

## Project Deliverables

- Physical network topology diagrams
- Wireless coverage and channel planning
- VLAN and IP addressing plan
- Network equipment selection
- Infrastructure cost assessment
- Final technical report

## Key Takeaways

Through this project, I strengthened my understanding of enterprise network architecture, subnetting, network segmentation, wireless infrastructure, and network security.

I also gained experience translating technical requirements into a comprehensive network design while considering equipment compatibility, scalability, security, performance, and cost.

## Project Status

Completed academic network design proposal. The infrastructure was designed and documented rather than physically deployed.

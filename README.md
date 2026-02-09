# Cisco Packet Tracer Enterprise Network Design

## Overview
This project simulates an enterprise network designed using Cisco Packet Tracer.
The network follows a hierarchical enterprise model that separates access,
distribution, and core routing to improve scalability and manageability.

## Network Topology
- Two departments within the enterprise
- Each department contains:
  - 4 Layer 2 access switches (8 total)
  - End devices connected at the access layer
- Each department is connected to a dedicated multilayer (Layer 3) switch
- Each multilayer switch connects to a router
- The two routers are connected to each other to enable inter-department
  and enterprise-wide communication

## Architecture
- Access Layer: Layer 2 switches providing end-device connectivity
- Distribution Layer: Multilayer switches performing inter-VLAN routing
- Core / Routing Layer: Two routers providing backbone connectivity between
  departments

## Concepts and Technologies Used
- Cisco Packet Tracer
- Layer 2 Switching
- Layer 3 Switching (Multilayer Switches)
- VLANs
- Inter-VLAN Routing
- IP Addressing and Subnetting
- Enterprise Network Hierarchical Design

- ## How to Open
1. Install Cisco Packet Tracer
2. Download the `.pkt` file from this repository
3. Open the file to explore the enterprise network topology and routing


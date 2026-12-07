# cisco-enterprise-network-redundancy-lab
Redundant enterprise network using Cisco Packet Tracer, featuring HSRP, RSTP, OSPF, VTP, VLANs, DHCP, Layer 3 routing and failover testing.
# Cisco Enterprise Network – High Availability & Redundancy Lab

## Project Overview

This project demonstrates the design, configuration, and testing of a redundant enterprise network using Cisco Packet Tracer.

The main objective was to maintain network connectivity even during multiple switch failures by implementing Layer 2 redundancy, gateway redundancy, and dynamic routing.

## Network Topology

![Network Topology](screenshots/network-topology.png)

## Technologies Implemented

| Technology | Purpose |
|---|---|
| VLAN | Network segmentation |
| VTP | VLAN database synchronization |
| 802.1Q Trunking | Transporting multiple VLANs between switches |
| Rapid PVST+ | Loop prevention and Layer 2 redundancy |
| SVI | Inter-VLAN routing |
| HSRP v2 | Default gateway redundancy |
| OSPF | Dynamic routing and alternative path selection |
| DHCP | Automatic IP address assignment |
| DHCP Relay | Forwarding DHCP requests across networks |
| Routed Ports | Layer 3 connectivity using physical switch interfaces |

## Network Architecture

- 1 Cisco router
- 4 multilayer switches
- 2 Layer 2 access switches
- Centralized DHCP server
- Multiple end-user devices
- Redundant network links

## VLAN and HSRP Configuration

| VLAN | Subnet | Virtual Gateway | Preferred Active Switch |
|---|---|---|---|
| VLAN 1 | 192.168.1.0/24 | 192.168.1.1 | SW1 |
| VLAN 10 | 192.168.10.0/24 | 192.168.10.1 | SW1 |
| VLAN 20 | 192.168.20.0/24 | 192.168.20.1 | SW2 |

HSRP priorities and preemption were configured to distribute gateway responsibilities between SW1 and SW2 while providing automatic failover.

## Layer 3 Connectivity

Physical interfaces on the multilayer switches were converted into routed ports using the `no switchport` command.

OSPF Area 0 was implemented to exchange routing information and support alternative routing paths.

## Network Failure and Recovery Test

To validate network redundancy, a continuous ping was initiated from PC0 to 8.8.8.8 within the simulated network.

The interfaces on SW1 and SW3 were then disabled to simulate simultaneous equipment failures.

![Switch Failure](screenshots/switch-failure.png)

### Test Results

- Connectivity was successful before the failure.
- Five consecutive ping requests timed out during network recovery.
- Connectivity was automatically restored through the remaining network paths.
- No manual changes to the end-device gateway were required.

![Failover Test](screenshots/failover-ping-test.png)

The test demonstrates successful network recovery following multiple switch failures, with a temporary interruption during convergence.

## Skills Demonstrated

- Enterprise network design
- Layer 2 and Layer 3 switching
- Dynamic routing
- Network redundancy
- Gateway failover
- Network troubleshooting
- High availability testing

## Tools

Cisco Packet Tracer

## Author

Sepideh Ghorbani

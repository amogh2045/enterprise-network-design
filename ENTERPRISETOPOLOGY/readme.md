# Enterprise Multi-Site Network Design

A hands-on enterprise network design and implementation project built using **Cisco Packet Tracer**.

## Project Overview

This project demonstrates the design and configuration of a multi-site enterprise network connecting a Head Office (HQ), ISP and three branch locations: Site-A, Site-B and Site-C.

The main objective was to establish communication between all locations while implementing network segmentation, dynamic routing, traffic control and Layer 2 security.

## Network Topology

The simulated enterprise network includes:

- Head Office (HQ)
- Internet Service Provider (ISP)
- Site-A
- Site-B
- Site-C
- Central DNS, Web and FTP servers
- Multiple routers, switches and end devices

## Technologies Implemented

- **VLANs:** Network segmentation between departments.
- **VTP:** VLAN management across Site-B switches.
- **Trunking:** VLAN communication between switches.
- **Port Security:** Control over devices connected to switch ports.
- **DHCP Snooping:** Protection against unauthorized DHCP servers.
- **Inter-VLAN Routing:** Router-on-a-Stick at Site-A and Layer 3 SVI routing at Site-C.
- **Multi-Area OSPF:** Dynamic routing between different sites.
- **PAT:** Sharing a public IP address for multiple internal devices.
- **Access Control Lists (ACLs):** Restricting access to selected HQ servers.

## Security Implementation

The project includes multiple security configurations:

- Unused switch ports moved to VLAN 900.
- Native VLAN 999 configured on the applicable site switches.
- Site-C configured with native VLAN 20 because of its hub connection.
- Port security applied to used switch ports.
- DHCP Snooping configured at Site-B.
- ACLs used to restrict access to HQ Web and FTP servers.

## Routing and Connectivity

Multi-area OSPF was implemented to allow dynamic route exchange between the enterprise sites.

The network was tested for communication within VLANs, between VLANs and across different sites.

The central DNS server was configured with IP address `172.16.0.22`.

## Troubleshooting

This project involved more than 20 hours of configuration, testing and troubleshooting.

One of the major troubleshooting exercises involved an OSPF configuration mix-up between the Site-C router and its Layer 3 core switch.

DHCP address assignment issues were also investigated by checking VLAN assignments and DHCP Snooping trusted ports.

These experiences helped improve my understanding of real-world networking concepts and systematic troubleshooting.


## Repository Contents

- `enterprise-topology.pkt` – Complete Cisco Packet Tracer project.
- `Topology.png` – Visual representation of the enterprise network.
- `configuration.txt` – Network configuration commands and notes.
- `project-summary.txt` – Project overview, concepts implemented, connections and troubleshooting details.
- `README.md` – Main project documentation.


## Tools Used

- Cisco Packet Tracer
- Networking CLI
- Cisco IOS commands

## Learning Outcome

This project provided practical experience in enterprise network design, routing, switching, network security and troubleshooting.

**Note:** This is an educational simulation project developed using Cisco Packet Tracer.

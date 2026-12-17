Our Enterprise Network – Complete Summary
1. ISP to HQ
We connected the ISP router to the Datacenter HQ router using a WAN connection.

Why? To provide internet connectivity to the company's internal network.

We also represented an external server (google.com) to test external connectivity.
2. HQ – Main Data Center
At HQ, we connected:
- HQ router → HQ Core Switch → HQ Access Switch.
- DNS Server (172.16.0.22).
- FTP Server (172.16.0.23).
- Web Server (172.16.0.24).
Why? HQ acts as the central location for company resources. Branch offices can access the required servers through the WAN.
3. HQ to Site-A, Site-B and Site-C
We connected the routers using WAN links.
- HQ ↔ Site-A
- Site-A ↔ Site-B
- Site-B ↔ Site-C
- HQ ↔ Site-C
- ISP ↔ HQ
Why? These connections allow different office locations to communicate.

We configured OSPF so routers could automatically learn routes to other networks instead of manually adding every route.
4. Site-A – Router-on-a-Stick
We connected:

PCs → Site-A Access Switch → Site-A Switch → Site-A Router.

We created VLANs 200, 300 and 400 and configured router subinterfaces for inter-VLAN routing.

Why? To separate different network groups while allowing controlled communication between them.

We also configured switch security features such as port security, native VLAN and unused-port isolation.
5. Site-B – Switch Network
We connected:

Site-B Router → SW-7 → SW-8 → SW-9 → SW-10.

We also connected SW-8 to SW-11 and SW-11 to SW-12.

Additionally:
- Internal DHCP Server → SW-7.
- VTP Server → SW-7.
- PCs connected to the access switches.
Why? To provide connectivity to multiple devices and manage VLAN information across switches using VTP.

We configured DHCP snooping to protect against unauthorized DHCP servers.
6. Site-C – Layer 3 Switching
We connected:

Site-C Router → Site-C Core Switch → Access Switches → PCs and laptops.

We created VLANs 20, 30 and 40 and configured SVIs with ip routing.

Why? The Layer 3 switch handles communication between VLANs without requiring an external router for every VLAN-to-VLAN connection.

We also configured the required ACL to block access to the HQ Web Server.
7. PAT and ACL Security
At HQ, we configured PAT using public IP 87.0.0.2.

Why? Multiple internal devices can share one public IP to access the internet.

We configured ACLs:
- Site-A → Block HQ FTP Server.
- Site-B → Block HQ FTP and Web Servers.
- Site-C → Block HQ Web Server.
Why? Different locations should only access the resources permitted by the company's requirements.
8. How does the complete network work?
ISP / Internet

HQ – Central Data Center

DNS • FTP • Web • PAT

WAN connections + OSPF

Site-A

VLANs + Router-on-a-Stick


Site-B

Switches + VTP + DHCP


Site-C

VLANs + Layer 3 SVI



Simplified view of your actual multi-site design.
For example, when a Site-A employee wants to access the HQ Web Server:
1. The PC sends traffic to its default gateway.
2. The router checks where the destination network is located.
3. OSPF-learned routes help forward the traffic towards HQ.
4. The relevant ACL determines whether access is allowed.
5. If permitted, the employee reaches the Web Server.
9. What is the main purpose of this project?
To build a multi-location company network where:
- Different offices can communicate.
- Departments remain logically separated.
- Employees can access required company servers.
- Internet connectivity is available.
- Unauthorized access is restricted.
- Network traffic can be managed and monitored.
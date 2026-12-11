# ABC Associates Ltd. – Network Design Project
## Cisco Packet Tracer – README

### 1. Project Overview

This project implements a multi-site enterprise network for ABC Associates Ltd. across six locations in Egypt: Cairo, Alexandria, Tanta, Luxor, Helwan, and Mansoura.

The network design uses VLANs, trunk links, inter-VLAN routing, STP, WAN connections, static routing, ACLs, and centralized network services.

The total number of employees according to the university assignment is **238 employees**.

### 2. Alexandria Branch – LAN Completed

Alexandria has been configured with:

- One Cisco 2911 router (`R-ALEX`).
- Three Cisco 2960 switches: `ALX-F1`, `ALX-F2`, and `ALX-F3`.
- PCs representing the 48 employees and one printer.
- VLANs configured:

| VLAN | Department |
|---|---|
| 10 | R&D |
| 30 | Sales & Marketing |
| 40 | Engineering |
| 50 | Accounting |
| 80 | Printers |
| 99 | Management |

Completed configurations:

- Trunk links configured between switches.
- STP configured with `ALX-F1` as the Root Bridge.
- Router-on-a-Stick configured on R-ALEX.
- Default gateways configured for all VLANs.
- Management IP addresses assigned to all three switches.
- Printer VLAN configured.
- Employee PCs configured to use DHCP.

#### Alexandria DHCP Configuration

The DHCP server is located in Cairo (`192.168.70.10`).

Four additional DHCP pools were created:

| Pool | Gateway | Starting IP |
|---|---|---|
| ALEX_VLAN10 | 192.168.10.1 | 192.168.10.100 |
| ALEX_VLAN30 | 192.168.30.1 | 192.168.30.100 |
| ALEX_VLAN40 | 192.168.40.1 | 192.168.40.100 |
| ALEX_VLAN50 | 192.168.50.1 | 192.168.50.100 |

All pools use:
- Subnet Mask: `255.255.255.0`
- DNS Server: `192.168.70.11`

DHCP Relay was configured on R-ALEX subinterfaces:
- G0/0.10
- G0/0.30
- G0/0.40
- G0/0.50

All use:
`ip helper-address 192.168.70.10`

#### Alexandria–Cairo Connectivity

The following static routes were configured:

- On R-CAIRO, routes to Alexandria employee VLANs through `10.0.0.2`.
- On R-ALEX, a return route to the Cairo Server LAN (`192.168.70.0/24`) through `10.0.0.1`.

Tests performed:
- DHCP successfully tested on Alexandria VLAN 30 and VLAN 10.
- Employee devices configured for DHCP.
- Ping from R-ALEX to DHCP Server (`192.168.70.10`) successful.
- Ping from Alexandria PCs to Cairo DNS Server (`192.168.70.11`) successful.
- Ping from Alexandria PCs to Cairo WEB Server (`192.168.70.12`) successful.

**Status: Alexandria LAN and its connectivity to Cairo are completed and tested.**

### 3. Cairo Core Network – Completed

Two Cisco 3560 core switches are used:

- `CORE-1` – Primary Root Bridge.
- `CORE-2` – Secondary Core.

Both core switches are connected through redundant trunk links.

Cairo access switches are connected to the core switches, providing redundant paths.

STP configuration:
- CORE-1 priority configured as 24576 for the required VLANs.
- CORE-2 priority configured as 28672.
- CORE-1 confirmed as Root Bridge.
- CORE-2 uses Fa0/1 as Root Port.
- The redundant path on CORE-2 Fa0/2 is blocked by STP where appropriate.

STP was verified using `show spanning-tree`.

### 4. Cairo Server LAN – Completed

A dedicated Server LAN is connected to the Cairo core network.

VLAN 70 (`SERVERS`) was created.

Seven servers have static IP addresses:

| Server | IP Address |
|---|---|
| DHCP-SRV | 192.168.70.10 |
| DNS-SRV | 192.168.70.11 |
| WEB-SRV | 192.168.70.12 |
| FILE-SRV | 192.168.70.13 |
| MAIL-SRV | 192.168.70.14 |
| AAA-SRV | 192.168.70.15 |
| PRINT-SRV | 192.168.70.16 |

All servers use:
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.70.1`
- DNS: `192.168.70.11`

R-CAIRO subinterface `G0/1.70` is configured with gateway `192.168.70.1`.

Server connectivity and gateway tests were successful.

### 5. Cairo Main Building – Floors 1 and 2 Configured

Cairo department VLANs:

| VLAN | Department | Subnet | Gateway |
|---|---|---|---|
| 10 | R&D | 192.168.110.0/24 | 192.168.110.1 |
| 20 | Customer Support | 192.168.120.0/24 | 192.168.120.1 |
| 30 | Sales & Marketing | 192.168.130.0/24 | 192.168.130.1 |
| 40 | Engineering | 192.168.140.0/24 | 192.168.140.1 |
| 50 | Accounting | 192.168.150.0/24 | 192.168.150.1 |
| 70 | Servers | 192.168.70.0/24 | 192.168.70.1 |
| 80 | Printers | 192.168.180.0/24 | 192.168.180.1 |
| 99 | Management | 192.168.199.0/24 | 192.168.199.1 |

Completed work:

- Department VLANs created.
- Access ports assigned to the appropriate departments.
- Trunk links configured between access switches and core switches.
- Redundant links checked using STP.
- R-CAIRO subinterfaces configured for the required VLANs.
- DHCP Relay configured on employee VLANs 10, 20, 30, 40, and 50.
- Employee PCs on Floors 1 and 2 configured for DHCP.
- Floor 1 and Floor 2 printers configured with static IP addresses.

Cairo switch management addresses include:

| Switch | Management IP |
|---|---|
| Floor 1 Access Switch 1 | 192.168.199.4 |
| Floor 1 Access Switch 2 | 192.168.199.5 |
| Floor 2 Access Switch 1 | 192.168.199.6 |
| Floor 2 Access Switch 2 | 192.168.199.7 |

VLAN 99 is reserved for network management.

DHCP tests were successful on employee PCs from the configured department VLANs. Gateway and DNS connectivity were also tested.

**Note:** Cairo Floor 3 and the separate Administration Building have not yet been completed.

### 6. DHCP Configuration

The central DHCP server is `192.168.70.10`.

The original Cairo DHCP pool is:
- Pool Name: `CAIRO_LAN`
- Gateway: `192.168.70.1`
- DNS: `192.168.70.11`
- Start IP: `192.168.70.100`
- Subnet Mask: `255.255.255.0`
- Maximum Users: 100

Additional pools were created for Alexandria VLANs 10, 30, 40, and 50.

DHCP Relay is configured on the Cairo and Alexandria employee VLAN subinterfaces.

### 7. WAN – Cairo and Alexandria

A serial WAN connection is configured between the two routers:

| Router | Interface | IP Address |
|---|---|---|
| R-CAIRO | S0/0/0 | 10.0.0.1/30 |
| R-ALEX | S0/0/0 | 10.0.0.2/30 |

Both interfaces are up/up.

Router-to-router connectivity was tested successfully.

Static routing between Cairo and Alexandria has been configured and tested through successful access to Cairo servers from Alexandria PCs.

### 8. Remaining Work in Cairo

The following tasks are still required:

1. Configure and test ACLs to protect sensitive resources and the Management VLAN without preventing required communication between departments.
2. Build the separate Administration Building.
3. Configure VLAN 60 for the Administration Group.
4. Configure the Administration Building switches, access ports, trunks, and router connectivity.
5. Complete Cairo Main Building Floor 3, including the required R&D and Sales & Marketing departments.
6. Verify all employee numbers and department distribution against the university assignment.
7. Test all required server services, including DNS, WEB, FILE, MAIL, AAA, and printing.
8. Configure remote access for authorized employees.

### 9. Remaining Work in Other Branches

The following branches still need to be completed:

**Tanta**
- Router: `R-TANTA`
- Switches: `TAN-SW1`, `TAN-SW2`, `TAN-SW3`
- 8 R&D employees
- 2 Customer Support employees
- 2 Sales & Marketing employees
- Located on the third floor.

**Luxor**
- Router: `R-LUXOR`
- Switches: `LUX-SW1`, `LUX-SW2`, `LUX-SW3`
- 16 R&D employees
- 1 Accounting employee
- 1 Sales & Marketing employee
- 4 Engineering employees
- Located on the second floor.

**Helwan**
- Router: `R-HELWAN`
- Switches: `HEL-SW1`, `HEL-SW2`, `HEL-SW3`
- 14 R&D employees
- 10 Engineering employees
- 1 Accounting employee
- 3 Sales & Marketing employees
- Located on the first floor.

**Mansoura**
- Router: `R-MANSOURA`
- Switches: `MAN-SW1`, `MAN-SW2`, `MAN-SW3`
- 8 R&D employees
- 6 Engineering employees
- 1 Accounting employee
- 3 Sales & Marketing employees
- Located on the first floor.

For each branch, the following work is required:
- Configure VLANs and access ports.
- Configure trunk links.
- Configure Router-on-a-Stick and VLAN gateways.
- Configure STP and choose an appropriate Root Bridge.
- Configure DHCP Relay and DHCP pools as required.
- Configure WAN connectivity to Cairo.
- Configure static routes in both directions.
- Test connectivity between branch PCs and Cairo servers.

### 10. University Assignment Requirements Still to Verify

The final implementation must satisfy these requirements:

- Six connected locations across Egypt.
- Department separation using VLANs and IP subnetting.
- Separate rooms and appropriate network access for departments.
- Redundant switch topology using loops and STP.
- Static routing that allows communication between all LANs in both directions.
- ACLs to protect sensitive resources.
- Centralized Data Center in Cairo.
- DHCP, DNS, remote access, file sharing, authentication, email, and printing services.
- Support for servers, employee workstations, and video conferencing.
- Capacity for 10% employee growth every two years.

The report must be 500–750 words and explain the design decisions, addressing, VLANs, STP, routing, and ACL rationale.

### 11. Important Notes for the Next Person

- Continue using the existing `.pkt` file. Do not rebuild completed sections.
- Save a backup before major changes.
- Do not remove existing cables or devices without checking their purpose.
- Do not disable STP.
- Preserve the existing device names and cable connections.
- Check existing interface configurations before assigning new IP addresses.
- Do not repeat DHCP configuration already completed in Cairo and Alexandria.
- Keep employee counts and departments consistent with the university assignment.
- Verify the actual cable and port connections before making configuration changes.

**Current Status:**
- Alexandria LAN: Completed and tested.
- Cairo Core Network: Completed and tested.
- Cairo Server LAN: Configured and tested for basic connectivity.
- Cairo Main Building Floors 1 and 2: Configured and tested.
- Cairo–Alexandria WAN and routing: Configured and tested.
- Cairo ACLs: Pending.
- Cairo Administration Building: Pending.
- Cairo Main Building Floor 3: Pending.
- Tanta, Luxor, Helwan, and Mansoura: Pending.
- Remaining server application services and final end-to-end testing: Pending.
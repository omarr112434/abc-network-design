# ABC Associates: Enterprise Network Design

A working Cisco Packet Tracer prototype of a six-site company network. Team project for Principles of Network Design (26CSCN03H) at The British University in Egypt, December 2026.

**Team:** Omar Hany, Mohamed Ahmed, Mohamed Ashraf

## The brief

ABC Associates makes digital TV products at six sites in Egypt: a two-building head office in Cairo and branches in Alexandria, Tanta, Mansoura, Helwan and Luxor. The network had to give each of the 238 employees a PC, run every service from Cairo, and leave room for 10% growth every two years.

## The design

- **Scale:** 291 devices and 304 cables
- **WAN:** hub-and-spoke serial links. R-CAIRO (Cisco 2911) is the hub, so every branch is one hop from the data centre.
- **LAN:** in Cairo, seven 2960 access switches each uplink to two 3560 core switches. Every branch has three switches in a ring.
- **Switching:** a VLAN per department, 802.1Q trunks and router-on-a-stick. PVST+ has a planned root in every loop, so no single switch or cable failure inside a building cuts users off.
- **Routing:** static routes. Each branch has a default route to Cairo, and R-CAIRO holds 29 branch routes.
- **Security:** extended ACLs that protect Accounting and the servers, SSH-only device management checked by RADIUS, port security, and an ASA 5506-X firewall with PAT that publishes only the web server (static NAT).
- **Services in the Cairo data centre:** DHCP (24 pools, relayed from every site), DNS, a web sales app, FTP file sharing, e-mail, RADIUS and printing.

## My part

I drew the network diagram for our proposal, then built the physical topology in Packet Tracer: placed and named the devices, added the serial modules, and connected and documented every cable ([CABLES.md](CABLES.md)). I also set up our GitHub workflow and merged the team's configurations into the master file. My teammates configured the devices and services.

## What's in the repo

| File / folder | What it is |
|---|---|
| `ABC_Network.pkt` | The Packet Tracer file (Packet Tracer 9.0.1 or newer) |
| `CABLES.md` | Every cable and the port at each end |
| `configs/` | All device configurations as text |
| `report/` | The project report (PDF and Word) |

## What we would add next

OSPF instead of static routes, a second Cairo router with HSRP, backup WAN links, and a VPN for remote staff.

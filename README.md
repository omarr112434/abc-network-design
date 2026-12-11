# ABC Associates – Network Design Project

Group project for **26CSCN03H Principles of Network Design** (Cisco Packet Tracer 9.0.1).

Team: Omar Hany, Mohamed Ahmed, Mohamed Ashraf.

## What is in this repo

| File / folder | What it is |
|---|---|
| `ABC_Network.pkt` | The **one master** Packet Tracer file. Only one copy, always this name. |
| `CABLES.md` | Every cable and the exact port at each end. Use these port names in your configs. |
| `configs/` | One `.txt` file per device with its commands, e.g. `configs/R-CAIRO.txt`. Backup of the configs. |
| `Readme2.txt` | Mohamed's notes on the configs done so far and what is left. |

## Progress

- [x] Topology: 226 devices placed and named, serial modules added, 239 cables connected (Omar)
- [ ] Device configs (routers, switches, firewall): in progress (Mohamed: Alexandria, Cairo cores, Floors 1-2, data center). See `Readme2.txt`
- [ ] Server services (DHCP, DNS, web, mail, FTP, AAA)
- [ ] Tests and screenshots
- [ ] Final report (written in Google Docs, not here)

## Rules

1. **One person works on `ABC_Network.pkt` at a time.** A `.pkt` file can't be merged. Say "I have the file" in the group before you start and "done" after you upload it.
2. **Download the latest version right before you start.**
3. **Upload it with the same name** (`ABC_Network.pkt`). Upload the `.pkt` itself, not a zip. Don't rename it or add a second copy. GitHub keeps every old version, so we can go back if something breaks.
4. **Write a clear message** with every upload, e.g. "Added Cairo switch configs".
5. **Everyone uses Packet Tracer 9.0.1.** A file saved in a newer version won't open in an older one.
6. **Don't move a cable or port** without telling the group. The configs depend on them (see `CABLES.md`).
7. **Save your commands in `configs/`** as `.txt` files too. If the `.pkt` breaks, we paste them back in minutes.
8. **The repo is private.** Don't share the link outside the group.

## How to download and upload (no git commands needed)

- **Download:** open the file on GitHub, then click the download button (↓).
- **Upload:** *Add file* → *Upload files* → drag the file in → write a short message → *Commit changes*.
- To upload into `configs/`, open the `configs` folder first, then use *Add file* → *Upload files*.

## How the file is laid out

- **Top row:** the 5 branches, each in its own box (router at the bottom, 3 switches in a triangle, PCs and printer above).
- **Middle:** the data center (Server LAN, Floor 1) on the left, R-CAIRO (WAN hub) + CORE-1/CORE-2 + firewall in the centre, the simulated Internet on the right.
- **Bottom left:** Cairo main building, one switch per floor (CAI-F1, CAI-F2, CAI-F3). Only **R&D + Sales** sit here, as the brief says.
- **Bottom right:** Cairo administration building, 3 switches (CAI-ADM1, CAI-ADM2, CAI-ADM3): **Customer Support 30, Engineering 20, Accounting 10** + the video-conference unit.
- **PCs:** Cairo (110) and Alexandria (48) have one PC per employee, numbered per department (e.g. `CAI-ADM-ENG-PC7`). The exact switch port of every PC is in `CABLES.md`. Tanta, Mansoura, Helwan and Luxor still have one PC per department until Dr. Dina confirms which way she wants it.
- **IT-ADMIN** (CAI-F1 Fa0/22) is the management PC for SSH and the ACL tests.
- **To see which port a cable uses:** hover the mouse over the cable end, or turn on *Options → Preferences → Always Show Port Labels in Logical Workspace*. The full list is in `CABLES.md`.

## Notes

- Red link lights on the routers are normal until the routers are configured (router ports are off by default).
- WAN serial links: **R-CAIRO is the DCE end** (clock side) of all five links.
- At the end we submit one ZIP with the final `ABC_Network.pkt` and the final report.

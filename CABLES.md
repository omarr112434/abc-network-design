# Cable list (92 links)

Every cable in `ABC_Network.pkt` and the exact port at each end.
Use these port names when you write the configs. Do not move a cable without telling the group.

## WAN (serial links to Cairo)

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 1 | R-CAIRO | Serial0/0/0 | R-ALEX | Serial0/0/0 | Serial (DCE at R-CAIRO) |
| 2 | R-CAIRO | Serial0/0/1 | R-TANTA | Serial0/0/0 | Serial (DCE at R-CAIRO) |
| 3 | R-CAIRO | Serial0/1/0 | R-MANSOURA | Serial0/0/0 | Serial (DCE at R-CAIRO) |
| 4 | R-CAIRO | Serial0/1/1 | R-HELWAN | Serial0/0/0 | Serial (DCE at R-CAIRO) |
| 5 | R-CAIRO | Serial0/2/0 | R-LUXOR | Serial0/0/0 | Serial (DCE at R-CAIRO) |

## Cairo

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 6 | CORE-1 | FastEthernet0/3 | CAI-F1 | GigabitEthernet0/1 | Copper straight-through |
| 7 | CORE-1 | FastEthernet0/4 | CAI-F2 | GigabitEthernet0/1 | Copper straight-through |
| 8 | CORE-1 | FastEthernet0/5 | CAI-F3 | GigabitEthernet0/1 | Copper straight-through |
| 9 | CORE-1 | FastEthernet0/6 | CAI-DC | GigabitEthernet0/1 | Copper straight-through |
| 10 | CORE-1 | FastEthernet0/7 | CAI-ADM1 | GigabitEthernet0/1 | Copper straight-through |
| 11 | CORE-1 | FastEthernet0/8 | CAI-ADM2 | GigabitEthernet0/1 | Copper straight-through |
| 12 | CORE-2 | FastEthernet0/3 | CAI-F1 | GigabitEthernet0/2 | Copper straight-through |
| 13 | CORE-2 | FastEthernet0/4 | CAI-F2 | GigabitEthernet0/2 | Copper straight-through |
| 14 | CORE-2 | FastEthernet0/5 | CAI-F3 | GigabitEthernet0/2 | Copper straight-through |
| 15 | CORE-2 | FastEthernet0/6 | CAI-DC | GigabitEthernet0/2 | Copper straight-through |
| 16 | CORE-2 | FastEthernet0/7 | CAI-ADM1 | GigabitEthernet0/2 | Copper straight-through |
| 17 | CORE-2 | FastEthernet0/8 | CAI-ADM2 | GigabitEthernet0/2 | Copper straight-through |
| 18 | CAI-F1-RND-PC | FastEthernet0 | CAI-F1 | FastEthernet0/1 | Copper straight-through |
| 19 | CAI-F1-SALES-PC | FastEthernet0 | CAI-F1 | FastEthernet0/13 | Copper straight-through |
| 20 | IT-ADMIN | FastEthernet0 | CAI-F1 | FastEthernet0/22 | Copper straight-through |
| 21 | CAI-F1-PRINTER | FastEthernet0 | CAI-F1 | FastEthernet0/23 | Copper straight-through |
| 22 | CAI-F2-RND-PC | FastEthernet0 | CAI-F2 | FastEthernet0/1 | Copper straight-through |
| 23 | CAI-F2-SALES-PC | FastEthernet0 | CAI-F2 | FastEthernet0/13 | Copper straight-through |
| 24 | CAI-F2-PRINTER | FastEthernet0 | CAI-F2 | FastEthernet0/23 | Copper straight-through |
| 25 | CAI-F3-RND-PC | FastEthernet0 | CAI-F3 | FastEthernet0/1 | Copper straight-through |
| 26 | CAI-F3-SALES-PC | FastEthernet0 | CAI-F3 | FastEthernet0/13 | Copper straight-through |
| 27 | CAI-F3-PRINTER | FastEthernet0 | CAI-F3 | FastEthernet0/23 | Copper straight-through |
| 28 | DHCP-SRV | FastEthernet0 | CAI-DC | FastEthernet0/1 | Copper straight-through |
| 29 | DNS-SRV | FastEthernet0 | CAI-DC | FastEthernet0/2 | Copper straight-through |
| 30 | WEB-SRV | FastEthernet0 | CAI-DC | FastEthernet0/3 | Copper straight-through |
| 31 | FILE-SRV | FastEthernet0 | CAI-DC | FastEthernet0/4 | Copper straight-through |
| 32 | MAIL-SRV | FastEthernet0 | CAI-DC | FastEthernet0/5 | Copper straight-through |
| 33 | AAA-SRV | FastEthernet0 | CAI-DC | FastEthernet0/6 | Copper straight-through |
| 34 | PRINT-SRV | FastEthernet0 | CAI-DC | FastEthernet0/7 | Copper straight-through |
| 35 | CAI-ADM-SUPPORT-PC | FastEthernet0 | CAI-ADM1 | FastEthernet0/1 | Copper straight-through |
| 36 | CAI-ADM-VC-UNIT | FastEthernet0 | CAI-ADM1 | FastEthernet0/21 | Copper straight-through |
| 37 | CAI-ADM-ENG-PC | FastEthernet0 | CAI-ADM2 | FastEthernet0/1 | Copper straight-through |
| 38 | CAI-ADM-ACCT-PC | FastEthernet0 | CAI-ADM2 | FastEthernet0/15 | Copper straight-through |
| 39 | CAI-ADM-PRINTER | FastEthernet0 | CAI-ADM2 | FastEthernet0/23 | Copper straight-through |
| 40 | R-CAIRO | GigabitEthernet0/1 | CORE-1 | GigabitEthernet0/1 | Copper straight-through |
| 41 | R-CAIRO | GigabitEthernet0/2 | CORE-2 | GigabitEthernet0/1 | Copper straight-through |
| 42 | CORE-1 | FastEthernet0/1 | CORE-2 | FastEthernet0/1 | Copper cross-over |
| 43 | CORE-1 | FastEthernet0/2 | CORE-2 | FastEthernet0/2 | Copper cross-over |

## Alexandria

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 44 | R-ALEX | GigabitEthernet0/0 | ALX-F1 | FastEthernet0/24 | Copper straight-through |
| 45 | ALX-F1 | GigabitEthernet0/1 | ALX-F2 | GigabitEthernet0/1 | Copper cross-over |
| 46 | ALX-F1 | GigabitEthernet0/2 | ALX-F3 | GigabitEthernet0/1 | Copper cross-over |
| 47 | ALX-F2 | GigabitEthernet0/2 | ALX-F3 | GigabitEthernet0/2 | Copper cross-over |
| 48 | ALX-SALES-PC | FastEthernet0 | ALX-F1 | FastEthernet0/1 | Copper straight-through |
| 49 | ALX-ACCT-PC | FastEthernet0 | ALX-F1 | FastEthernet0/15 | Copper straight-through |
| 50 | ALX-RND-PC | FastEthernet0 | ALX-F2 | FastEthernet0/1 | Copper straight-through |
| 51 | ALX-PRINTER | FastEthernet0 | ALX-F2 | FastEthernet0/23 | Copper straight-through |
| 52 | ALX-ENG-PC | FastEthernet0 | ALX-F3 | FastEthernet0/1 | Copper straight-through |

## Tanta

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 53 | R-TANTA | GigabitEthernet0/0 | TAN-SW1 | FastEthernet0/24 | Copper straight-through |
| 54 | TAN-SW1 | GigabitEthernet0/1 | TAN-SW2 | GigabitEthernet0/1 | Copper cross-over |
| 55 | TAN-SW1 | GigabitEthernet0/2 | TAN-SW3 | GigabitEthernet0/1 | Copper cross-over |
| 56 | TAN-SW2 | GigabitEthernet0/2 | TAN-SW3 | GigabitEthernet0/2 | Copper cross-over |
| 57 | TAN-RND-PC | FastEthernet0 | TAN-SW1 | FastEthernet0/1 | Copper straight-through |
| 58 | TAN-SUPPORT-PC | FastEthernet0 | TAN-SW2 | FastEthernet0/1 | Copper straight-through |
| 59 | TAN-PRINTER | FastEthernet0 | TAN-SW2 | FastEthernet0/23 | Copper straight-through |
| 60 | TAN-SALES-PC | FastEthernet0 | TAN-SW3 | FastEthernet0/1 | Copper straight-through |

## Mansoura

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 61 | R-MANSOURA | GigabitEthernet0/0 | MAN-SW1 | FastEthernet0/24 | Copper straight-through |
| 62 | MAN-SW1 | GigabitEthernet0/1 | MAN-SW2 | GigabitEthernet0/1 | Copper cross-over |
| 63 | MAN-SW1 | GigabitEthernet0/2 | MAN-SW3 | GigabitEthernet0/1 | Copper cross-over |
| 64 | MAN-SW2 | GigabitEthernet0/2 | MAN-SW3 | GigabitEthernet0/2 | Copper cross-over |
| 65 | MAN-RND-PC | FastEthernet0 | MAN-SW1 | FastEthernet0/1 | Copper straight-through |
| 66 | MAN-ACCT-PC | FastEthernet0 | MAN-SW1 | FastEthernet0/13 | Copper straight-through |
| 67 | MAN-ENG-PC | FastEthernet0 | MAN-SW2 | FastEthernet0/1 | Copper straight-through |
| 68 | MAN-PRINTER | FastEthernet0 | MAN-SW2 | FastEthernet0/23 | Copper straight-through |
| 69 | MAN-SALES-PC | FastEthernet0 | MAN-SW3 | FastEthernet0/1 | Copper straight-through |

## Helwan

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 70 | R-HELWAN | GigabitEthernet0/0 | HEL-SW1 | FastEthernet0/24 | Copper straight-through |
| 71 | HEL-SW1 | GigabitEthernet0/1 | HEL-SW2 | GigabitEthernet0/1 | Copper cross-over |
| 72 | HEL-SW1 | GigabitEthernet0/2 | HEL-SW3 | GigabitEthernet0/1 | Copper cross-over |
| 73 | HEL-SW2 | GigabitEthernet0/2 | HEL-SW3 | GigabitEthernet0/2 | Copper cross-over |
| 74 | HEL-RND-PC | FastEthernet0 | HEL-SW1 | FastEthernet0/1 | Copper straight-through |
| 75 | HEL-ACCT-PC | FastEthernet0 | HEL-SW1 | FastEthernet0/19 | Copper straight-through |
| 76 | HEL-ENG-PC | FastEthernet0 | HEL-SW2 | FastEthernet0/1 | Copper straight-through |
| 77 | HEL-PRINTER | FastEthernet0 | HEL-SW2 | FastEthernet0/23 | Copper straight-through |
| 78 | HEL-SALES-PC | FastEthernet0 | HEL-SW3 | FastEthernet0/1 | Copper straight-through |

## Luxor

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 79 | R-LUXOR | GigabitEthernet0/0 | LUX-SW1 | FastEthernet0/24 | Copper straight-through |
| 80 | LUX-SW1 | GigabitEthernet0/1 | LUX-SW2 | GigabitEthernet0/1 | Copper cross-over |
| 81 | LUX-SW1 | GigabitEthernet0/2 | LUX-SW3 | GigabitEthernet0/1 | Copper cross-over |
| 82 | LUX-SW2 | GigabitEthernet0/2 | LUX-SW3 | GigabitEthernet0/2 | Copper cross-over |
| 83 | LUX-RND-PC | FastEthernet0 | LUX-SW1 | FastEthernet0/1 | Copper straight-through |
| 84 | LUX-ACCT-PC | FastEthernet0 | LUX-SW1 | FastEthernet0/21 | Copper straight-through |
| 85 | LUX-ENG-PC | FastEthernet0 | LUX-SW2 | FastEthernet0/1 | Copper straight-through |
| 86 | LUX-PRINTER | FastEthernet0 | LUX-SW2 | FastEthernet0/23 | Copper straight-through |
| 87 | LUX-SALES-PC | FastEthernet0 | LUX-SW3 | FastEthernet0/1 | Copper straight-through |

## Internet edge (simulated)

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 88 | R-CAIRO | GigabitEthernet0/0 | FW-CAIRO | GigabitEthernet1/2 | Copper straight-through |
| 89 | FW-CAIRO | GigabitEthernet1/1 | ISP | GigabitEthernet0/0 | Copper straight-through |
| 90 | ISP | GigabitEthernet0/1 | ISP-SW | FastEthernet0/24 | Copper straight-through |
| 91 | INTERNET-WEB | FastEthernet0 | ISP-SW | FastEthernet0/1 | Copper straight-through |
| 92 | REMOTE-LAPTOP | FastEthernet0 | ISP-SW | FastEthernet0/2 | Copper straight-through |

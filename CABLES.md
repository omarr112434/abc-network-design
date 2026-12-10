# Cable list (95 links)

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
| 12 | CORE-1 | FastEthernet0/9 | CAI-ADM3 | GigabitEthernet0/1 | Copper straight-through |
| 13 | CORE-2 | FastEthernet0/3 | CAI-F1 | GigabitEthernet0/2 | Copper straight-through |
| 14 | CORE-2 | FastEthernet0/4 | CAI-F2 | GigabitEthernet0/2 | Copper straight-through |
| 15 | CORE-2 | FastEthernet0/5 | CAI-F3 | GigabitEthernet0/2 | Copper straight-through |
| 16 | CORE-2 | FastEthernet0/6 | CAI-DC | GigabitEthernet0/2 | Copper straight-through |
| 17 | CORE-2 | FastEthernet0/7 | CAI-ADM1 | GigabitEthernet0/2 | Copper straight-through |
| 18 | CORE-2 | FastEthernet0/8 | CAI-ADM2 | GigabitEthernet0/2 | Copper straight-through |
| 19 | CORE-2 | FastEthernet0/9 | CAI-ADM3 | GigabitEthernet0/2 | Copper straight-through |
| 20 | CAI-F1-RND-PC | FastEthernet0 | CAI-F1 | FastEthernet0/1 | Copper straight-through |
| 21 | CAI-F1-SALES-PC | FastEthernet0 | CAI-F1 | FastEthernet0/13 | Copper straight-through |
| 22 | IT-ADMIN | FastEthernet0 | CAI-F1 | FastEthernet0/22 | Copper straight-through |
| 23 | CAI-F1-PRINTER | FastEthernet0 | CAI-F1 | FastEthernet0/23 | Copper straight-through |
| 24 | CAI-F2-RND-PC | FastEthernet0 | CAI-F2 | FastEthernet0/1 | Copper straight-through |
| 25 | CAI-F2-SALES-PC | FastEthernet0 | CAI-F2 | FastEthernet0/13 | Copper straight-through |
| 26 | CAI-F2-PRINTER | FastEthernet0 | CAI-F2 | FastEthernet0/23 | Copper straight-through |
| 27 | CAI-F3-RND-PC | FastEthernet0 | CAI-F3 | FastEthernet0/1 | Copper straight-through |
| 28 | CAI-F3-SALES-PC | FastEthernet0 | CAI-F3 | FastEthernet0/13 | Copper straight-through |
| 29 | CAI-F3-PRINTER | FastEthernet0 | CAI-F3 | FastEthernet0/23 | Copper straight-through |
| 30 | DHCP-SRV | FastEthernet0 | CAI-DC | FastEthernet0/1 | Copper straight-through |
| 31 | DNS-SRV | FastEthernet0 | CAI-DC | FastEthernet0/2 | Copper straight-through |
| 32 | WEB-SRV | FastEthernet0 | CAI-DC | FastEthernet0/3 | Copper straight-through |
| 33 | FILE-SRV | FastEthernet0 | CAI-DC | FastEthernet0/4 | Copper straight-through |
| 34 | MAIL-SRV | FastEthernet0 | CAI-DC | FastEthernet0/5 | Copper straight-through |
| 35 | AAA-SRV | FastEthernet0 | CAI-DC | FastEthernet0/6 | Copper straight-through |
| 36 | PRINT-SRV | FastEthernet0 | CAI-DC | FastEthernet0/7 | Copper straight-through |
| 37 | CAI-ADM-SUPPORT-PC | FastEthernet0 | CAI-ADM1 | FastEthernet0/1 | Copper straight-through |
| 38 | CAI-ADM-VC-UNIT | FastEthernet0 | CAI-ADM1 | FastEthernet0/23 | Copper straight-through |
| 39 | CAI-ADM-ENG-PC | FastEthernet0 | CAI-ADM2 | FastEthernet0/1 | Copper straight-through |
| 40 | CAI-ADM-PRINTER | FastEthernet0 | CAI-ADM2 | FastEthernet0/23 | Copper straight-through |
| 41 | CAI-ADM-SUPPORT-PC2 | FastEthernet0 | CAI-ADM3 | FastEthernet0/1 | Copper straight-through |
| 42 | CAI-ADM-ACCT-PC | FastEthernet0 | CAI-ADM3 | FastEthernet0/12 | Copper straight-through |
| 43 | R-CAIRO | GigabitEthernet0/1 | CORE-1 | GigabitEthernet0/1 | Copper straight-through |
| 44 | R-CAIRO | GigabitEthernet0/2 | CORE-2 | GigabitEthernet0/1 | Copper straight-through |
| 45 | CORE-1 | FastEthernet0/1 | CORE-2 | FastEthernet0/1 | Copper cross-over |
| 46 | CORE-1 | FastEthernet0/2 | CORE-2 | FastEthernet0/2 | Copper cross-over |

## Alexandria

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 47 | R-ALEX | GigabitEthernet0/0 | ALX-F1 | FastEthernet0/24 | Copper straight-through |
| 48 | ALX-F1 | GigabitEthernet0/1 | ALX-F2 | GigabitEthernet0/1 | Copper cross-over |
| 49 | ALX-F1 | GigabitEthernet0/2 | ALX-F3 | GigabitEthernet0/1 | Copper cross-over |
| 50 | ALX-F2 | GigabitEthernet0/2 | ALX-F3 | GigabitEthernet0/2 | Copper cross-over |
| 51 | ALX-SALES-PC | FastEthernet0 | ALX-F1 | FastEthernet0/1 | Copper straight-through |
| 52 | ALX-ACCT-PC | FastEthernet0 | ALX-F1 | FastEthernet0/15 | Copper straight-through |
| 53 | ALX-RND-PC | FastEthernet0 | ALX-F2 | FastEthernet0/1 | Copper straight-through |
| 54 | ALX-PRINTER | FastEthernet0 | ALX-F2 | FastEthernet0/23 | Copper straight-through |
| 55 | ALX-ENG-PC | FastEthernet0 | ALX-F3 | FastEthernet0/1 | Copper straight-through |

## Tanta

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 56 | R-TANTA | GigabitEthernet0/0 | TAN-SW1 | FastEthernet0/24 | Copper straight-through |
| 57 | TAN-SW1 | GigabitEthernet0/1 | TAN-SW2 | GigabitEthernet0/1 | Copper cross-over |
| 58 | TAN-SW1 | GigabitEthernet0/2 | TAN-SW3 | GigabitEthernet0/1 | Copper cross-over |
| 59 | TAN-SW2 | GigabitEthernet0/2 | TAN-SW3 | GigabitEthernet0/2 | Copper cross-over |
| 60 | TAN-RND-PC | FastEthernet0 | TAN-SW1 | FastEthernet0/1 | Copper straight-through |
| 61 | TAN-SUPPORT-PC | FastEthernet0 | TAN-SW2 | FastEthernet0/1 | Copper straight-through |
| 62 | TAN-PRINTER | FastEthernet0 | TAN-SW2 | FastEthernet0/23 | Copper straight-through |
| 63 | TAN-SALES-PC | FastEthernet0 | TAN-SW3 | FastEthernet0/1 | Copper straight-through |

## Mansoura

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 64 | R-MANSOURA | GigabitEthernet0/0 | MAN-SW1 | FastEthernet0/24 | Copper straight-through |
| 65 | MAN-SW1 | GigabitEthernet0/1 | MAN-SW2 | GigabitEthernet0/1 | Copper cross-over |
| 66 | MAN-SW1 | GigabitEthernet0/2 | MAN-SW3 | GigabitEthernet0/1 | Copper cross-over |
| 67 | MAN-SW2 | GigabitEthernet0/2 | MAN-SW3 | GigabitEthernet0/2 | Copper cross-over |
| 68 | MAN-RND-PC | FastEthernet0 | MAN-SW1 | FastEthernet0/1 | Copper straight-through |
| 69 | MAN-ACCT-PC | FastEthernet0 | MAN-SW1 | FastEthernet0/13 | Copper straight-through |
| 70 | MAN-ENG-PC | FastEthernet0 | MAN-SW2 | FastEthernet0/1 | Copper straight-through |
| 71 | MAN-PRINTER | FastEthernet0 | MAN-SW2 | FastEthernet0/23 | Copper straight-through |
| 72 | MAN-SALES-PC | FastEthernet0 | MAN-SW3 | FastEthernet0/1 | Copper straight-through |

## Helwan

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 73 | R-HELWAN | GigabitEthernet0/0 | HEL-SW1 | FastEthernet0/24 | Copper straight-through |
| 74 | HEL-SW1 | GigabitEthernet0/1 | HEL-SW2 | GigabitEthernet0/1 | Copper cross-over |
| 75 | HEL-SW1 | GigabitEthernet0/2 | HEL-SW3 | GigabitEthernet0/1 | Copper cross-over |
| 76 | HEL-SW2 | GigabitEthernet0/2 | HEL-SW3 | GigabitEthernet0/2 | Copper cross-over |
| 77 | HEL-RND-PC | FastEthernet0 | HEL-SW1 | FastEthernet0/1 | Copper straight-through |
| 78 | HEL-ACCT-PC | FastEthernet0 | HEL-SW1 | FastEthernet0/19 | Copper straight-through |
| 79 | HEL-ENG-PC | FastEthernet0 | HEL-SW2 | FastEthernet0/1 | Copper straight-through |
| 80 | HEL-PRINTER | FastEthernet0 | HEL-SW2 | FastEthernet0/23 | Copper straight-through |
| 81 | HEL-SALES-PC | FastEthernet0 | HEL-SW3 | FastEthernet0/1 | Copper straight-through |

## Luxor

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 82 | R-LUXOR | GigabitEthernet0/0 | LUX-SW1 | FastEthernet0/24 | Copper straight-through |
| 83 | LUX-SW1 | GigabitEthernet0/1 | LUX-SW2 | GigabitEthernet0/1 | Copper cross-over |
| 84 | LUX-SW1 | GigabitEthernet0/2 | LUX-SW3 | GigabitEthernet0/1 | Copper cross-over |
| 85 | LUX-SW2 | GigabitEthernet0/2 | LUX-SW3 | GigabitEthernet0/2 | Copper cross-over |
| 86 | LUX-RND-PC | FastEthernet0 | LUX-SW1 | FastEthernet0/1 | Copper straight-through |
| 87 | LUX-ACCT-PC | FastEthernet0 | LUX-SW1 | FastEthernet0/21 | Copper straight-through |
| 88 | LUX-ENG-PC | FastEthernet0 | LUX-SW2 | FastEthernet0/1 | Copper straight-through |
| 89 | LUX-PRINTER | FastEthernet0 | LUX-SW2 | FastEthernet0/23 | Copper straight-through |
| 90 | LUX-SALES-PC | FastEthernet0 | LUX-SW3 | FastEthernet0/1 | Copper straight-through |

## Internet edge (simulated)

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 91 | R-CAIRO | GigabitEthernet0/0 | FW-CAIRO | GigabitEthernet1/2 | Copper straight-through |
| 92 | FW-CAIRO | GigabitEthernet1/1 | ISP | GigabitEthernet0/0 | Copper straight-through |
| 93 | ISP | GigabitEthernet0/1 | ISP-SW | FastEthernet0/24 | Copper straight-through |
| 94 | INTERNET-WEB | FastEthernet0 | ISP-SW | FastEthernet0/1 | Copper straight-through |
| 95 | REMOTE-LAPTOP | FastEthernet0 | ISP-SW | FastEthernet0/2 | Copper straight-through |

# Cable list (303 links)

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
| 6 | CORE-1 | FastEthernet0/1 | CORE-2 | FastEthernet0/1 | Copper cross-over |
| 7 | CORE-1 | FastEthernet0/2 | CORE-2 | FastEthernet0/2 | Copper cross-over |
| 8 | CORE-1 | FastEthernet0/3 | CAI-F1 | GigabitEthernet0/1 | Copper straight-through |
| 9 | CORE-1 | FastEthernet0/4 | CAI-F2 | GigabitEthernet0/1 | Copper straight-through |
| 10 | CORE-1 | FastEthernet0/5 | CAI-F3 | GigabitEthernet0/1 | Copper straight-through |
| 11 | CORE-1 | FastEthernet0/6 | CAI-DC | GigabitEthernet0/1 | Copper straight-through |
| 12 | CORE-1 | FastEthernet0/7 | CAI-ADM1 | GigabitEthernet0/1 | Copper straight-through |
| 13 | CORE-1 | FastEthernet0/8 | CAI-ADM2 | GigabitEthernet0/1 | Copper straight-through |
| 14 | CORE-1 | FastEthernet0/9 | CAI-ADM3 | GigabitEthernet0/1 | Copper straight-through |
| 15 | CORE-2 | FastEthernet0/3 | CAI-F1 | GigabitEthernet0/2 | Copper straight-through |
| 16 | CORE-2 | FastEthernet0/4 | CAI-F2 | GigabitEthernet0/2 | Copper straight-through |
| 17 | CORE-2 | FastEthernet0/5 | CAI-F3 | GigabitEthernet0/2 | Copper straight-through |
| 18 | CORE-2 | FastEthernet0/6 | CAI-DC | GigabitEthernet0/2 | Copper straight-through |
| 19 | CORE-2 | FastEthernet0/7 | CAI-ADM1 | GigabitEthernet0/2 | Copper straight-through |
| 20 | CORE-2 | FastEthernet0/8 | CAI-ADM2 | GigabitEthernet0/2 | Copper straight-through |
| 21 | CORE-2 | FastEthernet0/9 | CAI-ADM3 | GigabitEthernet0/2 | Copper straight-through |
| 22 | R-CAIRO | GigabitEthernet0/1 | CORE-1 | GigabitEthernet0/1 | Copper straight-through |
| 23 | R-CAIRO | GigabitEthernet0/2 | CORE-2 | GigabitEthernet0/1 | Copper straight-through |
| 24 | CAI-ADM-SUPPORT-PC1 | FastEthernet0 | CAI-ADM1 | FastEthernet0/1 | Copper straight-through |
| 25 | CAI-ADM-SUPPORT-PC2 | FastEthernet0 | CAI-ADM1 | FastEthernet0/2 | Copper straight-through |
| 26 | CAI-ADM-SUPPORT-PC3 | FastEthernet0 | CAI-ADM1 | FastEthernet0/3 | Copper straight-through |
| 27 | CAI-ADM-SUPPORT-PC4 | FastEthernet0 | CAI-ADM1 | FastEthernet0/4 | Copper straight-through |
| 28 | CAI-ADM-SUPPORT-PC5 | FastEthernet0 | CAI-ADM1 | FastEthernet0/5 | Copper straight-through |
| 29 | CAI-ADM-SUPPORT-PC6 | FastEthernet0 | CAI-ADM1 | FastEthernet0/6 | Copper straight-through |
| 30 | CAI-ADM-SUPPORT-PC7 | FastEthernet0 | CAI-ADM1 | FastEthernet0/7 | Copper straight-through |
| 31 | CAI-ADM-SUPPORT-PC8 | FastEthernet0 | CAI-ADM1 | FastEthernet0/8 | Copper straight-through |
| 32 | CAI-ADM-SUPPORT-PC9 | FastEthernet0 | CAI-ADM1 | FastEthernet0/9 | Copper straight-through |
| 33 | CAI-ADM-SUPPORT-PC10 | FastEthernet0 | CAI-ADM1 | FastEthernet0/10 | Copper straight-through |
| 34 | CAI-ADM-SUPPORT-PC11 | FastEthernet0 | CAI-ADM1 | FastEthernet0/11 | Copper straight-through |
| 35 | CAI-ADM-SUPPORT-PC12 | FastEthernet0 | CAI-ADM1 | FastEthernet0/12 | Copper straight-through |
| 36 | CAI-ADM-SUPPORT-PC13 | FastEthernet0 | CAI-ADM1 | FastEthernet0/13 | Copper straight-through |
| 37 | CAI-ADM-SUPPORT-PC14 | FastEthernet0 | CAI-ADM1 | FastEthernet0/14 | Copper straight-through |
| 38 | CAI-ADM-SUPPORT-PC15 | FastEthernet0 | CAI-ADM1 | FastEthernet0/15 | Copper straight-through |
| 39 | CAI-ADM-SUPPORT-PC16 | FastEthernet0 | CAI-ADM1 | FastEthernet0/16 | Copper straight-through |
| 40 | CAI-ADM-SUPPORT-PC17 | FastEthernet0 | CAI-ADM1 | FastEthernet0/17 | Copper straight-through |
| 41 | CAI-ADM-SUPPORT-PC18 | FastEthernet0 | CAI-ADM1 | FastEthernet0/18 | Copper straight-through |
| 42 | CAI-ADM-SUPPORT-PC19 | FastEthernet0 | CAI-ADM1 | FastEthernet0/19 | Copper straight-through |
| 43 | CAI-ADM-SUPPORT-PC20 | FastEthernet0 | CAI-ADM1 | FastEthernet0/20 | Copper straight-through |
| 44 | CAI-ADM-VC-UNIT | FastEthernet0 | CAI-ADM1 | FastEthernet0/23 | Copper straight-through |
| 45 | CAI-ADM-ENG-PC1 | FastEthernet0 | CAI-ADM2 | FastEthernet0/1 | Copper straight-through |
| 46 | CAI-ADM-ENG-PC2 | FastEthernet0 | CAI-ADM2 | FastEthernet0/2 | Copper straight-through |
| 47 | CAI-ADM-ENG-PC3 | FastEthernet0 | CAI-ADM2 | FastEthernet0/3 | Copper straight-through |
| 48 | CAI-ADM-ENG-PC4 | FastEthernet0 | CAI-ADM2 | FastEthernet0/4 | Copper straight-through |
| 49 | CAI-ADM-ENG-PC5 | FastEthernet0 | CAI-ADM2 | FastEthernet0/5 | Copper straight-through |
| 50 | CAI-ADM-ENG-PC6 | FastEthernet0 | CAI-ADM2 | FastEthernet0/6 | Copper straight-through |
| 51 | CAI-ADM-ENG-PC7 | FastEthernet0 | CAI-ADM2 | FastEthernet0/7 | Copper straight-through |
| 52 | CAI-ADM-ENG-PC8 | FastEthernet0 | CAI-ADM2 | FastEthernet0/8 | Copper straight-through |
| 53 | CAI-ADM-ENG-PC9 | FastEthernet0 | CAI-ADM2 | FastEthernet0/9 | Copper straight-through |
| 54 | CAI-ADM-ENG-PC10 | FastEthernet0 | CAI-ADM2 | FastEthernet0/10 | Copper straight-through |
| 55 | CAI-ADM-ENG-PC11 | FastEthernet0 | CAI-ADM2 | FastEthernet0/11 | Copper straight-through |
| 56 | CAI-ADM-ENG-PC12 | FastEthernet0 | CAI-ADM2 | FastEthernet0/12 | Copper straight-through |
| 57 | CAI-ADM-ENG-PC13 | FastEthernet0 | CAI-ADM2 | FastEthernet0/13 | Copper straight-through |
| 58 | CAI-ADM-ENG-PC14 | FastEthernet0 | CAI-ADM2 | FastEthernet0/14 | Copper straight-through |
| 59 | CAI-ADM-ENG-PC15 | FastEthernet0 | CAI-ADM2 | FastEthernet0/15 | Copper straight-through |
| 60 | CAI-ADM-ENG-PC16 | FastEthernet0 | CAI-ADM2 | FastEthernet0/16 | Copper straight-through |
| 61 | CAI-ADM-ENG-PC17 | FastEthernet0 | CAI-ADM2 | FastEthernet0/17 | Copper straight-through |
| 62 | CAI-ADM-ENG-PC18 | FastEthernet0 | CAI-ADM2 | FastEthernet0/18 | Copper straight-through |
| 63 | CAI-ADM-ENG-PC19 | FastEthernet0 | CAI-ADM2 | FastEthernet0/19 | Copper straight-through |
| 64 | CAI-ADM-ENG-PC20 | FastEthernet0 | CAI-ADM2 | FastEthernet0/20 | Copper straight-through |
| 65 | CAI-ADM-PRINTER | FastEthernet0 | CAI-ADM2 | FastEthernet0/23 | Copper straight-through |
| 66 | CAI-ADM-SUPPORT-PC21 | FastEthernet0 | CAI-ADM3 | FastEthernet0/1 | Copper straight-through |
| 67 | CAI-ADM-SUPPORT-PC22 | FastEthernet0 | CAI-ADM3 | FastEthernet0/2 | Copper straight-through |
| 68 | CAI-ADM-SUPPORT-PC23 | FastEthernet0 | CAI-ADM3 | FastEthernet0/3 | Copper straight-through |
| 69 | CAI-ADM-SUPPORT-PC24 | FastEthernet0 | CAI-ADM3 | FastEthernet0/4 | Copper straight-through |
| 70 | CAI-ADM-SUPPORT-PC25 | FastEthernet0 | CAI-ADM3 | FastEthernet0/5 | Copper straight-through |
| 71 | CAI-ADM-SUPPORT-PC26 | FastEthernet0 | CAI-ADM3 | FastEthernet0/6 | Copper straight-through |
| 72 | CAI-ADM-SUPPORT-PC27 | FastEthernet0 | CAI-ADM3 | FastEthernet0/7 | Copper straight-through |
| 73 | CAI-ADM-SUPPORT-PC28 | FastEthernet0 | CAI-ADM3 | FastEthernet0/8 | Copper straight-through |
| 74 | CAI-ADM-SUPPORT-PC29 | FastEthernet0 | CAI-ADM3 | FastEthernet0/9 | Copper straight-through |
| 75 | CAI-ADM-SUPPORT-PC30 | FastEthernet0 | CAI-ADM3 | FastEthernet0/10 | Copper straight-through |
| 76 | CAI-ADM-ACCT-PC1 | FastEthernet0 | CAI-ADM3 | FastEthernet0/12 | Copper straight-through |
| 77 | CAI-ADM-ACCT-PC2 | FastEthernet0 | CAI-ADM3 | FastEthernet0/13 | Copper straight-through |
| 78 | CAI-ADM-ACCT-PC3 | FastEthernet0 | CAI-ADM3 | FastEthernet0/14 | Copper straight-through |
| 79 | CAI-ADM-ACCT-PC4 | FastEthernet0 | CAI-ADM3 | FastEthernet0/15 | Copper straight-through |
| 80 | CAI-ADM-ACCT-PC5 | FastEthernet0 | CAI-ADM3 | FastEthernet0/16 | Copper straight-through |
| 81 | CAI-ADM-ACCT-PC6 | FastEthernet0 | CAI-ADM3 | FastEthernet0/17 | Copper straight-through |
| 82 | CAI-ADM-ACCT-PC7 | FastEthernet0 | CAI-ADM3 | FastEthernet0/18 | Copper straight-through |
| 83 | CAI-ADM-ACCT-PC8 | FastEthernet0 | CAI-ADM3 | FastEthernet0/19 | Copper straight-through |
| 84 | CAI-ADM-ACCT-PC9 | FastEthernet0 | CAI-ADM3 | FastEthernet0/20 | Copper straight-through |
| 85 | CAI-ADM-ACCT-PC10 | FastEthernet0 | CAI-ADM3 | FastEthernet0/21 | Copper straight-through |
| 86 | DHCP-SRV | FastEthernet0 | CAI-DC | FastEthernet0/1 | Copper straight-through |
| 87 | DNS-SRV | FastEthernet0 | CAI-DC | FastEthernet0/2 | Copper straight-through |
| 88 | WEB-SRV | FastEthernet0 | CAI-DC | FastEthernet0/3 | Copper straight-through |
| 89 | FILE-SRV | FastEthernet0 | CAI-DC | FastEthernet0/4 | Copper straight-through |
| 90 | MAIL-SRV | FastEthernet0 | CAI-DC | FastEthernet0/5 | Copper straight-through |
| 91 | AAA-SRV | FastEthernet0 | CAI-DC | FastEthernet0/6 | Copper straight-through |
| 92 | PRINT-SRV | FastEthernet0 | CAI-DC | FastEthernet0/7 | Copper straight-through |
| 93 | CAI-F1-RND-PC1 | FastEthernet0 | CAI-F1 | FastEthernet0/1 | Copper straight-through |
| 94 | CAI-F1-RND-PC2 | FastEthernet0 | CAI-F1 | FastEthernet0/2 | Copper straight-through |
| 95 | CAI-F1-RND-PC3 | FastEthernet0 | CAI-F1 | FastEthernet0/3 | Copper straight-through |
| 96 | CAI-F1-RND-PC4 | FastEthernet0 | CAI-F1 | FastEthernet0/4 | Copper straight-through |
| 97 | CAI-F1-RND-PC5 | FastEthernet0 | CAI-F1 | FastEthernet0/5 | Copper straight-through |
| 98 | CAI-F1-RND-PC6 | FastEthernet0 | CAI-F1 | FastEthernet0/6 | Copper straight-through |
| 99 | CAI-F1-RND-PC7 | FastEthernet0 | CAI-F1 | FastEthernet0/7 | Copper straight-through |
| 100 | CAI-F1-RND-PC8 | FastEthernet0 | CAI-F1 | FastEthernet0/8 | Copper straight-through |
| 101 | CAI-F1-RND-PC9 | FastEthernet0 | CAI-F1 | FastEthernet0/9 | Copper straight-through |
| 102 | CAI-F1-RND-PC10 | FastEthernet0 | CAI-F1 | FastEthernet0/10 | Copper straight-through |
| 103 | CAI-F1-SALES-PC1 | FastEthernet0 | CAI-F1 | FastEthernet0/11 | Copper straight-through |
| 104 | CAI-F1-SALES-PC2 | FastEthernet0 | CAI-F1 | FastEthernet0/12 | Copper straight-through |
| 105 | CAI-F1-SALES-PC3 | FastEthernet0 | CAI-F1 | FastEthernet0/13 | Copper straight-through |
| 106 | CAI-F1-SALES-PC4 | FastEthernet0 | CAI-F1 | FastEthernet0/14 | Copper straight-through |
| 107 | CAI-F1-SALES-PC5 | FastEthernet0 | CAI-F1 | FastEthernet0/15 | Copper straight-through |
| 108 | CAI-F1-SALES-PC6 | FastEthernet0 | CAI-F1 | FastEthernet0/16 | Copper straight-through |
| 109 | CAI-F1-SALES-PC7 | FastEthernet0 | CAI-F1 | FastEthernet0/17 | Copper straight-through |
| 110 | IT-ADMIN | FastEthernet0 | CAI-F1 | FastEthernet0/22 | Copper straight-through |
| 111 | CAI-F1-PRINTER | FastEthernet0 | CAI-F1 | FastEthernet0/23 | Copper straight-through |
| 112 | CAI-F2-RND-PC1 | FastEthernet0 | CAI-F2 | FastEthernet0/1 | Copper straight-through |
| 113 | CAI-F2-RND-PC2 | FastEthernet0 | CAI-F2 | FastEthernet0/2 | Copper straight-through |
| 114 | CAI-F2-RND-PC3 | FastEthernet0 | CAI-F2 | FastEthernet0/3 | Copper straight-through |
| 115 | CAI-F2-RND-PC4 | FastEthernet0 | CAI-F2 | FastEthernet0/4 | Copper straight-through |
| 116 | CAI-F2-RND-PC5 | FastEthernet0 | CAI-F2 | FastEthernet0/5 | Copper straight-through |
| 117 | CAI-F2-RND-PC6 | FastEthernet0 | CAI-F2 | FastEthernet0/6 | Copper straight-through |
| 118 | CAI-F2-RND-PC7 | FastEthernet0 | CAI-F2 | FastEthernet0/7 | Copper straight-through |
| 119 | CAI-F2-RND-PC8 | FastEthernet0 | CAI-F2 | FastEthernet0/8 | Copper straight-through |
| 120 | CAI-F2-RND-PC9 | FastEthernet0 | CAI-F2 | FastEthernet0/9 | Copper straight-through |
| 121 | CAI-F2-RND-PC10 | FastEthernet0 | CAI-F2 | FastEthernet0/10 | Copper straight-through |
| 122 | CAI-F2-SALES-PC1 | FastEthernet0 | CAI-F2 | FastEthernet0/11 | Copper straight-through |
| 123 | CAI-F2-SALES-PC2 | FastEthernet0 | CAI-F2 | FastEthernet0/12 | Copper straight-through |
| 124 | CAI-F2-SALES-PC3 | FastEthernet0 | CAI-F2 | FastEthernet0/13 | Copper straight-through |
| 125 | CAI-F2-SALES-PC4 | FastEthernet0 | CAI-F2 | FastEthernet0/14 | Copper straight-through |
| 126 | CAI-F2-SALES-PC5 | FastEthernet0 | CAI-F2 | FastEthernet0/15 | Copper straight-through |
| 127 | CAI-F2-SALES-PC6 | FastEthernet0 | CAI-F2 | FastEthernet0/16 | Copper straight-through |
| 128 | CAI-F2-SALES-PC7 | FastEthernet0 | CAI-F2 | FastEthernet0/17 | Copper straight-through |
| 129 | CAI-F2-PRINTER | FastEthernet0 | CAI-F2 | FastEthernet0/23 | Copper straight-through |
| 130 | CAI-F3-RND-PC1 | FastEthernet0 | CAI-F3 | FastEthernet0/1 | Copper straight-through |
| 131 | CAI-F3-RND-PC2 | FastEthernet0 | CAI-F3 | FastEthernet0/2 | Copper straight-through |
| 132 | CAI-F3-RND-PC3 | FastEthernet0 | CAI-F3 | FastEthernet0/3 | Copper straight-through |
| 133 | CAI-F3-RND-PC4 | FastEthernet0 | CAI-F3 | FastEthernet0/4 | Copper straight-through |
| 134 | CAI-F3-RND-PC5 | FastEthernet0 | CAI-F3 | FastEthernet0/5 | Copper straight-through |
| 135 | CAI-F3-RND-PC6 | FastEthernet0 | CAI-F3 | FastEthernet0/6 | Copper straight-through |
| 136 | CAI-F3-RND-PC7 | FastEthernet0 | CAI-F3 | FastEthernet0/7 | Copper straight-through |
| 137 | CAI-F3-RND-PC8 | FastEthernet0 | CAI-F3 | FastEthernet0/8 | Copper straight-through |
| 138 | CAI-F3-RND-PC9 | FastEthernet0 | CAI-F3 | FastEthernet0/9 | Copper straight-through |
| 139 | CAI-F3-RND-PC10 | FastEthernet0 | CAI-F3 | FastEthernet0/10 | Copper straight-through |
| 140 | CAI-F3-SALES-PC1 | FastEthernet0 | CAI-F3 | FastEthernet0/11 | Copper straight-through |
| 141 | CAI-F3-SALES-PC2 | FastEthernet0 | CAI-F3 | FastEthernet0/12 | Copper straight-through |
| 142 | CAI-F3-SALES-PC3 | FastEthernet0 | CAI-F3 | FastEthernet0/13 | Copper straight-through |
| 143 | CAI-F3-SALES-PC4 | FastEthernet0 | CAI-F3 | FastEthernet0/14 | Copper straight-through |
| 144 | CAI-F3-SALES-PC5 | FastEthernet0 | CAI-F3 | FastEthernet0/15 | Copper straight-through |
| 145 | CAI-F3-SALES-PC6 | FastEthernet0 | CAI-F3 | FastEthernet0/16 | Copper straight-through |
| 146 | CAI-F3-PRINTER | FastEthernet0 | CAI-F3 | FastEthernet0/23 | Copper straight-through |

## Alexandria

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 147 | ALX-F1 | GigabitEthernet0/1 | ALX-F2 | GigabitEthernet0/1 | Copper cross-over |
| 148 | ALX-F1 | GigabitEthernet0/2 | ALX-F3 | GigabitEthernet0/1 | Copper cross-over |
| 149 | ALX-F2 | GigabitEthernet0/2 | ALX-F3 | GigabitEthernet0/2 | Copper cross-over |
| 150 | R-ALEX | GigabitEthernet0/0 | ALX-F1 | FastEthernet0/24 | Copper straight-through |
| 151 | ALX-SALES-PC1 | FastEthernet0 | ALX-F1 | FastEthernet0/1 | Copper straight-through |
| 152 | ALX-SALES-PC2 | FastEthernet0 | ALX-F1 | FastEthernet0/2 | Copper straight-through |
| 153 | ALX-SALES-PC3 | FastEthernet0 | ALX-F1 | FastEthernet0/3 | Copper straight-through |
| 154 | ALX-SALES-PC4 | FastEthernet0 | ALX-F1 | FastEthernet0/4 | Copper straight-through |
| 155 | ALX-SALES-PC5 | FastEthernet0 | ALX-F1 | FastEthernet0/5 | Copper straight-through |
| 156 | ALX-SALES-PC6 | FastEthernet0 | ALX-F1 | FastEthernet0/6 | Copper straight-through |
| 157 | ALX-SALES-PC7 | FastEthernet0 | ALX-F1 | FastEthernet0/7 | Copper straight-through |
| 158 | ALX-SALES-PC8 | FastEthernet0 | ALX-F1 | FastEthernet0/8 | Copper straight-through |
| 159 | ALX-SALES-PC9 | FastEthernet0 | ALX-F1 | FastEthernet0/9 | Copper straight-through |
| 160 | ALX-ACCT-PC | FastEthernet0 | ALX-F1 | FastEthernet0/10 | Copper straight-through |
| 161 | ALX-RND-PC1 | FastEthernet0 | ALX-F2 | FastEthernet0/1 | Copper straight-through |
| 162 | ALX-RND-PC2 | FastEthernet0 | ALX-F2 | FastEthernet0/2 | Copper straight-through |
| 163 | ALX-RND-PC3 | FastEthernet0 | ALX-F2 | FastEthernet0/3 | Copper straight-through |
| 164 | ALX-RND-PC4 | FastEthernet0 | ALX-F2 | FastEthernet0/4 | Copper straight-through |
| 165 | ALX-RND-PC5 | FastEthernet0 | ALX-F2 | FastEthernet0/5 | Copper straight-through |
| 166 | ALX-RND-PC6 | FastEthernet0 | ALX-F2 | FastEthernet0/6 | Copper straight-through |
| 167 | ALX-RND-PC7 | FastEthernet0 | ALX-F2 | FastEthernet0/7 | Copper straight-through |
| 168 | ALX-RND-PC8 | FastEthernet0 | ALX-F2 | FastEthernet0/8 | Copper straight-through |
| 169 | ALX-RND-PC9 | FastEthernet0 | ALX-F2 | FastEthernet0/9 | Copper straight-through |
| 170 | ALX-RND-PC10 | FastEthernet0 | ALX-F2 | FastEthernet0/10 | Copper straight-through |
| 171 | ALX-RND-PC11 | FastEthernet0 | ALX-F2 | FastEthernet0/11 | Copper straight-through |
| 172 | ALX-RND-PC12 | FastEthernet0 | ALX-F2 | FastEthernet0/12 | Copper straight-through |
| 173 | ALX-RND-PC13 | FastEthernet0 | ALX-F2 | FastEthernet0/13 | Copper straight-through |
| 174 | ALX-RND-PC14 | FastEthernet0 | ALX-F2 | FastEthernet0/14 | Copper straight-through |
| 175 | ALX-RND-PC15 | FastEthernet0 | ALX-F2 | FastEthernet0/15 | Copper straight-through |
| 176 | ALX-RND-PC16 | FastEthernet0 | ALX-F2 | FastEthernet0/16 | Copper straight-through |
| 177 | ALX-RND-PC17 | FastEthernet0 | ALX-F2 | FastEthernet0/17 | Copper straight-through |
| 178 | ALX-RND-PC18 | FastEthernet0 | ALX-F2 | FastEthernet0/18 | Copper straight-through |
| 179 | ALX-PRINTER | FastEthernet0 | ALX-F2 | FastEthernet0/23 | Copper straight-through |
| 180 | ALX-ENG-PC1 | FastEthernet0 | ALX-F3 | FastEthernet0/1 | Copper straight-through |
| 181 | ALX-ENG-PC2 | FastEthernet0 | ALX-F3 | FastEthernet0/2 | Copper straight-through |
| 182 | ALX-ENG-PC3 | FastEthernet0 | ALX-F3 | FastEthernet0/3 | Copper straight-through |
| 183 | ALX-ENG-PC4 | FastEthernet0 | ALX-F3 | FastEthernet0/4 | Copper straight-through |
| 184 | ALX-ENG-PC5 | FastEthernet0 | ALX-F3 | FastEthernet0/5 | Copper straight-through |
| 185 | ALX-ENG-PC6 | FastEthernet0 | ALX-F3 | FastEthernet0/6 | Copper straight-through |
| 186 | ALX-ENG-PC7 | FastEthernet0 | ALX-F3 | FastEthernet0/7 | Copper straight-through |
| 187 | ALX-ENG-PC8 | FastEthernet0 | ALX-F3 | FastEthernet0/8 | Copper straight-through |
| 188 | ALX-ENG-PC9 | FastEthernet0 | ALX-F3 | FastEthernet0/9 | Copper straight-through |
| 189 | ALX-ENG-PC10 | FastEthernet0 | ALX-F3 | FastEthernet0/10 | Copper straight-through |
| 190 | ALX-ENG-PC11 | FastEthernet0 | ALX-F3 | FastEthernet0/11 | Copper straight-through |
| 191 | ALX-ENG-PC12 | FastEthernet0 | ALX-F3 | FastEthernet0/12 | Copper straight-through |
| 192 | ALX-ENG-PC13 | FastEthernet0 | ALX-F3 | FastEthernet0/13 | Copper straight-through |
| 193 | ALX-ENG-PC14 | FastEthernet0 | ALX-F3 | FastEthernet0/14 | Copper straight-through |
| 194 | ALX-ENG-PC15 | FastEthernet0 | ALX-F3 | FastEthernet0/15 | Copper straight-through |
| 195 | ALX-ENG-PC16 | FastEthernet0 | ALX-F3 | FastEthernet0/16 | Copper straight-through |
| 196 | ALX-ENG-PC17 | FastEthernet0 | ALX-F3 | FastEthernet0/17 | Copper straight-through |
| 197 | ALX-ENG-PC18 | FastEthernet0 | ALX-F3 | FastEthernet0/18 | Copper straight-through |
| 198 | ALX-ENG-PC19 | FastEthernet0 | ALX-F3 | FastEthernet0/19 | Copper straight-through |
| 199 | ALX-ENG-PC20 | FastEthernet0 | ALX-F3 | FastEthernet0/20 | Copper straight-through |

## Tanta

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 200 | R-TANTA | GigabitEthernet0/0 | TAN-SW1 | FastEthernet0/24 | Copper straight-through |
| 201 | TAN-SW1 | GigabitEthernet0/1 | TAN-SW2 | GigabitEthernet0/1 | Copper cross-over |
| 202 | TAN-SW1 | GigabitEthernet0/2 | TAN-SW3 | GigabitEthernet0/1 | Copper cross-over |
| 203 | TAN-SW2 | GigabitEthernet0/2 | TAN-SW3 | GigabitEthernet0/2 | Copper cross-over |
| 204 | TAN-RND-PC | FastEthernet0 | TAN-SW1 | FastEthernet0/1 | Copper straight-through |
| 205 | TAN-RND-PC2 | FastEthernet0 | TAN-SW1 | FastEthernet0/2 | Copper straight-through |
| 206 | TAN-RND-PC3 | FastEthernet0 | TAN-SW1 | FastEthernet0/3 | Copper straight-through |
| 207 | TAN-RND-PC4 | FastEthernet0 | TAN-SW1 | FastEthernet0/4 | Copper straight-through |
| 208 | TAN-RND-PC5 | FastEthernet0 | TAN-SW1 | FastEthernet0/5 | Copper straight-through |
| 209 | TAN-RND-PC6 | FastEthernet0 | TAN-SW1 | FastEthernet0/6 | Copper straight-through |
| 210 | TAN-RND-PC7 | FastEthernet0 | TAN-SW1 | FastEthernet0/7 | Copper straight-through |
| 211 | TAN-RND-PC8 | FastEthernet0 | TAN-SW1 | FastEthernet0/8 | Copper straight-through |
| 212 | TAN-SUPPORT-PC | FastEthernet0 | TAN-SW2 | FastEthernet0/1 | Copper straight-through |
| 213 | TAN-SUPPORT-PC2 | FastEthernet0 | TAN-SW2 | FastEthernet0/2 | Copper straight-through |
| 214 | TAN-PRINTER | FastEthernet0 | TAN-SW2 | FastEthernet0/23 | Copper straight-through |
| 215 | TAN-SALES-PC | FastEthernet0 | TAN-SW3 | FastEthernet0/1 | Copper straight-through |
| 216 | TAN-SALES-PC2 | FastEthernet0 | TAN-SW3 | FastEthernet0/2 | Copper straight-through |

## Mansoura

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 217 | MAN-SW1 | GigabitEthernet0/1 | MAN-SW2 | GigabitEthernet0/1 | Copper cross-over |
| 218 | MAN-SW1 | GigabitEthernet0/2 | MAN-SW3 | GigabitEthernet0/1 | Copper cross-over |
| 219 | MAN-SW2 | GigabitEthernet0/2 | MAN-SW3 | GigabitEthernet0/2 | Copper cross-over |
| 220 | R-MANSOURA | GigabitEthernet0/0 | MAN-SW1 | FastEthernet0/24 | Copper straight-through |
| 221 | MAN-RND-PC | FastEthernet0 | MAN-SW1 | FastEthernet0/1 | Copper straight-through |
| 222 | MAN-RND-PC2 | FastEthernet0 | MAN-SW1 | FastEthernet0/2 | Copper straight-through |
| 223 | MAN-RND-PC3 | FastEthernet0 | MAN-SW1 | FastEthernet0/3 | Copper straight-through |
| 224 | MAN-RND-PC4 | FastEthernet0 | MAN-SW1 | FastEthernet0/4 | Copper straight-through |
| 225 | MAN-RND-PC5 | FastEthernet0 | MAN-SW1 | FastEthernet0/5 | Copper straight-through |
| 226 | MAN-RND-PC6 | FastEthernet0 | MAN-SW1 | FastEthernet0/6 | Copper straight-through |
| 227 | MAN-RND-PC7 | FastEthernet0 | MAN-SW1 | FastEthernet0/7 | Copper straight-through |
| 228 | MAN-RND-PC8 | FastEthernet0 | MAN-SW1 | FastEthernet0/8 | Copper straight-through |
| 229 | MAN-ACCT-PC | FastEthernet0 | MAN-SW1 | FastEthernet0/13 | Copper straight-through |
| 230 | MAN-ENG-PC | FastEthernet0 | MAN-SW2 | FastEthernet0/1 | Copper straight-through |
| 231 | MAN-ENG-PC3 | FastEthernet0 | MAN-SW2 | FastEthernet0/2 | Copper straight-through |
| 232 | MAN-ENG-PC5 | FastEthernet0 | MAN-SW2 | FastEthernet0/3 | Copper straight-through |
| 233 | MAN-ENG-PC2 | FastEthernet0 | MAN-SW2 | FastEthernet0/4 | Copper straight-through |
| 234 | MAN-ENG-PC4 | FastEthernet0 | MAN-SW2 | FastEthernet0/5 | Copper straight-through |
| 235 | MAN-ENG-PC6 | FastEthernet0 | MAN-SW2 | FastEthernet0/6 | Copper straight-through |
| 236 | MAN-PRINTER | FastEthernet0 | MAN-SW2 | FastEthernet0/23 | Copper straight-through |
| 237 | MAN-SALES-PC | FastEthernet0 | MAN-SW3 | FastEthernet0/1 | Copper straight-through |
| 238 | MAN-SALES-PC2 | FastEthernet0 | MAN-SW3 | FastEthernet0/2 | Copper straight-through |

## Helwan

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 239 | HEL-SW1 | GigabitEthernet0/1 | HEL-SW2 | GigabitEthernet0/1 | Copper cross-over |
| 240 | HEL-SW1 | GigabitEthernet0/2 | HEL-SW3 | GigabitEthernet0/1 | Copper cross-over |
| 241 | HEL-SW2 | GigabitEthernet0/2 | HEL-SW3 | GigabitEthernet0/2 | Copper cross-over |
| 242 | R-HELWAN | GigabitEthernet0/0 | HEL-SW1 | FastEthernet0/24 | Copper straight-through |
| 243 | HEL-RND-PC | FastEthernet0 | HEL-SW1 | FastEthernet0/1 | Copper straight-through |
| 244 | HEL-RND-PC2 | FastEthernet0 | HEL-SW1 | FastEthernet0/2 | Copper straight-through |
| 245 | HEL-RND-PC3 | FastEthernet0 | HEL-SW1 | FastEthernet0/3 | Copper straight-through |
| 246 | HEL-RND-PC7 | FastEthernet0 | HEL-SW1 | FastEthernet0/4 | Copper straight-through |
| 247 | HEL-RND-PC6 | FastEthernet0 | HEL-SW1 | FastEthernet0/5 | Copper straight-through |
| 248 | HEL-RND-PC5 | FastEthernet0 | HEL-SW1 | FastEthernet0/6 | Copper straight-through |
| 249 | HEL-RND-PC4 | FastEthernet0 | HEL-SW1 | FastEthernet0/7 | Copper straight-through |
| 250 | HEL-RND-PC11 | FastEthernet0 | HEL-SW1 | FastEthernet0/8 | Copper straight-through |
| 251 | HEL-RND-PC10 | FastEthernet0 | HEL-SW1 | FastEthernet0/9 | Copper straight-through |
| 252 | HEL-RND-PC9 | FastEthernet0 | HEL-SW1 | FastEthernet0/10 | Copper straight-through |
| 253 | HEL-RND-PC8 | FastEthernet0 | HEL-SW1 | FastEthernet0/11 | Copper straight-through |
| 254 | HEL-RND-PC14 | FastEthernet0 | HEL-SW1 | FastEthernet0/12 | Copper straight-through |
| 255 | HEL-RND-PC13 | FastEthernet0 | HEL-SW1 | FastEthernet0/13 | Copper straight-through |
| 256 | HEL-RND-PC12 | FastEthernet0 | HEL-SW1 | FastEthernet0/14 | Copper straight-through |
| 257 | HEL-ACCT-PC | FastEthernet0 | HEL-SW1 | FastEthernet0/19 | Copper straight-through |
| 258 | HEL-ENG-PC | FastEthernet0 | HEL-SW2 | FastEthernet0/1 | Copper straight-through |
| 259 | PC58 | FastEthernet0 | HEL-SW2 | FastEthernet0/2 | Copper straight-through |
| 260 | HEL-ENG-PC7 | FastEthernet0 | HEL-SW2 | FastEthernet0/3 | Copper straight-through |
| 261 | HEL-ENG-PC2 | FastEthernet0 | HEL-SW2 | FastEthernet0/4 | Copper straight-through |
| 262 | HEL-ENG-PC3 | FastEthernet0 | HEL-SW2 | FastEthernet0/5 | Copper straight-through |
| 263 | HEL-ENG-PC5 | FastEthernet0 | HEL-SW2 | FastEthernet0/6 | Copper straight-through |
| 264 | HEL-ENG-PC8 | FastEthernet0 | HEL-SW2 | FastEthernet0/7 | Copper straight-through |
| 265 | HEL-ENG-PC4 | FastEthernet0 | HEL-SW2 | FastEthernet0/8 | Copper straight-through |
| 266 | HEL-ENG-PC6 | FastEthernet0 | HEL-SW2 | FastEthernet0/9 | Copper straight-through |
| 267 | HEL-ENG-PC9 | FastEthernet0 | HEL-SW2 | FastEthernet0/10 | Copper straight-through |
| 268 | HEL-PRINTER | FastEthernet0 | HEL-SW2 | FastEthernet0/23 | Copper straight-through |
| 269 | HEL-SALES-PC | FastEthernet0 | HEL-SW3 | FastEthernet0/1 | Copper straight-through |
| 270 | HEL-SALES-PC2 | FastEthernet0 | HEL-SW3 | FastEthernet0/2 | Copper straight-through |
| 271 | HEL-SALES-PC3 | FastEthernet0 | HEL-SW3 | FastEthernet0/3 | Copper straight-through |

## Luxor

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 272 | LUX-SW1 | GigabitEthernet0/1 | LUX-SW2 | GigabitEthernet0/1 | Copper cross-over |
| 273 | LUX-SW1 | GigabitEthernet0/2 | LUX-SW3 | GigabitEthernet0/1 | Copper cross-over |
| 274 | LUX-SW2 | GigabitEthernet0/2 | LUX-SW3 | GigabitEthernet0/2 | Copper cross-over |
| 275 | R-LUXOR | GigabitEthernet0/0 | LUX-SW1 | FastEthernet0/24 | Copper straight-through |
| 276 | LUX-RND-PC | FastEthernet0 | LUX-SW1 | FastEthernet0/1 | Copper straight-through |
| 277 | LUX-RND-PC2 | FastEthernet0 | LUX-SW1 | FastEthernet0/2 | Copper straight-through |
| 278 | LUX-RND-PC3 | FastEthernet0 | LUX-SW1 | FastEthernet0/3 | Copper straight-through |
| 279 | LUX-RND-PC4 | FastEthernet0 | LUX-SW1 | FastEthernet0/4 | Copper straight-through |
| 280 | LUX-RND-PC8 | FastEthernet0 | LUX-SW1 | FastEthernet0/5 | Copper straight-through |
| 281 | LUX-RND-PC7 | FastEthernet0 | LUX-SW1 | FastEthernet0/6 | Copper straight-through |
| 282 | LUX-RND-PC6 | FastEthernet0 | LUX-SW1 | FastEthernet0/7 | Copper straight-through |
| 283 | LUX-RND-PC5 | FastEthernet0 | LUX-SW1 | FastEthernet0/8 | Copper straight-through |
| 284 | LUX-RND-PC12 | FastEthernet0 | LUX-SW1 | FastEthernet0/9 | Copper straight-through |
| 285 | LUX-RND-PC11 | FastEthernet0 | LUX-SW1 | FastEthernet0/10 | Copper straight-through |
| 286 | LUX-RND-PC10 | FastEthernet0 | LUX-SW1 | FastEthernet0/11 | Copper straight-through |
| 287 | LUX-RND-PC9 | FastEthernet0 | LUX-SW1 | FastEthernet0/12 | Copper straight-through |
| 288 | LUX-RND-PC16 | FastEthernet0 | LUX-SW1 | FastEthernet0/13 | Copper straight-through |
| 289 | LUX-RND-PC15 | FastEthernet0 | LUX-SW1 | FastEthernet0/14 | Copper straight-through |
| 290 | LUX-RND-PC14 | FastEthernet0 | LUX-SW1 | FastEthernet0/15 | Copper straight-through |
| 291 | LUX-RND-PC13 | FastEthernet0 | LUX-SW1 | FastEthernet0/16 | Copper straight-through |
| 292 | LUX-ACCT-PC | FastEthernet0 | LUX-SW1 | FastEthernet0/21 | Copper straight-through |
| 293 | LUX-ENG-PC | FastEthernet0 | LUX-SW2 | FastEthernet0/1 | Copper straight-through |
| 294 | LUX-ENG-PC2 | FastEthernet0 | LUX-SW2 | FastEthernet0/2 | Copper straight-through |
| 295 | LUX-ENG-PC4 | FastEthernet0 | LUX-SW2 | FastEthernet0/3 | Copper straight-through |
| 296 | LUX-ENG-PC3 | FastEthernet0 | LUX-SW2 | FastEthernet0/4 | Copper straight-through |
| 297 | LUX-PRINTER | FastEthernet0 | LUX-SW2 | FastEthernet0/23 | Copper straight-through |
| 298 | LUX-SALES-PC | FastEthernet0 | LUX-SW3 | FastEthernet0/1 | Copper straight-through |

## Internet edge (simulated)

| # | Device A | Port A | Device B | Port B | Cable |
|---|---|---|---|---|---|
| 299 | FW-CAIRO | GigabitEthernet1/1 | ISP | GigabitEthernet0/0 | Copper straight-through |
| 300 | ISP | GigabitEthernet0/1 | ISP-SW | FastEthernet0/24 | Copper straight-through |
| 301 | R-CAIRO | GigabitEthernet0/0 | FW-CAIRO | GigabitEthernet1/2 | Copper straight-through |
| 302 | INTERNET-WEB | FastEthernet0 | ISP-SW | FastEthernet0/1 | Copper straight-through |
| 303 | REMOTE-LAPTOP | FastEthernet0 | ISP-SW | FastEthernet0/2 | Copper straight-through |

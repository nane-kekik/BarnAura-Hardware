# BarnAura A16 · Schematic parts list

[Drawing](../../BarnAura-A16.pdf) · [Raw KiCad export](BarnAura-A16.csv) · [Passive parts](BarnAura-A16-passives.md)

**202 fitted parts** on the main assembly, four unpopulated positions and eight external references. The 212 manufacturer codes are candidates. C31 and C32 await RF tuning. No stock, price, lifecycle or purchasing approval is implied.

- Leave C5 open for ordinary USB serial service. Fit it before programming the bridge ROM in-system. J4 is optional high-impedance test access.
- Keep C44 and C45 polarized, both fitted. Check cold impedance, leakage, effective ceramic capacitance under bias and pulse limits on R1, R30, R34, R50 and R51.
- Retain the protected pack, internal J3, F1 at the pack exit and NTC. Confirm pack and sensor options, harness and SMA mechanics. The proposed fuse holder is 0FHM0003ZXJB. The proposed J3 and J8 mates are 436450300 and 08R-JWPF-VSLE-D. Include appropriate seals, contacts and cable separately.
- Sizes use EIA inch codes. For the two radial cans the dimensions are millimetres. See the raw export for the 188 candidate KiCad footprint fields. Pin identifiers were checked. Mechanical and thermal qualification remains open.

| References | Qty | Value | Size | Rating | Manufacturer | Candidate ordering code | Assembly |
| --- | ---: | --- | --- | --- | --- | --- | --- |
| BT1 | 1 | 1S4P 20 Ah BMS | — | — | LiTech Power | LP1S4P3A3AL003 | External |
| C1 | 1 | 100n | 0603 | 25V | Yageo | CC0603KRX7R8BB104 | Fit |
| C2, C40, C52, C54, C56, C57 | 6 | 1n | 0603 | 16V | KEMET | C0603C102J4GACTU | Fit |
| C3, C8, C9, C10, C27, C30, C33, C37, C41, C42, C48, C55, C69, C71, C72, C73, C74, C77 | 18 | 100n 16V | 0603 | 16V | Yageo | CC0603KRX7R7BB104 | Fit |
| C4, C6, C11 | 3 | 1u | 0805 | 25V | Yageo | CC0805KKX7R8BB105 | Fit |
| C5 | 1 | 4u7 | 0805 | 16V | Yageo | CC0805KKX5R7BB475 | DNP |
| C7, C22, C23, C51, C53, C64, C65, C66, C67 | 9 | 1u 16V | 0603 | 16V | Yageo | CC0603KRX7R7BB105 | Fit |
| C12 | 1 | 10u | 1210 | 25V | Samsung Electro-Mechanics | CL32B106KAJNNNE | Fit |
| C13 | 1 | 4u7 | 0805 | 16V | Yageo | CC0805KKX5R7BB475 | Fit |
| C14 | 1 | 47n | 0603 | 16V | Yageo | CC0603KRX7R7BB473 | Fit |
| C15, C16, C19, C21, C46 | 5 | 22u 25V | 1210 | 25V | Murata | GRM32ER71E226KE15L | Fit |
| C17, C18, C20, C39 | 4 | 10u | 1206 | 16V | Murata | GRM31CR71C106KA12L | Fit |
| C24 | 1 | 47u | 0805 | 10V | Murata | GRM21BR61A476ME15L | Fit |
| C25 | 1 | 10u | 0603 | 10V | Murata | GRM188R61A106MAALD | Fit |
| C26 | 1 | 10n | 0603 | 16V | Yageo | CC0603KRX7R7BB103 | Fit |
| C28, C29 | 2 | 4u7 | 0402 | 6.3V | Murata | GRM155R60J475ME47D | Fit |
| C31, C32 | 2 | DNP | 0402 | 50V | — | — | DNP |
| C34, C35, C36 | 3 | 10p | 0402 | 50V | Murata | GRM1555C1H100JA01D | Fit |
| C38 | 1 | 3n3 5% | 0603 | 50V | KEMET | C0603C332J5GACTU | Fit |
| C43 | 1 | 2u2 25V | 0805 | 25V | TDK | C2012X7R1E225K125AB | Fit |
| C44, C45 | 2 | 2200u 6V3 | Ø10x20 mm | 6.3V | Panasonic | EEUFR0J222 | Fit |
| C47 | 1 | 22n 16V 5% | 0603 | 16V | KEMET | C0603C223J4RACTU | Fit |
| C49 | 1 | 100n 10V | 0603 | 10V | Yageo | CC0603KRX7R6BB104 | Fit |
| C50 | 1 | 470n 6V3 | 0603 | 6.3V | Yageo | CC0603KRX7R5BB474 | Fit |
| C58, C59 | 2 | 100n | 0603 | 16V | Yageo | CC0603KRX7R7BB104 | External |
| C60, C61 | 2 | 2n2 5% | 0603 | 50V | KEMET | C0603C222J5GACTU | External |
| C62 | 1 | 1u | 0805 | 50V | Murata | GRM21BR71H105KA12L | Fit |
| C63 | 1 | 4n7 5% | 0603 | 50V | KEMET | C0603C472J5GACTU | Fit |
| C68, C70 | 2 | 47u | 1210 | 16V | Yageo | CC1210MKX5R7BB476 | Fit |
| C76 | 1 | 1u | 1206 | 16V | Yageo | CC1206KKX7R7BB105 | Fit |
| D1 | 1 | TPD2E2U06 | — | — | Texas Instruments | TPD2E2U06DCKR | Fit |
| D3, D4, D5, D6 | 4 | TPD1E04U04 | — | — | Texas Instruments | TPD1E04U04DPLR | Fit |
| D7 | 1 | RClamp2271ZC | — | — | Semtech | RClamp2271ZC.F | Fit |
| D8 | 1 | BAT54H | — | — | Nexperia | BAT54H,115 | Fit |
| D9 | 1 | TPD6E05U06 | — | — | Texas Instruments | TPD6E05U06RVZR | Fit |
| D15, D16, D17 | 3 | TVS1400 | — | — | Texas Instruments | TVS1400DRVR | Fit |
| F1 | 1 | 4 A MINI | — | — | Littelfuse | 0297004.H | External |
| FB1 | 1 | 22R @ 100 MHz | — | — | Murata | BLM18SD220SN1D | Fit |
| J1 | 1 | USB-C USB2 | — | — | GCT | USB4105-GF-A | Fit |
| J3 | 1 | Micro-Fit 3.0 | — | — | Molex | 436500300 | Fit |
| J4 | 1 | RAIL MONITOR | — | — | Samtec | TSW-106-07-G-S | DNP |
| J5 | 1 | NANO SIM | — | — | GCT | SIM8051-6-0-14-01-A | Fit |
| J6 | 1 | SMA LTE | — | — | Amphenol RF | 132134-16 | Fit |
| J7 | 1 | CORTEX SWD | — | — | Samtec | FTSH-105-01-L-DV-007-K | Fit |
| J8 | 1 | Keyed 8-way | — | — | JST | B08B-JWPF-SK-R | Fit |
| L1 | 1 | 1uH | — | — | Coilcraft | XAL5030-102MEC | Fit |
| L2 | 1 | 470nH | — | — | Coilcraft | XFL4015-471MEC | Fit |
| L3 | 1 | 2.2uH | — | — | Coilcraft | XAL4020-222MEC | Fit |
| L4 | 1 | 10uH | — | — | Coilcraft | XAL1010-103MED | Fit |
| Q1, Q2, Q4, Q5, Q7, Q8 | 6 | PMV16XN | — | — | Nexperia | PMV16XNR | Fit |
| Q3 | 1 | DMP2008UFG | — | — | Diodes Incorporated | DMP2008UFG-7 | Fit |
| R1 | 1 | 1k 1% | 1206 | — | Vishay | CRCW12061K00FKEAHP | Fit |
| R2, R3, R10, R11, R20, R21, R62, R69, R74, R76, R78, R81 | 12 | 10k 0.1% | 0603 | — | Yageo | RT0603BRD0710KL | Fit |
| R4, R17, R27, R28, R29, R38, R58, R77, R79 | 9 | 100k 1% | 0603 | — | Yageo | RC0603FR-07100KL | Fit |
| R5, R61 | 2 | 4k7 0.1% | 0603 | — | Yageo | RT0603BRD074K7L | Fit |
| R6, R22, R39, R40, R52, R53 | 6 | 1k 1% | 0603 | — | Yageo | RC0603FR-071KL | Fit |
| R7 | 1 | 24k9 1% | 0603 | — | Yageo | RC0603FR-0724K9L | Fit |
| R8, R9 | 2 | 2k7 1% | 0603 | — | Yageo | RC0603FR-072K7L | Fit |
| R12 | 1 | 5k23 | 0603 | — | Yageo | RC0603FR-075K23L | Fit |
| R13 | 1 | 30k1 | 0603 | — | Yageo | RC0603FR-0730K1L | Fit |
| R14 | 1 | 511k 0.1% | 0603 | — | Yageo | RT0603BRD07511KL | Fit |
| R15 | 1 | 91k 0.1% | 0603 | — | Yageo | RT0603BRD0791KL | Fit |
| R16, R33 | 2 | 390k 1% | 0603 | — | Yageo | RC0603FR-07390KL | Fit |
| R18, R19, R45, R67, R80 | 5 | 47k 1% | 0603 | — | Yageo | RC0603FR-0747KL | Fit |
| R23 | 1 | 0R | 0402 | — | Yageo | RC0402JR-070RL | Fit |
| R24 | 1 | 237k 0.1% | 0603 | — | Yageo | RT0603BRD07237KL | Fit |
| R25 | 1 | 33k2 0.1% | 0603 | — | Yageo | RT0603BRD0733K2L | Fit |
| R26 | 1 | 10M 0.1% | 1206 | — | Vishay | MCA1206MD1005BP100 | Fit |
| R30 | 1 | 1R 1% | 2512 | — | Vishay | CRCW25121R00FKEGHP | Fit |
| R31 | 1 | 3k32 1% | 0603 | — | Yageo | AR0603FR-073K32L | Fit |
| R32 | 1 | 220R | 0603 | — | Yageo | RC0603FR-07220RL | Fit |
| R34 | 1 | 2R2 1% | 2512 | — | Vishay | CRCW25122R20FKEGHP | Fit |
| R35 | 1 | 100R | 0603 | — | Yageo | RC0603FR-07100RL | Fit |
| R36 | 1 | 1M27 1% | 0603 | — | Yageo | RC0603FR-071M27L | Fit |
| R37 | 1 | 499k 1% | 0603 | — | Vishay | CRCW0603499KFKEBC | Fit |
| R41, R46, R47 | 3 | 470k | 0603 | — | Yageo | RC0603FR-07470KL | Fit |
| R42 | 1 | 510R 1% | 0603 | — | Yageo | RC0603FR-07510RL | Fit |
| R43 | 1 | 82k 1% | 0603 | — | Yageo | RC0603FR-0782KL | Fit |
| R44 | 1 | 5mR 1% 1W | 2512 | — | Vishay | WSL25125L000FEA | Fit |
| R48, R49 | 2 | 2k2 | 0603 | — | Yageo | RC0603FR-072K2L | Fit |
| R50 | 1 | 68R 1% 1W | 2512 | — | Vishay | CRCW251268R0FKEGHP | Fit |
| R51 | 1 | 22R 1% 1W | 2512 | — | Vishay | CRCW251222R0FKEGHP | Fit |
| R54, R55 | 2 | 470R 1% | 0603 | — | Yageo | RC0603FR-07470RL | Fit |
| R56, R57, R59 | 3 | 150k 1% | 0603 | — | Yageo | RC0603FR-07150KL | Fit |
| R60 | 1 | 32k4 0.1% | 0603 | — | Yageo | RT0603BRD0732K4L | Fit |
| R63 | 1 | 1k33 1% | 0603 | — | Yageo | RC0603FR-071K33L | Fit |
| R65 | 1 | 15k 0.1% | 0603 | — | Yageo | RT0603BRD0715KL | Fit |
| R66 | 1 | 23k2 0.1% | 0603 | — | Yageo | RT0603BRD0723K2L | Fit |
| R68 | 1 | 39k2 0.1% | 0603 | — | Yageo | RT0603BRD0739K2L | Fit |
| R70 | 1 | 750R 1% | 0603 | — | Yageo | RC0603FR-07750RL | Fit |
| R73 | 1 | 93k1 1% | 0603 | — | Yageo | RC0603FR-0793K1L | Fit |
| U1 | 1 | STUSB4500L | — | — | STMicroelectronics | STUSB4500LQTR | Fit |
| U2 | 1 | 74LVC1G02 | — | — | Texas Instruments | SN74LVC1G02DBVR | Fit |
| U3, U14, U22 | 3 | TPS259470A | — | — | Texas Instruments | TPS259470ARPWR | Fit |
| U4 | 1 | CP2104 | — | — | Silicon Labs | CP2104-F03-GM | Fit |
| U5 | 1 | TXU0202 | — | — | Texas Instruments | TXU0202DCUR | Fit |
| U6 | 1 | BQ25628E | — | — | Texas Instruments | BQ25628ERYKR | Fit |
| U7 | 1 | TPS63802 | — | — | Texas Instruments | TPS63802DLAR | Fit |
| U8 | 1 | TPS61099 | — | — | Texas Instruments | TPS61099DRVR | Fit |
| U9 | 1 | nRF9151-LACA-R | — | — | Nordic Semiconductor | nRF9151-LACA-R | Fit |
| U10, U26 | 2 | TPS3808G01 | — | — | Texas Instruments | TPS3808G01DBVR | Fit |
| U11, U17, U18 | 3 | TPS22918 | — | — | Texas Instruments | TPS22918DBVR | Fit |
| U12, U25, U29 | 3 | TPS3808G33 | — | — | Texas Instruments | TPS3808G33DBVR | Fit |
| U13 | 1 | SN74LVC1G14 | — | — | Texas Instruments | SN74LVC1G14DBVR | Fit |
| U15 | 1 | AQY212EH | — | — | Panasonic | AQY212EH | Fit |
| U16 | 1 | MAX17260SETD+ | — | — | Analog Devices | MAX17260SETD+ | Fit |
| U19 | 1 | TMUX1511 | — | — | Texas Instruments | TMUX1511PWR | Fit |
| U20 | 1 | TB200B NH3 | — | — | EC Sense | 04-TB200B-EC4-NH3-100-01 | External |
| U21 | 1 | SHT31-ARP-B | — | — | Sensirion | SHT31-ARP-B | External |
| U23 | 1 | TPS7A2033 | — | — | Texas Instruments | TPS7A2033PDBVR | Fit |
| U27 | 1 | SN74LVC1G123 | — | — | Texas Instruments | SN74LVC1G123DCTR | Fit |
| U28 | 1 | SN74LVC74A | — | — | Texas Instruments | SN74LVC74APWR | Fit |
| U31 | 1 | SN74LVC3G17 | — | — | Texas Instruments | SN74LVC3G17DCTR | Fit |

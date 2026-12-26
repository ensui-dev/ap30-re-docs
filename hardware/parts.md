# Parts

Every part we could see, by function. Generated from [parts.tsv](data/parts.tsv), which has the full evidence for each
row and the pins. A question mark in the description means a candidate, not a fact.

"Side" is the screen side or the battery side of the board. References are ours. What the tags mean:
[Evidence and tags](../method/evidence.md).


## Main chip, storage, clock

| Ref | Part | Marking | Side | Status | Evidence |
|---|---|---|---|---|---|
| U1 | RKNanoD-G | Rockchip / RKNANOD-G | screen | identified | [AP30 photo] [AP30] |
| Y1 | 24.000 MHz | 24.000 MHZ | screen | identified | [AP30 photo] |
| U2 | TM3F04GUAI SD NAND 4 Gbit (Titan Micro)? | TM3F4GUAI | screen | candidate | [AP30 photo] [measured] [WEB] [?] |

## Audio

| Ref | Part | Marking | Side | Status | Evidence |
|---|---|---|---|---|---|
| U4 | CS43198 | CIRRUS / CS43198 | screen | identified | [AP30 photo] [AP30] [WEB] |
| Y2 | 24.576 MHz | 24.576 MHZ | screen | identified | [AP30 photo] |
| U9 | unknown | 4576 | screen | unknown | [AP30 photo] |
| U6 | RT6863 | 6863D | battery | identified | [AP30 photo] [WEB] |
| U7 | WSP6580Q? audio switch | A80Q / QAMc | battery | candidate | [AP30 photo] [WEB] [?] |
| J3 | jack, small gold barrel (3.5 mm?) | mark Y | battery | identified | [AP30 photo] [?] |
| J4 | jack, larger barrel (4.4 mm?) | mark B | battery | identified | [AP30 photo] [?] |
| MK1 | electret microphone (mono, ALC5686 input) | brass top, 3 holes | battery | identified | [AP30 photo] [measured] |
| Q2 | MMST3904? NPN (K2N, beside U7) | K2N | battery | candidate | [AP30 photo] [WEB] [?] |
| D10 | 88 TVS? (by MK1) | 88 | battery | candidate | [AP30 photo] [?] |
| D11 | 88 TVS? (by J3 tabs) | 88 | battery | candidate | [AP30 photo] [?] |
| D12 | 88 TVS? (under J3 upper tab; marking 88 or R0) | 88 (or R0) | battery | candidate | [AP30 photo] [?] |
| D17 | 88 TVS? (4-part row by MK1) | 88 | battery | candidate | [AP30 photo] [?] |
| D19 | 88 TVS? (by J4 left ovals) | 88 | screen | candidate | [AP30 photo] [?] |
| D20 | 88 TVS? (by J4 left ovals) | 88 | screen | candidate | [AP30 photo] [?] |
| D21 | 88 TVS? (between J4 top ovals) | 88 | screen | candidate | [AP30 photo] [?] |

## USB

| Ref | Part | Marking | Side | Status | Evidence |
|---|---|---|---|---|---|
| U5 | ALC5686 | ALC5686 | screen | identified | [AP30 photo] [measured] |
| Y3 | 24.000 MHz | 24.000 MHZ | screen | identified | [AP30 photo] |
| U8 | USB 2.0 DPDT switch, SGM7227YUWQ10G? (marking 7227) | 7227 | screen | candidate | [AP30 photo] [WEB] |
| U10 | unknown (ESD / switch?) | mBJ3H | battery | unknown | [AP30 photo] |
| J2 | USB-C receptacle | 16-pin SMD | battery | identified | [AP30 photo] |
| D1 | B5819W? Schottky (SL, left) | SL | screen | candidate | [AP30 photo] [WEB] |
| D2 | B5819W? Schottky (SL, right) | SL | screen | candidate | [AP30 photo] [WEB] |
| TP12 | round copper pad by U5 (unlabelled) | – | screen | identified | [AP30 photo] |
| TP13 | round copper pad by U5 (unlabelled) | – | screen | identified | [AP30 photo] |
| R2 | 0 ohm jumper (by U5 / U21) | 0 | screen | identified | [AP30 photo] [?] |
| U22 | small 6-pad part by J2 (populated? see notes) | – | battery | unknown | [AP30 photo] |
| D13 | 88 TVS? (USB-C pad row) | 88 | battery | candidate | [AP30 photo] [?] |
| D14 | 88 TVS? (USB-C pad row) | 88 | battery | candidate | [AP30 photo] [?] |
| D15 | 88 TVS? (outer USB-C pads) | 88 | battery | candidate | [AP30 photo] [?] |

## Bluetooth

| Ref | Part | Marking | Side | Status | Evidence |
|---|---|---|---|---|---|
| U17 | JieLi BT SoC (AC6956C4?) | JL / FP00115-56C4 | battery | candidate | [AP30 photo] [AP30] [WEB] |
| Y4 | 24.000 MHz | 24.000 MHZ | battery | identified | [AP30 photo] |
| ANT1 | coax + FPC antenna | B_1597-2.4G_A1 | – | identified | [AP30 photo] |
| D16 | 88 TVS? (by U17 / Y4) | 88 | battery | candidate | [AP30 photo] [?] |

## Display, keys, card slot, clock chip, test pads

| Ref | Part | Marking | Side | Status | Evidence |
|---|---|---|---|---|---|
| J1 | display FPC 22-pin | silk 1, 22 | screen | identified | [AP30 photo] |
| J5 | microSD slot | – | battery | identified | [AP30 photo] |
| SW1 | ALPS encoder (+ push?) | frame 6M1 | screen | identified | [AP30 photo] [AP30] |
| RN1 | key resistor ladder (resistors not identified; logical block) | – | – | candidate | [AP30] [EVK] |
| SW2 | tact switch (ladder key) | – | screen | identified | [AP30 photo] [AP30] |
| SW3 | tact switch (ladder key) | – | screen | identified | [AP30 photo] [AP30] |
| SW4 | tact switch (ladder key) | – | screen | identified | [AP30 photo] [AP30] |
| SW5 | tact switch (ladder key) | – | screen | identified | [AP30 photo] [AP30] |
| SW6 | tact switch (ladder key) | – | screen | identified | [AP30 photo] [AP30] |
| SW7 | tact switch (ladder key) | – | screen | identified | [AP30 photo] [AP30] |
| SW8 | tact switch (ladder key) | – | screen | identified | [AP30 photo] [AP30] |
| SW9 | tact switch (ladder key) | – | screen | identified | [AP30 photo] [AP30] |
| U3 | AT85163S RTC | AnalogTek / AT85163S | screen | identified | [AP30 photo] [AP30] [WEB] [?] |
| Y5 | 32.768 kHz? | AQQT | screen | candidate | [AP30 photo] [?] |
| U19 | unknown 8-lead | – | screen | unknown | [AP30 photo] |
| U21 | inductor? (moulded, 2 terminals; ref kept) | – | screen | candidate | [AP30 photo] [?] |
| TP1 | test pad CLK | CLK | battery | identified | [AP30 photo] |
| TP2 | test pad G | G | battery | identified | [AP30 photo] |
| TP3 | test pad G | G | battery | identified | [AP30 photo] |
| TP4 | test pad TX | TX | battery | identified | [AP30 photo] |
| TP7 | test pad P | P | screen | identified | [AP30 photo] |
| TP8 | test pad M | M | screen | identified | [AP30 photo] |
| TP9 | test pad SCL | SCL | screen | identified | [AP30 photo] |
| TP10 | test pad SDA | SDA | screen | identified | [AP30 photo] |
| TP11 | test pad VDD | VDD | screen | identified | [AP30 photo] |
| TP14 | round gold pad by H2 (side B, no silk) | – | battery | identified | [AP30 photo] |
| TP15 | round pad by H2 (side A, no silk) | – | screen | identified | [AP30 photo] |
| R1 | 0 ohm jumper (by SW6) | 0 | screen | identified | [AP30 photo] |
| R4 | 0402 passive, key-ladder chain by SW3 | – | screen | candidate | [AP30 photo] [?] |
| R5 | 0402 passive, key-ladder chain SW4-SW3 | – | screen | candidate | [AP30 photo] [?] |
| R6 | 0402 passive by D18 (R or C?) | – | screen | candidate | [AP30 photo] [?] |
| R7 | 0402 passive above SW7 | – | screen | candidate | [AP30 photo] [?] |
| R8 | 0402 passive above SW7 | – | screen | candidate | [AP30 photo] [?] |
| R9 | 0402 passive between SW8 and SW9 | – | screen | candidate | [AP30 photo] [?] |
| R10 | 0402 passive between SW8 and SW9 | – | screen | candidate | [AP30 photo] [?] |
| R11 | 0402 passive between SW8 and SW9 | – | screen | candidate | [AP30 photo] [?] |
| D18 | 88 TVS? (SW4 ladder node) | 88 | screen | candidate | [AP30 photo] [?] |

## Power

| Ref | Part | Marking | Side | Status | Evidence |
|---|---|---|---|---|---|
| J6 | battery pads | BAT+ BAT- NTC | – | identified | [AP30 photo] |
| U20 | battery protection (unreadable) | under kapton | – | unknown | [AP30 photo] |
| Q1 | AO3415? P-MOSFET | AFCP | battery | candidate | [AP30 photo] [WEB] [?] |
| U11 | Li-ion charger, SC70562B-class? (Southchip) | 705628 / 70562B / 70562A (last glyph unsure) | screen | candidate | [AP30 photo] [WEB] [?] |
| U12 | unknown SOT-23-5 | S2ZQ | screen | unknown | [AP30 photo] |
| U13 | buck? SOT-23-6 | 06T2 | screen | unknown | [AP30 photo] [?] |
| U14 | DC-DC / charger? | DP1 / 165 | screen | unknown | [AP30 photo] [?] |
| U15 | LDO? SOT-23-5 | D00HAV (or DOOHAV: O / 0 unclear) | battery | unknown | [AP30 photo] [?] |
| U16 | LDO? SOT-23-5 | D00HAV (or DOOHAV: O / 0 unclear) | screen | unknown | [AP30 photo] [?] |
| TP5 | test pad G | G | screen | identified | [AP30 photo] |
| TP6 | test pad 5V | 5V | screen | identified | [AP30 photo] |
| U18 | unknown DFN | L2AOU | battery | unknown | [AP30 photo] |
| Q3 | MMST3904? NPN (K2N, below U18) | K2N | battery | candidate | [AP30 photo] [WEB] [?] |
| H1 | mounting hole, plated ring | ring | screen | identified | [AP30 photo] |
| H2 | mounting hole, plated ring | ring | screen | identified | [AP30 photo] |
| H3 | mounting hole, plated ring | ring | screen | identified | [AP30 photo] |
| H4 | mounting hole, plated ring | ring | screen | identified | [AP30 photo] |
| H5 | mounting hole, plated ring | ring | screen | identified | [AP30 photo] |
| Q4 | 4J small transistor? (SC-70 class) | 4J | screen | unknown | [AP30 photo] |
| Q6 | 4J small transistor? (SC-70 class) | 4J | screen | unknown | [AP30 photo] |
| Q7 | 4J small transistor? (SC-70 class) | 4J | screen | unknown | [AP30 photo] |
| Q5 | 3T small transistor? (SOT-23 / SC-70 class) | 3T | screen | unknown | [AP30 photo] |
| Q8 | 3T small transistor? (SOT-23 / SC-70 class) | 3T | screen | unknown | [AP30 photo] |
| L1 | moulded inductor (U13's?) | – | screen | candidate | [AP30 photo] [?] |
| L2 | moulded inductor? (by U14) | – | screen | candidate | [AP30 photo] [?] |
| L3 | moulded inductor? (by U14) | – | screen | candidate | [AP30 photo] [?] |
| R3 | 0 ohm jumper (between U15 and Q1) | 0 | battery | identified | [AP30 photo] |
| D3 | B5819W? Schottky (SL, top edge, B) | SL | battery | candidate | [AP30 photo] [WEB] |

## Not fitted

The board has an empty footprint for a larger storage chip (153 balls) next to the fitted one, and a few empty places
for small parts, among them the matching parts of the Bluetooth antenna [AP30 photo].

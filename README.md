# BarnAura A16

An open hardware schematic for a battery-powered livestock air quality monitor. The design pairs a Nordic nRF9151 cellular controller with an external ammonia module over UART and an analogue temperature and humidity sensor. It uses a protected single-cell 20 Ah pack and one USB-C port for charging and serial service.

**Engineering prototype.** The schematic is available for review. It has no production approval or field validation. Do not rely on it for safety alarms.

## Explore the design

- [Read the eight-sheet schematic](BarnAura-A16.pdf)
- [Open the KiCad project](hardware/kicad/BarnAura.kicad_pro)
- [Review the parts list](hardware/bom/BarnAura-A16.md) or download the [full CSV](hardware/bom/BarnAura-A16.csv)
- [Review the passive components](hardware/bom/BarnAura-A16-passives.md) or download the [passive CSV](hardware/bom/BarnAura-A16-passives.csv)

Download the whole source tree. Use KiCad 10 with its standard footprint libraries. Keep the local symbol library and sheet files together. Open BarnAura.kicad_pro and select the schematic editor. To run the electrical rules check from the repository root, use

```sh
kicad-cli sch erc --exit-code-violations -o erc.rpt hardware/kicad/BarnAura.kicad_sch
```

## Validation status

KiCad 10.0.9 reported zero electrical rule violations. The design contains 214 references, including 202 fitted parts, four unpopulated positions and eight external references. The A16 netlist contains 242 nets and 823 pin connections.

Five of twelve simulated shutdown cases failed the timing or voltage criteria. Verify that the GPIO supply drops below 0.3 V before radio VDD drops through 3.0 V. Test abrupt power loss, cold operation and transmit loads before relying on power sequencing. Eighteen board references still need footprint assignments. Check battery protection, charge temperature limits and pulse ratings before building.

This release covers the schematic and component lists. PCB layout, firmware, enclosure and simulation tools are outside this release.

## Licence

Copyright 2026 BarnAura contributors. The original hardware source and accompanying design documentation are licensed under [CERN-OHL-S-2.0](LICENSE). See [NOTICE](NOTICE.md) for scope and redistribution terms.

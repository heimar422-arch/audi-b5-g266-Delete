# Audi A4 B5 G266 EEPROM Guide

English community documentation for a tested Audi A4 B5 VDO D07 G266 oil-level sensor disable modification.

## Keywords
Audi A4 B5, 1999, 1.9 TDI AFN 81 kW, VDO D07, 8D0 920 900, 93C86 EEPROM, G266, OIL SENSOR, partial FIS, 0x0026, 3A to 0A.

## Tested modification
93C86 EEPROM address `0x0026`:
- Original: `3A`
- Modified: `0A`
- Bit 5: `1 -> 0`
- Bit 4: `1 -> 0`

The documented vehicle was driven several hundred kilometres after the modification without the G266/OIL SENSOR warning returning.

Open `index.html` locally or publish the repository with GitHub Pages.

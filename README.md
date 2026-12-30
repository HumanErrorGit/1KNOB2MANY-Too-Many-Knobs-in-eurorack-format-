# 1knob2many



Original design by Tim Escobedo

This is an attempt to convert it to the eurorack format, with some changes to the design, to our taste. Mainly focused on driving percussion sounds, but YMMV.

Schematic and pcb by Koek en NMNN

## Files

- `kicad/` – current schematic (KiCad 10). Open `TMK-EURO.kicad_pro`. A PDF and BOM are in `kicad/export/`.
- `eagle/` – the original Eagle schematic, board and front panel (rev 0.1.1x), kept for reference. The Eagle board does not match the new schematic; the front panel still does.

Rev 0.2 moves the circuit to the Eurorack +12 V / -12 V rails, fixes the supply and output wiring, and replaces the optocoupler CV inputs with LM13700 voltage-controlled resistors. The full change list is on the first sheet of the schematic.

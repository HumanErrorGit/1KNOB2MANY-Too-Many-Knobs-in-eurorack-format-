# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A hardware project, not software: a Eurorack (+12 V / -12 V) adaptation of Tim Escobedo's "Too Many Knobs" fuzz, aimed at percussion. There is nothing to build or test except the schematic itself.

- `kicad/` – the current design, a **KiCad 10** project (`TMK-EURO.kicad_pro`). Schematic only; no PCB has been laid out for it yet.
- `eagle/` – the original Eagle 8 schematic, board, library, BOM and front panel (rev 0.1.1x). Kept for reference only. The Eagle board does **not** match the KiCad schematic. The front panel is still valid: the KiCad schematic keeps the same pots, jacks and switch.

## Commands

All checks go through `kicad-cli` (KiCad 10), run from `kicad/`:

```bash
kicad-cli sch erc --severity-all TMK-EURO.kicad_sch
```

```bash
kicad-cli sch export pdf -o export/TMK-EURO-schematic.pdf TMK-EURO.kicad_sch
```

```bash
kicad-cli sch export netlist --format kicadsexpr -o /tmp/tmk.net TMK-EURO.kicad_sch
```

ERC must stay at 0 errors / 0 warnings. Re-export `export/TMK-EURO-schematic.pdf` and `export/TMK-EURO-bom.csv` after any schematic change; they are committed so the design can be read on GitHub.

If KiCad 10 is not installed, the official `kicad/kicad:10.0` Docker image contains `kicad-cli` and the standard libraries.

## Schematic structure

Hierarchical, root `TMK-EURO.kicad_sch` plus four sheets that talk to each other only through global labels:

| Sheet | File | Contents |
|---|---|---|
| Fuzz core | `core.kicad_sch` | input level, U1A fuzz core, U1B rectifier, diode clipper |
| CV control | `cv.kicad_sch` | CV jacks, V-to-I converters, LM13700 voltage-controlled resistors |
| Outputs | `outputs.kicad_sch` | level pots, U3 output buffers, jacks |
| Power | `power.kicad_sch` | Eurorack header, protection, starve circuit, all IC supply pins and decoupling |

Global nets: `IN_LVL`, `MUFFLE_W`, `CORE_P` (core ↔ VCRs), `STG1`, `STG2`, `CLIP` (core → outputs), `+VS` / `-VS` (starved supply, power symbols from the project library `TMK.kicad_sym`).

Signal flow: IN → INPUT pot → U1A (LED feedback, LEAKBACK divider, MUFFLEPASS/RESONATOR positive-feedback network) → STAGE 1 → U1B full-wave rectifier → STAGE 2 → BIAS blend → asymmetric clipper → STAGE 3 / OUT.

## Things that are deliberate

- **Signal reference is GND.** The Eagle design's half-supply net `VR` no longer exists.
- **U1 (TL072) runs from `+VS` / `-VS`**, the STARVE rails (about ±1.6 V to ±9.4 V), not from ±12 V. Every other IC is on ±12 V.
- **U1B has no anti-saturation diode.** It is the single-op-amp full-wave rectifier; adding the "missing" clamp diode turns it into a half-wave rectifier and removes the octave effect.
- **CV = voltage-controlled resistor in parallel with a pot.** U4 (both halves) is a floating VCR across MUFFLEPASS RV2 pin 3–wiper; U5A is a grounded, AC-coupled VCR across FEEDBACKGAIN. Resistance is `k / CV`; 0 V or negative CV switches the OTA off so the pot works alone. Do not go back to optocouplers.
- **Pot pins:** pin 1 = CCW end (Eagle `A`), pin 2 = wiper (`S`), pin 3 = CW end (`E`). Which end goes where sets knob direction, so do not swap them casually.
- **Reference designators** of parts carried over from Eagle keep their number (`VR7` → `RV7`, `R4` → `R4`, jacks `U1…U7` → `J1…J7`, `X1` → `J8`). New parts start at R20, C20, D8, RV17.
- RV17 / RV18 (CV depth) are board trimmers, not panel pots, so the existing front panel still fits.

## Conventions

- Symbols come from the stock KiCad 10 libraries; footprints are assigned (THT, DIP, Thonkiconn PJ398SM jacks, Alpha 9 mm pots). SW1 has no footprint yet.
- All symbol pins sit on the 1.27 mm grid; keep it that way.
- The "what changed versus Eagle" list lives as a text block on the root sheet. Update it when the circuit changes.

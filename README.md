# Sensor Amplifier PCB (Gain ×41)

A simple 2-layer KiCad board that amplifies a 0–100 mV sensor signal to
roughly 0–4.1 V, sized for an Arduino-class ADC input.

![3D view](board-3d.png)

## Specs
- Topology: non-inverting amplifier, gain = 1 + 40k/1k = 41
- Op-amp: MCP6002 (SOIC-8), single 5 V supply, rail-to-rail in/out
- Input: 0–100 mV · Output: ≈0–4.1 V
- Board: 41 × 35 mm, 2 layers, GND pour on both layers
- Mounting: 4 holes (3× M3, 1× M2.5)
- Connectors: 5.08 mm screw terminals — IN, OUT, +5V/GND, wire entry
  facing outward from the board edge
- Decoupling: 100 nF at the op-amp, 10 µF bulk at power input
- Power LED with 1 kΩ current-limit resistor
- Unused op-amp channel tied as a voltage follower

## Design notes
- Offset: the MCP6002's worst-case input offset (±4.5 mV) is amplified
  by the gain of 41, so output offset can reach ≈±184 mV worst case.
  Fine for coarse sensor reading; calibrate or pick a lower-offset
  op-amp if absolute accuracy matters.

## Verification
- Single-supply 5 V circuit in `ltspice/` (expected results in its
  README; simulated in LTspice 22 Dec 2026: 0-100 mV in, 0-4.10 V out, gain 41)
- KiCad ERC: 0 errors, 0 warnings
- KiCad DRC: 0 errors, 0 unconnected
- Gerber + drill files exported in `gerbers/`, BOM in `sensor-amp-pcb.csv`

## Status
Designed and DRC-verified in KiCad. Not yet fabricated or bench-tested.

## Files
- `sensor-amp-pcb.kicad_sch / .kicad_pcb` — KiCad 10 source
- `gerbers/` — fabrication outputs
- `ltspice/` — single-supply simulation schematic + expected results
- `sensor-amp-pcb.csv` — bill of materials

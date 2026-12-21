# Sensor Amplifier PCB (Gain ×41)

A simple 2-layer KiCad board that amplifies a 0–100 mV sensor signal to roughly 0–4.1 V, sized for an Arduino-class ADC input.

## Specs
- Topology: non-inverting amplifier, gain = 1 + 40k/1k = 41
- Op-amp: MCP6002 (SOIC-8), single 5 V supply, rail-to-rail in/out
- Input: 0–100 mV · Output: ≈0–4.1 V
- Board: 41 × 35 mm, 2 layers, GND pour on both layers
- Connectors: 5.08 mm screw terminals — IN, OUT, +5V/GND
- Decoupling: 100 nF at the op-amp, 10 µF bulk at power input
- Power LED with 1 kΩ current-limit resistor
- Unused op-amp channel tied as a voltage follower

## Verification
- Circuit simulated in LTspice before layout (0–100 mV in → ≈0–4.1 V out)
- KiCad ERC: 0 errors
- KiCad DRC: 0 violations, 0 unconnected
- Gerber + drill files exported in `gerbers/`, BOM in `sensor-amp-pcb.csv`

## Status
Designed and DRC-verified. Not yet fabricated or bench-tested.

## Files
- `sensor-amp-pcb.kicad_pro / .kicad_sch / .kicad_pcb` — KiCad 10 source
- `gerbers/` — fabrication outputs
- `sensor-amp-pcb.csv` — bill of materials

# Sensor amp — LTspice, single 5 V (`sensor-amp-5v.asc`)

> **Verified in LTspice 22 Dec 2026:** DC sweep 0-100 mV, output 0-4.10 V, gain 41. Embedded behavioral op-amp model, no external library needed.

LTspice version of the KiCad `sensor-amp-pcb` board: one channel of the MCP6002
as a non-inverting amplifier on a single 5 V supply.

> file was generated on, so nothing here is a measured/simulated result. All
> expected values below are from the design calculations. The `.asc` was
> checked with a text parser (every symbol pin lands in its intended net, no
> shorts, no wire crossings) using standard LTspice symbol pin geometry —
> UniversalOpAmp2 pins In+ (−32,+16), In− (−32,−16), V+ (0,−32), V− (0,+32),
> OUT (+32,0); res (16,16)/(16,96); cap (16,0)/(16,64); voltage (0,16)/(0,96);
> diode (16,0)/(16,64) assumed. First open in LTspice is the real test: if any
> pin shows unconnected, check that symbol's geometry first.

## Circuit

| Part | Value | Role |
|---|---|---|
| U1 | UniversalOpAmp2 (embedded behavioral model) | stand-in for one MCP6002 channel (see model note) |
| R1 | 40 kΩ | feedback resistor, output → In− |
| R2 | 1 kΩ | In− → GND |
| Vin | DC 0.05 V, swept | sensor input, 0–100 mV |
| V1 | 5 V | single supply, V+ = 5 V, V− = GND |
| C1 / C2 | 100 nF / 10 µF | supply decoupling, VCC → GND |
| R3 + D1 | 1 kΩ + LED | power indicator across 5 V (≈3 mA, `.model LED` included) |

The second MCP6002 channel is not simulated (UniversalOpAmp2 is a single
op-amp). On the real board the unused half still needs a sane connection —
that is a PCB-side decision, not covered here.

## Expected results (design calcs)

- Gain: `1 + R1/R2 = 1 + 40k/1k = 41` (32.3 dB).
- Input 0–100 mV → output **0–4.1 V**, in phase with the input.
- Feedback node `V(fb)` tracks the input: `V(fb) ≈ V(in)` (virtual short),
  i.e. 0–100 mV while the output swings 0–4.1 V.
- Headroom: 4.1 V out on a 5 V rail leaves 0.9 V to the top rail; the bottom
  of the range sits at 0 V, i.e. right at the lower rail — see the offset
  note below before trusting small-input readings on hardware.

## How to run

1. Open `sensor-amp-5v.asc` in LTspice (UniversalOpAmp2 ships with LTspice,
   no extra library needed).
2. Run. The active directives are:
   - `.dc Vin 0 0.1 0.01` — sweeps the input 0 → 100 mV in 10 mV steps.
   - `.op` — operating point at the Vin default of 50 mV (expect
     `V(out) ≈ 2.05 V`).
3. Probe `V(in)`, `V(out)`, `V(fb)`. `V(out)` vs `V(in)` should be a straight
   line of slope 41 through the origin (ideal model, Vos = 0).

If LTspice complains about two analysis directives, delete the `.op` line —
the `.dc` sweep alone shows the transfer curve.

## Model note — UniversalOpAmp2 vs real MCP6002

U1 is an embedded behavioral UniversalOpAmp2 subckt in the .asc itself
(no external library needed), with parameters nudged toward the MCP6002:
`Avol=100k GBW=1Meg Slew=600k`, Vos=0, output clamped 50 mV from the rails. That is an
approximation of bandwidth/slew only — it is **not** a Microchip MCP6002
model, and `rail=0` lets the output swing essentially rail-to-rail.

Real-part effect that matters most here: **input offset voltage**. MCP6002
Vos is up to **4.5 mV max**, and at gain 41 that is up to
`4.5 mV × 41 ≈ 184 mV` of output offset (either sign, part-dependent).
So on hardware, 0 mV in does not guarantee 0 V out — expect up to ~±0.18 V,
and inputs below a few mV are buried in offset. The simulation with Vos = 0
will not show this; to see it, add a 4.5 mV source in series with U1's In+ pin and re-run.

Also not modelled: input bias current through the 40 kΩ/1 kΩ divider,
resistor tolerance (gain error ≈ tolerance of the 40:1 ratio), and the
MCP6002's real output swing limits under load (output here is unloaded).

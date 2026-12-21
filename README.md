# Sallen-Key Low-Pass Filter PCB (fc ≈ 1 kHz, single 5 V)

A 2nd-order Sallen-Key Butterworth low-pass filter board running from a single 5 V supply. The second MCP6002 channel generates the 2.5 V reference (virtual ground) the signal sits on.

## Specs
- Topology: Sallen-Key LPF, Butterworth (Q ≈ 0.71)
- fc = 1 / (2π·16k·10n) ≈ 995 Hz ≈ 1 kHz
- Passband gain: 1 + 5.9k/10k = 1.59 (≈4 dB) — this gain is what sets Q
- Op-amp: MCP6002 (SOIC-8); U1A = filter, U1B = 2.5 V reference buffer
- Vref: 10k/10k divider from +5 V, 100 nF filter cap, buffered follower
- Input AC-coupled (1 µF + 100 kΩ bias to Vref, ≈1.6 Hz high-pass corner)
- Signal: up to ±1 V peak in → 2.5 V ± 1.59 V out, inside the 5 V rails
- Board: 2 layers, GND pour on both layers
- Connectors: 5.08 mm screw terminals — IN, OUT, +5V/GND
- Power LED with 1 kΩ current-limit resistor

## Design notes
- The gain-setting resistor and the non-inverting-input capacitor return to Vref, not GND — Vref is the AC ground in this single-supply version.
- Vref is routed as its own net; the GND pour does not connect to it.

## Verification
- Filter simulated in LTspice (±12 V version); single-supply biasing is the board adaptation
- KiCad ERC: 0 errors
- KiCad DRC: 0 errors, 0 unconnected
- Gerber + drill files in `gerbers/`

## Status
Designed and DRC-verified. Not yet fabricated or bench-tested.

## Files
- `sallen-key-lpf-pcb.kicad_pro / .kicad_sch / .kicad_pcb` — KiCad 10 source
- `gerbers/` — fabrication outputs

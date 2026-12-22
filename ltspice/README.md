# Sallen-Key LPF — LTspice, single 5 V (`sallen-key-lpf-5v.asc`)

> **Verified in LTspice 22 Dec 2026:** AC sweep, passband 4.0 dB, -3 dB cutoff at 1.0 kHz. Embedded behavioral op-amp model, no external library needed.

LTspice version of the KiCad `sallen-key-lpf-pcb` board: MCP6002 Sallen-Key
low-pass filter, fc ≈ 1 kHz, on a single 5 V supply with a buffered 2.5 V
reference (Vref) so the AC signal rides mid-rail.

> file was generated on, so nothing here is a measured/simulated result. All
> expected values below are from the design calculations. The `.asc` was
> checked with a text parser (every symbol pin lands in its intended net, no
> shorts, no wire crossings) using standard LTspice symbol pin geometry —
> UniversalOpAmp2 pins In+ (−32,+16), In− (−32,−16), V+ (0,−32), V− (0,+32),
> OUT (+32,0); res (16,16)/(16,96); cap (16,0)/(16,64); voltage (0,16)/(0,96).
> Several connections are made by net-label flags (`Vref`, `Vref_raw`, `fb`,
> `out`, `VCC`) instead of long wires — same-name flags are one net in
> LTspice. First open in LTspice is the real test: if any pin shows
> unconnected, check that symbol's geometry first.

## Circuit

| Part | Value | Role |
|---|---|---|
| U1 | UniversalOpAmp2 (embedded behavioral model) | filter amplifier (MCP6002 channel 1 stand-in) |
| Ra / Rb | 16 kΩ / 16 kΩ | Sallen-Key series resistors |
| C1 | 10 nF | feedback cap, output → node between Ra and Rb |
| C2 | 10 nF | node at Rb/In+ → Vref (AC ground, **not** GND) |
| Rf / Rg | 5.9 kΩ / 10 kΩ | gain set: Rf output → In−, Rg In− → Vref |
| Cin | 1 µF | input AC coupling |
| Rbias | 100 kΩ | input node bias to Vref |
| Rdiv1 / Rdiv2 | 10 kΩ / 10 kΩ | 5 V divider → Vref_raw = 2.5 V |
| Cref | 100 nF | Vref_raw → GND filtering |
| U2 | UniversalOpAmp2 (embedded behavioral model) | Vref buffer, voltage follower (MCP6002 channel 2) |
| Vin | `SINE(0 1 500)`, `AC 1` | ±1 Vpk input |
| V1 | 5 V | single supply |
| Cdec1 / Cdec2 | 100 nF / 10 µF | supply decoupling |

## Expected results (design calcs)

- Cutoff: `fc = 1 / (2π·R·C) = 1 / (2π × 16 kΩ × 10 nF) ≈ 995 Hz ≈ 1 kHz`
  (equal-R, equal-C Sallen-Key).
- Gain: `K = 1 + Rf/Rg = 1 + 5.9k/10k = 1.59` (4.03 dB), applied about Vref.
- Q: `Q = 1 / (3 − K) = 1 / 1.41 ≈ 0.71` — essentially Butterworth
  (0.707), so expect a flat passband with the −3 dB point (relative to the
  1.59 passband gain) right around fc ≈ 995 Hz, rolling off at
  −40 dB/decade above it.
- Vref: divider gives 2.5 V; U2 buffers it, so `V(Vref) = 2.5 V` DC and
  stays put while C2/Rg/Rbias dump signal current into it.
- Time domain, ±1 Vpk in: output **2.5 V ± 1.59 V**, i.e. ≈0.91 V to
  4.09 V — inside the 5 V rail with ~0.9 V headroom each side. The coupled
  input node (`bias`) sits at 2.5 V ± 1 V.
- Input high-pass corner from Cin + Rbias:
  `1 / (2π × 100 kΩ × 1 µF) ≈ 1.6 Hz` — negligible at audio frequencies,
  but visible as slight rolloff at the 10 Hz start of the AC sweep.

## How to run

1. Open `sallen-key-lpf-5v.asc` in LTspice (UniversalOpAmp2 ships with
   LTspice, no extra library needed).
2. Run — the active directive is `.ac dec 100 10 100k` (Vin has `AC 1`).
   Probe `V(out)`: expect ≈1.59 (4.0 dB) flat in the passband, −3 dB
   relative to that near 995 Hz, −40 dB/decade beyond. Note the AC plot is
   small-signal about the operating point, so the 2.5 V DC level does not
   appear in `V(out)` magnitude.
3. Time-domain check: comment out the `.ac` line and uncomment
   `;.tran 0 10m 0 1u` (Vin is already `SINE(0 1 500)`). Probe `V(out)`
   and `V(Vref)`: expect 2.5 V ± ~1.59 V sine at 500 Hz (500 Hz is in the
   passband, so near-full gain) and a flat 2.5 V Vref. Only one analysis
   directive should be active at a time.

## Model and component notes

U1/U2 are an embedded behavioral UniversalOpAmp2 subckt in the .asc itself
(no external library needed) with parameters nudged toward the MCP6002:
`Avol=100k GBW=1Meg Slew=600k`, Vos=0, output clamped 50 mV from the rails. Approximation of
bandwidth/slew only — **not** a Microchip MCP6002 model; real Vos, bias
current, and output-swing limits are not shown. At fc ≈ 1 kHz with 1 MHz
GBW, op-amp bandwidth has negligible effect on fc/Q here.

Filter caps C1/C2 set fc and Q directly, so on the real board use
**C0G/NP0 dielectric, 1% tolerance** (and 1% resistors for Ra/Rb/Rf/Rg) —
X7R/X5R capacitance shifts with voltage and temperature and would move fc
and spoil the Q = 0.71 alignment. The simulation uses ideal 10 nF / 16 kΩ,
so simulated fc will sit at the nominal 995 Hz; hardware spread comes from
component tolerance, roughly ±(R tol + C tol) on fc.

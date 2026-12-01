# LM386 Audio Amplifier PCB

A CMPE 110 team project by **Yixu Liu** and **Zachary Tsai**, taught by **Jahan Ghofraniha**. This project covers the path from audio-amplifier calculations and LTspice simulations to a KiCad PCB design, soldered hardware, and a powered speaker test setup.

![Assembled LM386 amplifier PCB](docs/images/assembled-pcb.jpg)

## Project goal and result

The course specification calls for two audio channels, individual volume controls, and a **2 W per channel design target into 4 Ω speakers** using LM386 amplifier blocks and a bridge arrangement.

The photographs document the populated hardware and powered bench setup with a connected speaker. The saved KiCad design passes its configured design-rule check with **0 violations, 0 unconnected items, and 0 schematic parity issues**. The power figures below are calculations and graph-based simulation estimates; 2 W is the design target.

## Design at a glance

| Item | Saved KiCad design |
| --- | --- |
| Supply | 6 V |
| Amplifiers | Three LM386 stages, U1–U3 |
| Input controls | Two 10 kΩ volume controls in the schematic |
| PCB | 115 mm × 74 mm, two copper layers |
| Component footprints | 33 |
| Routing | 193 track segments and three vias |
| Track widths | 0.30 mm signals, 0.50 mm outputs/ground, 0.60 mm switched supply |
| Ground | Back-layer copper fill |
| CAD version | KiCad 10.0.7 |

The saved circuit shares the middle amplifier, U2, between the two speaker output pairs. J3 connects the U1–U2 pair and J4 connects the U2–U3 pair. Each output is differential, and the shared stage means each output can depend on both inputs.

The hardware photographs show a board labeled **Audio Amplifier Project-v2.1**. Its component placement and some reference labels differ from the saved KiCad design. These are separate project records; the photos should be used to identify the assembled revision.

## Calculations

For a sinusoid delivering 2 W into 4 Ω:

$$V_{L,\mathrm{rms}}=\sqrt{P_LR_L}=\sqrt{2\times4}=2.83\ \mathrm{V}$$

$$V_{L,\mathrm{pk}}=4.00\ \mathrm{V},\qquad V_{L,\mathrm{pp}}=8.00\ \mathrm{V}$$

$$I_{L,\mathrm{rms}}=0.707\ \mathrm{A},\qquad I_{L,\mathrm{pk}}=1.00\ \mathrm{A}$$

The screenshots use `SINE(0 7.5m 1k)`: **7.5 mV peak, 15 mV peak-to-peak, 1 kHz**. At that input, the required differential gain is about 533.3 V/V. The generic bridge uses 267 kΩ feedback resistors and 1 kΩ input resistors, giving gains of +268 and −267, or 535 differential. Its ideal output is 4.0125 V peak.

| Generic bridge load | Ideal power at 4.0125 V peak |
| --- | ---: |
| 400 Ω | 20.1 mW |
| 4 Ω | 2.01 W |

The gain capacitors in the LM386 schematic set approximately 200 V/V per stage according to the [Texas Instruments LM386 datasheet](https://www.ti.com/lit/ds/symlink/lm386.pdf). With one input active, an ideal opposing pair therefore gives about 400 differential gain, 3.0 V peak, and 1.125 W into 4 Ω at the screenshot input amplitude, before device output limits. This differs from the generic op-amp calculation.

## Schematic, footprints, and placement

![KiCad schematic](docs/images/kicad-schematic.png)

The schematic includes input coupling, volume adjustment, LM386 gain and bypass capacitors, output coupling and RC networks, supply filtering, power switching, and an indicator LED.

| References | Selected value | Function |
| --- | --- | --- |
| U1–U3 | LM386 | Audio amplification |
| R1, R2 | 47 kΩ | Input reference |
| R5, R6 | 10 kΩ controls | Volume adjustment |
| R3, R4, R7 | 10 Ω | Output RC networks |
| R8 | 1 kΩ | LED current limiting |
| C1, C2 | 4.7 µF | Input coupling |
| C3 | 470 µF | Supply filtering |
| C7, C11, C15 | 470 µF | Output coupling |
| C5, C8, C12 | 10 µF | Gain setting |
| C4, C9, C13 | 10 µF | Bypass |
| C6, C10, C14 | 0.047 µF | Output RC networks |
| D1 | LED | Power indication |
| SW1 | Slide switch | Power switching |
| J1–J5 | Two-pin terminals | External connections |

Standard KiCad through-hole packages were used, including DIP-8 amplifier footprints, radial and disc capacitors, axial resistors, terminal blocks, an LED, and a switch. Placement groups the amplifier stages with their nearby components and puts external connections near the board edges.

![KiCad 3D component preview](docs/images/kicad-3d.png)

## Routing and verification

![Routed KiCad board](docs/images/kicad-layout.png)

The front and back copper layers complete the connections, with wider tracks for the supply and output paths. The project uses a back-layer ground fill and three through vias.

![Saved KiCad design-rule check screenshot](docs/images/kicad-drc.png)

The [fresh DRC report](docs/validation/DRC-report.txt) records the current check. Its scope is the project's configured rule settings, which retain five ignored check categories: missing courtyards, track endpoints not centered on vias, tuning-profile track geometry, footprint-filter mismatch, and footprint component-type mismatch.

To repeat the check from the repository root with KiCad 10:

```sh
kicad-cli pcb drc --schematic-parity --exit-code-violations \
  --output /tmp/lm386-drc.txt hardware/cmpe110_lab_amp_finished.kicad_pcb
```

## Simulation evidence

![Generic bridge with 400 ohm load](docs/images/generic-bridge-400ohm.png)

The 400 Ω generic-bridge plot shows a waveform close to ±4 V over 20 ms, consistent with the ideal gain calculation.

The [4 Ω generic-bridge screenshot](docs/images/generic-bridge-4ohm.png) uses a ±100 mV vertical window; the trace extends beyond that range, so it does not establish peak amplitude or prove clipping.

![LM386 schematic and displayed waveform](docs/images/lm386-simulation.png)

The combined screenshot displays an LM386 schematic and an approximately ±4 V waveform. The schematic window is titled `Draft2.asc` and the waveform `Draft1.raw`; the displayed trace is interpreted separately from the LM386 model calculation.

## Assembly and bench demonstration

![Powered amplifier and speaker on the lab bench](docs/images/bench-test.jpg)

The assembled v2.1 PCB includes the amplifier ICs, rotary volume controls, capacitors, resistors, terminal blocks, switch, and mounting hardware. The bench setup connects the board to an audio source and speaker. The illuminated indicator documents the powered setup. The photographs show the assembled hardware and bench connections.

## Open the project

1. Install KiCad 10 and its standard footprint libraries.
2. Open [`hardware/cmpe110_lab_amp_finished.kicad_pro`](hardware/cmpe110_lab_amp_finished.kicad_pro).
3. Open the schematic editor to review the circuit or the PCB editor to inspect placement and routing.

The repository keeps the editable KiCad project, selected evidence images, the DRC result, this project description, and [`resume.md`](resume.md). The academic submission report is maintained separately.

## References

- Jahan Ghofraniha, *CMPE 110 Lab Project: LM386 Audio Amplifier*, course project handout.
- Texas Instruments, [*LM386 Low Voltage Audio Power Amplifier*, SNAS545D](https://www.ti.com/lit/ds/symlink/lm386.pdf), revised August 2023.

Screenshots and hardware photographs are from the team’s supplied project files.

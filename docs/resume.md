# Yixu Liu — LM386 Audio Amplifier PCB

**Course:** CMPE 110

**Teammate:** Zachary Tsai

**Tools:** KiCad 10, LTspice, through-hole PCB assembly, LaTeX, technical documentation

## Detailed STAR bullets

- **Situation:** The project required an LM386 audio amplifier with a 2 W per channel target into 4 Ω speakers. **Task:** Translate that requirement into electrical design targets. **Action:** Applied sinusoidal load-power equations to determine required RMS voltage, peak voltage, peak-to-peak voltage, and load current. **Result:** Established targets of 2.83 V RMS, 4.00 V peak, 8.00 V peak-to-peak, and 0.707 A RMS to guide the gain and output-stage analysis.

- **Situation:** The simulation source used a small input signal, and gain calculations depended on its amplitude convention. **Task:** Relate the input correctly to the required speaker output. **Action:** Interpreted `SINE(0 7.5m 1k)` as 7.5 mV peak and 15 mV peak-to-peak at 1 kHz, then calculated the required differential gain. **Result:** Identified a 533.3 V/V gain requirement and documented the distinction between peak and peak-to-peak input specifications.

- **Situation:** A bridge arrangement was needed to increase the differential voltage across the load. **Task:** Evaluate a generic op-amp bridge as a design reference. **Action:** Used 1 kΩ input resistors and 267 kΩ feedback resistors, analyzed the +268 and −267 amplifier gains, and compared 400 Ω and 4 Ω loading. **Result:** Obtained an ideal differential gain of 535 and a 4.0125 V peak output, corresponding to 20.1 mW into 400 Ω or 2.01 W into 4 Ω under the ideal assumptions.

- **Situation:** The generic op-amp result and the LM386 component choices used different gain-setting methods. **Task:** Explain what the real device configuration predicts. **Action:** Related the 10 µF pin-1-to-pin-8 capacitors to the LM386’s nominal gain of 200, then evaluated an opposing pair with one input active. **Result:** Documented the ideal 400 differential gain, 3.0 V peak output, and 1.125 W into 4 Ω at 7.5 mV peak input, separating these estimates from the generic bridge and the photographed bench setup.

- **Situation:** The team needed an editable circuit record before PCB implementation. **Task:** Capture the amplifier and supporting networks in KiCad. **Action:** Worked on a schematic containing three LM386 stages, two input level controls, coupling and bypass capacitors, output RC networks, supply filtering, a power switch, an indicator LED, and terminal connections. **Result:** Produced a complete circuit record with 33 component footprints and identifiable input, output, supply, and ground connections.

- **Situation:** Schematic symbols needed physical packages for PCB assembly. **Task:** Assign through-hole footprints and organize the components. **Action:** Used standard KiCad library packages for DIP-8 amplifiers, capacitors, resistors, connectors, the LED, and the switch; grouped each amplifier with its supporting components and reviewed the package arrangement in the 3D preview. **Result:** Created a component placement on a 115 mm × 74 mm board with external connections near its edges.

- **Situation:** The placed components needed complete electrical connections within the board outline. **Task:** Route the two-layer PCB. **Action:** Contributed to front- and back-layer routing using 0.30 mm signal tracks, 0.50 mm output and ground tracks, 0.60 mm switched-supply tracks, and a back-layer ground fill. **Result:** Completed a saved board containing 193 track segments and three vias, with zero unconnected items in the configured KiCad design-rule check.

- **Situation:** The routed PCB needed a documented consistency check. **Task:** Verify the board against the project’s KiCad rules and schematic. **Action:** Reviewed the DRC screenshot and the fresh KiCad 10.0.7 DRC report, including the scope of the five ignored check categories. **Result:** Recorded 0 violations, 0 unconnected items, and 0 schematic parity issues under the configured settings, with a repeatable command included in the project documentation.

- **Situation:** The amplifier design needed to be implemented as physical hardware. **Task:** Help assemble the board and prepare it for bench testing with the project teammate. **Action:** Participated in through-hole PCB assembly and soldering, then connected the populated v2.1 hardware to an audio source and speaker for bench testing. **Result:** Documented the populated PCB, connected speaker, test leads, and illuminated power indicator in project photographs.

- **Situation:** The project generated design files, simulation screenshots, hardware photographs, and technical results. **Task:** Present the engineering process clearly for course submission and a project portfolio. **Action:** Organized the evidence by schematic capture, footprint assignment, placement, routing, assembly, and testing; prepared the report in LaTeX and Word; and curated the essential KiCad files, images, validation record, and explanations for GitHub. **Result:** Created a readable project record that distinguishes design targets, calculated values, displayed simulation traces, and the photographed hardware test setup.

## Concise resume version

- Collaborated on an LM386 audio-amplifier PCB from schematic capture through footprint assignment, component placement, two-layer routing, through-hole assembly, and speaker bench testing.
- Implemented a 115 mm × 74 mm KiCad board with 33 footprints, 193 track segments, three vias, and a back-layer ground fill; documented 0 DRC violations and 0 unconnected items under the project’s configured rules.
- Analyzed a 2 W into 4 Ω design target, compared generic bridge and LM386 gain predictions, and documented the assembled PCB and powered speaker test setup.

These bullets describe contributions to a team project completed with Zachary Tsai. Numerical power values describe design calculations; the hardware evidence consists of the assembled board and powered bench setup photographs.

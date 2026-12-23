# Modular Feedback Processor

A Eurorack delay module with its feedback path opened up. Patch any effect into the loop, and every repeat passes through it again. The audio path is all analog.

This was my ECE 145 final project at the University of Illinois Urbana-Champaign, by Jet Trommer.

**Full report:** [finalReport.pdf](finalReport.pdf). It covers the circuit design, simulations, PCB layout, assembly, and debugging. There is also a [plugdata demo](https://youtu.be/MKyxqZMKcls) of the concept.

## How It Works

1. **Input:** A summing amplifier scales and biases the Eurorack signal to suit the delay chip, and mixes in the feedback.
2. **Delay:** A V3205 bucket brigade delay holds the audio. A CD4046 VCO clocks it from about 10 to 100 kHz, which sets the delay time.
3. **Clean up:** An LF398 sample-and-hold reads the delay output once per clock cycle to reduce clock noise without heavy filtering.
4. **Feedback:** The delayed signal goes out to your effect and back in. A switch includes or bypasses the effect, an LM13700 VCA sets the feedback amount, and clipping diodes keep the loop from running away.
5. **Mix:** Two voltage-controlled linked mixers, also built on the LM13700, set the dry/wet balance of the effect and of the final output.

<p align="center">
  <img src="./images/mfpSignalPath.jpg" alt="Signal Path" width="700">
</p>
<p align="center"><em>Signal flow through the delay and feedback path</em></p>

## Schematics

**Full schematics:** [finalSchematicV1.pdf](modularFeedbackProcessor\finalSchematicV1.pdf). I used a hierarchical schematic design, separating the design of the main circuit from the voltage-controlled linked mixers.

<p align="center">
  <img src="./images/mfpSchematic1.png" alt="Schematic Page 1" width="700">
</p>
<p align="center"><em>Main schematic</em></p>

<p align="center">
  <img src="./images/mfpSchematic2.png" alt="Schematic Page 2" width="700">
</p>
<p align="center"><em>Linked mixer schematic</em></p>

## Status

I assembled and debugged one V1 board, and it works, with some clock noise remaining. If you want to build one:

- The Gerbers in `fab/` are the original order, with the drain and source of Q1 swapped. The PCB file has this fixed.
- The latest sample-and-hold changes, including swapped LF398 pins 7 and 8, are only in the schematic. The PCB still needs updating.
- The board does not follow Eurorack mechanical dimensions, and there is no front panel.

<p align="center">
  <img src="./images/mfpPCB.jpg" alt="First PCB" width="600">
</p>
<p align="center"><em>Assembled and debugged V1 board</em></p>

## Repository Layout

Everything below is in `modularFeedbackProcessor/`.

| Path | Contents |
| --- | --- |
| `modularFeedbackProcessor.kicad_pro` | KiCad project (open this one) |
| `Mixer.kicad_sch` | Linked mixer schematic, used twice in the main schematic |
| `finalSchematicV1.pdf` | Early schematic PDF, from before the LF398 was added |
| `bom/` | Bill of materials (CSV and interactive HTML) |
| `fab/` | Gerber and drill files |

## Credits

- **Moritz Klein's [bucket brigade delay](https://www.youtube.com/watch?v=4LjP5Y1yxXs)**, designed with Erica Synths, for the clock and the reconstruction sampling method.
- **Electric Druid's [LM13700 VCA tutorial](https://electricdruid.net/design-a-eurorack-vintage-vca-with-the-lm13700/)** for the starting point of the VCAs.
- **Karl of [Karltron](https://karltron.com/)** for suggesting the feedback clipping diodes and output protection resistors.
- **My dad** for the development power supply.
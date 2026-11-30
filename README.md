# Face-Touch Warning Pendant

![Face-touch warning pendant: printed case with the infrared sensor, coin cell and vibration motor](images/cover.jpg)

A small pendant worn on a cord that buzzes when your hand comes up in front of it, so you notice before you touch your face. An infrared proximity sensor looks forward from the pendant; when it sees a hand, it switches a coin vibration motor through a single PNP transistor. There is no microcontroller and nothing to program, and one CR2032 coin cell runs it through a slide switch.

Remix of [PULSE](https://github.com/nasa-jpl/Pulse) by Tom Cwik, Faith Oftadeh and Dan Kolenz (Jet Propulsion Laboratory, California Institute of Technology), updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Files of the original project that this guide mentions (CAD, pictures) are in `source/upstream/` of this repository; the print files are in `print-files/`.

### What you are building

A small pendant worn on a cord round the neck. An infrared proximity sensor looks forward from the pendant. When a hand comes up in front of it, a coin vibration motor buzzes, so you notice before you touch your face. There is no microcontroller and no firmware: the sensor output switches a PNP transistor, and the transistor switches the motor. One 3 V CR2032 coin cell powers everything through a slide switch.

The parts you need to buy are in the Bill of Material PDF. You also need a 3D printer (or a print service), a soldering iron, solder, side cutters and a heat gun or lighter for the heat-shrink.

This is a habit reminder, not a medical device. It has not been reviewed or approved by any regulator.

### 1. Get the sensor

The circuit is built around one specific board: the **Pololu 38 kHz IR Proximity Sensor, Fixed Gain, High Brightness (Pololu item 2578)**. Buy it from Pololu (https://www.pololu.com/product/2578) or a Pololu distributor. The case has rails cut for this board, so a different sensor will not fit. The low-brightness version (item 2579) also works, with a shorter range.

The board has four pins on a 0.1 inch row: **GND, VDD, OUT, ENABLE**. In this guide they are pins 1 to 4 in that order.

- VDD: Pololu rates the board for 3.3 V to 5 V. A fresh CR2032 gives about 3 V, a little below that range, so the range is shorter than Pololu's 60 cm figure. The original design runs it this way.
- OUT: high when nothing is detected, low while an object is in front of the sensor. The red LED on the board lights while OUT is low.
- ENABLE: high by default. Leave it unconnected.

### 2. Print the case

Pick one pair of files:

| Files | Use |
|---|---|
| Top Cover, PULSE - FDM.stl + Bottom Cover, PULSE - FDM.stl | Filament printers (PLA) |
| Top Case, PULSE - SLA.stl + Bottom Case, PULSE - SLA.stl | Resin printers |

The bottom part is about 32 x 52 x 9 mm and the top about 32 x 47 x 9 mm. Our suggestion for PLA: 0.2 mm layers or finer, 3 walls, 20 % infill. Print in **black**: a light-coloured case reflects infrared light from the emitter straight back into the receiver, and the pendant then buzzes all the time.

### 3. Prepare the wires

Cut four pieces of 22 AWG stranded wire and strip 3 mm at each end:

| Wire | Length |
|---|---|
| W1 | 5 cm |
| W2 | 4 cm |
| W3 | 2 cm |
| W4 | 2 cm |

Slide a short piece of heat-shrink over each joint before you solder it, and shrink it afterwards. Every joint in this build gets heat-shrink.

### 4. Wire the circuit

The 2N3906 has three legs: emitter, base and collector. Check the pinout in the datasheet of the transistor you bought before soldering; with the flat face towards you most TO-92 2N3906 parts read E-B-C from left to right.

1. **Switch.** Solder W1 to the centre pin of the slide switch and W2 to one of the outer pins. Clip off the unused outer pin.
2. **Positive rail.** Solder the free end of W2 and one end of W3 together to the transistor's **emitter**. This three-way joint is the switched positive supply.
3. **Sensor power.** Solder the other end of W3 to sensor pin 2 (VDD).
4. **Sensor ground.** Solder W4 to sensor pin 1 (GND).
5. **Base resistor.** Solder one leg of the 1 kOhm resistor to the transistor's **base** and the other leg to sensor pin 3 (OUT). Keep the leads short and cover them with heat-shrink.
6. **Motor.** Solder the motor's **red** lead to the transistor's **collector**.
7. **Battery holder.** Solder the motor's **black** lead and the free end of W4 together to the **negative** terminal of the CR2032 holder. Solder the free end of W1 to the **positive** terminal.

Check the result against this list before you add the battery:

| From | To |
|---|---|
| Battery + | W1 -> switch centre pin |
| Switch outer pin | W2 -> transistor emitter |
| Transistor emitter | W3 -> sensor pin 2 (VDD) |
| Sensor pin 3 (OUT) | 1 kOhm -> transistor base |
| Transistor collector | motor red lead |
| Motor black lead | battery - |
| Sensor pin 1 (GND) | W4 -> battery - |
| Sensor pin 4 (ENABLE) | not connected |

How it works: while nothing is in front of the sensor, OUT sits near the supply voltage and the transistor is off. When a hand reflects the infrared light, OUT drops low, current flows out of the transistor base through the resistor, the transistor turns on and the motor runs.

### 5. Bench test

Before anything goes into the case, put a CR2032 in the holder and slide the switch on.

- The green LED on the sensor board lights (the emitter is on).
- Move your hand in front of the sensor: the red LED lights and the motor buzzes.
- Take your hand away: the motor stops.

If the motor runs all the time, see Troubleshooting below.

### 6. Assemble

1. Press the motor and the slide switch into their pockets in the bottom part.
2. Slide the sensor board into the rails in the bottom part, emitter and receiver facing the front of the pendant so the sensor has a clear view forward.
3. Fold the wires and tuck the electronics gently into the bottom part.
4. Only if your case is not black: paint the **flat bottom face** of the infrared emitter LED with a thin coat of dark paint (acrylic, enamel or nail polish), so that stray light cannot reach the receiver. Paint only the flat bottom, not the whole LED. A marker pen does not block enough light.
5. Fit the battery, switch on and test again with your hand.
6. Fit the top part.
7. Attach a cord or lanyard of your choice. A breakaway lanyard is the safer choice for anything worn round the neck.

### 7. Use and battery life

The sensor draws current all the time it is switched on (Pololu gives about 16 mA at 5 V for this board). Expect a CR2032 to last roughly one to two days of continuous use. Switch the pendant off when you take it off.

Keep coin cells and the finished pendant away from small children: a swallowed coin cell causes severe internal burns. Dispose of used cells at a battery collection point.

### 8. Troubleshooting

| Symptom | Check |
|---|---|
| Nothing happens, no green LED | Battery orientation, the switch position, W1/W2 joints, sensor pins 1 and 2. |
| Green LED on, red LED never lights | Range is short at 3 V: test with your hand 5 to 10 cm in front. Try a fresh cell. |
| Red LED lights but the motor does not run | Transistor orientation (emitter/base/collector), the resistor joint at the base, motor red lead on the collector. |
| Motor runs all the time | Light-coloured case reflecting infrared: paint the emitter's flat bottom face or reprint in black. Also check that the sensor has a clear view to the front and is not looking into the case wall. |
| Motor buzzes on and off near the edge of range | Normal: at the edge of its range the sensor output switches back and forth. |

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-face-touch-warning-pendant/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=face-touch-warning-pendant)
- [Bill of Material (PDF)](docs/Face-Touch%20Warning%20Pendant%20-%20remix%20of%20PULSE%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Face-Touch%20Warning%20Pendant%20-%20remix%20of%20PULSE%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the filament (FDM) top and bottom covers and the resin (SLA) top and bottom cases (STL), unchanged from the original.
- `source/upstream/` - the original PULSE repository at commit `fce01c46`: housing STL/STEP and reference models of the bought parts under `CAD/`, pictures under `Images/`, README and the Apache 2.0 `LICENSE`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, and the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Tom Cwik, Faith Oftadeh and Dan Kolenz (Jet Propulsion Laboratory, California Institute of Technology), PULSE - https://github.com/nasa-jpl/Pulse (commit `fce01c46`).

Based on PULSE by Tom Cwik, Faith Oftadeh and Dan Kolenz at the Jet Propulsion Laboratory, California Institute of Technology (https://github.com/nasa-jpl/Pulse), released under the Apache License 2.0. This guide is new text written for this remix; the print files are unchanged. The original authors are not affiliated with this remix and do not endorse it. The design comes without any warranty of fitness for a particular purpose, safety or efficacy.

Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) - see `LICENSE` (the upstream licence text, also kept at `source/upstream/LICENSE`). The original README's disclaimer applies: no warranty of fitness for a particular purpose, safety or efficacy. This is a habit reminder, not a medical device.

Changes in this repository: a new build guide and Bill of Material, and the print files collected in `print-files/`. The CAD files and pictures are unchanged.

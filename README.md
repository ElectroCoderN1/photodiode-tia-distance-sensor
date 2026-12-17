# Photodiode Transimpedance Amplifier and Reflective Distance Sensor

A photodiode transimpedance amplifier (TIA) built around an LM324 on a single 5 V supply, followed by a gain-of-11 stage. It works as a short-range reflective distance sensor. The output rises from a dark level of about 48 mV to about 2 V as a target moves from about 6 cm to 1 cm.

Built over winter break after my first semester of ECE at IIT Dharwad, to put op-amp theory into hardware. The repo includes the schematic, LTspice files, measured data, and an honest account of what went wrong along the way.

![Build photo](images/01_hero_shot.jpg)

Demo video: [Youtube](https://youtu.be/gnm5yq2rQoc?si=3zU4OXtObgaC0kFR)

## How it works

```
photodiode ──► TIA (Rf, Cf) ──► non-inverting amp (x11) ──► output (multimeter)
  current       current→voltage      gain = 1 + 10k/1k
```

- **Stage 1, TIA:** the photodiode current flows through Rf = 1.12 MΩ, so Vout1 = I_photo × Rf. Cf sits in parallel with Rf to keep the loop stable (explained below).
- **Stage 2:** a non-inverting amplifier with R3 = 10 kΩ and R4 = 1 kΩ, so the gain is 1 + 10k/1k = 11. I added it because the reflected signal was only about 100 mV at the output of the first stage.
- **Total transimpedance:** about 1.12 MΩ × 11 ≈ 12.3 MΩ. A 1.9 V output therefore corresponds to a photocurrent of roughly 150 nA (an idealised estimate that ignores offsets).
- **Supply:** single 5 V power bank, LM324 pin 4 to +5 V and pin 11 to 0 V. The photodiode cathode goes to the inverting input and the anode to 0 V, so the output goes positive with light.

![Schematic](schematic/schematic.png)

### Parts

| Part | Value / type |
|---|---|
| Op amp | LM324N (two of the four amplifiers used) |
| Photodiode | Infrared |
| Emitter | IR LED, driven at 16.9mA with 220ohm series resistance |
| Rf | 1.12 MΩ |
| Cf | 5 pF (2 × 10 pF in series) plus about 1-2 pF breadboard stray (see below) |
| Stage 2 | R3 = 10 kΩ, R4 = 1 kΩ (gain 11) |
| Supply | 5 V, power bank |
| Measurement | Handheld multimeter (HTC DM-85T) on the output |

## Results

Full data and test conditions are in [`data/`](data/README.md).

![Output vs distance](data/plots/distance_vs_output_linear.png)


- **Dark level:** about 48 mV (47.2-48 mV across readings with no target in range).
- **Detection onset:** roughly 5.5-6 cm, where the output first rises above the dark level.
- **Usable range:** the output rises at every step from about 6 cm in to about 0.7 cm.
- **Peak:** about 2.1-2.4 V at 0.7 cm. Below about 0.7 cm the response turns over (it falls again), so one voltage can mean two distances.
- **Shape:** between about 1.5 and 4 cm the dark-subtracted output follows roughly V ∝ d^-1.8 (a power-law fit to Test 1 gave an exponent of about 1.8, R² about 0.97). Outside that window the response is steeper, which fits the side-by-side LED and photodiode geometry (see [`data/README.md`](data/README.md)).
- **Repeatability:** Test 1 and Test 2 agree within a few percent between 1.5 and 3 cm and differ by roughly 15-35% between 4 and 5.5 cm. These are hand-positioned measurements, and Test 2 used a deliberately tilted target.

## Simulation (LTspice)

Files are in [`simulation/`](simulation/):

- `tia_initial.asc`: first version, with no Cf, which shows strong peaking in the AC sweep.
- `tia_final.asc`: final circuit (Rf = 1.12 MΩ, Cf = 7 pF, gain stage ×11), tuned with a step-response test.

How I tuned Cf: I fed a 0 to 100 nA current pulse (1 ns edges, 1 ms period, 50% duty) into the photodiode model and increased Cf until the output showed no ringing or overshoot on either edge. That gave **7 pF** in the simulation. On the breadboard I built 5 pF (2 × 10 pF in series) and estimated the stray capacitance at about 1-2 pF with a multimeter in capacitance mode, for about 6-7 pF in total. Readings were similar afterwards.

**Limits of the simulation.** It uses a generic op-amp model, not the real LM324 (LTspice does not include one), and a simple photodiode model (current source, diode, 70 pF and 100 MΩ). It does not reproduce the real dark offset, the output swing limit, or absolute noise. I used it for stability and the choice of Cf, not for absolute numbers.

## What went wrong, and what I learned

1. **Supplies wired the wrong way round.** My first hardware build read about -0.78 V in the dark and barely changed with light. I had put the op amp's positive supply at circuit ground, which puts the input at the positive rail, outside the LM324's input range. LTspice had not warned me, because the ideal op-amp model has no input-range limit. Fix: ground at the bottom rail (0 V), 5 V on pin 4.
2. **Peaking without Cf.** The first AC sweep showed a peak of about 17 dB near 140-150 kHz. The photodiode capacitance interacts with Rf and the op amp's bandwidth, and Cf fixes it. This is the standard TIA stability problem, and seeing it in a plot made it concrete.
3. **Too little signal.** Reflected light is weak, so the output was only about 100 mV at first. I added the ×11 stage. Keeping the first stage's gain high matters, because a later stage amplifies noise as much as signal.
4. **Wall adapter versus power bank.** On a wall adapter, the dark reading was higher than on a power bank (arounf 130 mV), and touching the input or output pulled it back to about 49 mV. That points to supply noise or pickup (switching-supply ripple or interference rectified by the op-amp). Which is consistant with the AC voltage accross the output, measured with my multimeter about 1 V AC. I tried adding decoupling capacitors, but that did not fix it. Therefore, all tests here were taken on a power bank. Using which made the output constant at about 48mV without any changes in voltage when i touch the input or output terminals. Also the input side showed 0 V AC on my multimeter.

## Limitations

- **No oscilloscope.** I have not measured bandwidth, step response or noise on the bench. Bandwidth is calculated: 1 / (2π × Rf × Cf) is about 20 kHz for 7 pF (about 6 kHz for the 23.5 pF I used earlier).
- **Ambient light is not rejected.** The sensor reads a DC level, so room light and sunlight add to the signal.
- **Hand-positioned targets.** Distance and angle were set by hand against a ruler, so run-to-run scatter is real.
- **Target reflectivity** changes the readings, so the data is not a general calibration.
- **Op-amp choice.** The LM324 has bipolar inputs (tens of nA of bias current), which limits how high Rf can go before offset dominates, and its output cannot swing above about 3.5 V on a 5 V supply.

## Next steps

- Swap the LM324 for a CMOS-input op amp (for example MCP6002 or TLC272) and compare dark offset and readings at the same distances.
- Modulate the LED (about 1 kHz) and AC-couple the receiver to reject ambient light, then build a lock-in stage.
- Measure step response, bandwidth and noise once I have oscilloscope access.

## Repository layout

```
.
├── README.md
├── data/               measured readings (CSV), plots, and test conditions
├── simulation/         LTspice files (.asc)
├── schematic/          schematic image
└── images/             build photos
```

## Reproduce the simulation

1. Install [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html).
2. Open `simulation/tia_final.asc`.
3. Keep one analysis directive active at a time (`.tran`, `.ac` or `.dc`); the others are commented out.
4. Edit Rf, Cf or the pulse amplitude and re-run.

## Author

Gaurav, ECE, IIT Dharwad. [LinkedIn](https://www.linkedin.com/in/gaurav-kadam-91471041a/?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_contact_details%3BXye%2FknSWRuWF70iUoQ4r6w%3D%3D)

## License

MIT. See [LICENSE](LICENSE).

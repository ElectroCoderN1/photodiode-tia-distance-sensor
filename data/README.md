# Data: output voltage vs distance

Measured output of the photodiode TIA + ×11 stage as a reflecting target moves toward the sensor. Three tests were run with slightly different setups. Each test is its own CSV, and the differences are listed below so the files are not mixed up.

## Files

```
data/
├── README.md                      (this file)
├── dark_vs_illuminated
├── source_intensity_vs_output_voltage.csv
├── output_voltage_vs_distance_test1.csv
├── output_voltage_vs_distance_test2.csv
└── plots/
    ├── distance_vs_output_linear.png
    ├── distance_vs_output_loglog.png
    └── output_voltage_vs_led_current.png
```

### CSV format

output_voltage_vs_distance CSVs use the same three columns:

| Column | Meaning |
|---|---|
| `distance_cm` | Distance from the sensor to the target, in cm (ascending order) |
| `output_mV` | Raw multimeter reading of the final output, in mV |
| `output_minus_dark_mV` | `output_mV` minus that test's dark level (see below) |

Plain numbers only, with units in the column names. Fixed settings (Rf, gain, dark level) are in the table below and are not stored in the CSVs.

## Test conditions

| | Test 1 | Test 2 |
|---|---|---|
| File | `output_voltage_vs_distance_test1.csv` | `output_voltage_vs_distance_test2.csv` |
| Date | 14/12/2026 | 14/12/2026 |
| Target (material, colour, size) | (painted metal, black, 14 cm * 6.5 cm) | (painted metal, black, 14 cm * 6.5 cm) |
| Target orientation | perpendicular | Rotated at each distance to get the maximum reading, by hand |
| How distance was set | ruler | ruler |
| Emitter and LED current | IR LED 16.9 mA | IR LED 16.9 mA |
| Photodiode | part number not recorded | same |
| Rf | 1.12 MΩ | 1.12 MΩ |
| Cf | 23.5 pF (2 × 47 pF in series) | 23.5 pF (2 × 47 pF in series) |
| Stage 2 gain | ×11 (10 kΩ / 1 kΩ) | ×11 |
| Supply | power bank | power bank |
| Ambient light | LED tube light | LED tube light |
| Dark level ("infinity" reading) | 48.0 mV | 47.8 mV |
| Notes | | Deliberately tilted for max signal; operator-dependent |

Write "not recorded" for anything you don't remember. Leave no cell blank.

**Cf note:** Cf was later changed to 5 pF (2 × 10 pF in series) plus about 1-2 pF of breadboard stray capacitance, after tuning in LTspice. Quick spot checks afterwards gave similar readings, but the tests above were not repeated. Cf sets bandwidth and stability, not the DC gain, so DC readings should not depend on it as long as the circuit is stable.

## Dark level and dark subtraction

The dark level is the output reading with no target in range (labelled "infinity" in the original sheet). It comes from op-amp offset and bias current multiplied by the total gain, plus photodiode dark current. It was about 48 mV in each test, and readings with the target far away (7-10 cm) stayed within about ±0.5 mV of it.

`output_minus_dark_mV` is `output_mV` minus that test's own dark level. Values at or below zero (for example -0.4 mV at 6.5 cm) mean the signal is not distinguishable from the noise floor.

## Summary of results (raw output, mV)

| Distance (cm) | Test 1 | Test 2 |
|---|---|---|
| 6 | 60.5 | 47.4 |
| 5.5 | 111.5 | 70.7 |
| 5 | 158.9 | 125.4 |
| 4 | 308.9 | 269.4 |
| 3 | 595 | 583.5 |
| 2 | 1145 | 1087 |
| 1.5 | 1632 | 1580 |
| 1 | 1902 | 2226 |
| 0.7 | 2121 | 2407 |
| 0.5 | 1922 | 2053 |

- **Onset:** the output starts to rise above the dark level at about 5.5-6 cm.
- **Peak and turnover:** both tests peak at 0.7 cm and fall at 0.5 cm, so below about 0.7 cm one voltage can correspond to two distances.
- **Output limit:** the highest reading is about 2.4 V, below the roughly 3.5 V an LM324 can reach on a 5 V supply, so no clipping is visible in these data.
- **Agreement between tests:** Test 1 and Test 2 agree within a few percent from 1.5 to 3 cm. They differ by roughly 15-35% between 4 and 5.5 cm and by about 17% at 1 cm. Test 2 used a deliberately tilted target and everything was positioned by hand, so this is a rough indication of scatter, not a formal repeatability figure.

## Log-log plot and power-law fit

On a log-log plot the response is not a single straight line. Fitting V − V_dark = a·d^(-n) to Test 1 over different ranges gave:

| Range | Exponent n |
|---|---|
| 1.5-3 cm | about 1.5 |
| 2-4 cm | about 2.1 |
| 1.5-4 cm | about 1.8 (R² about 0.97) |
| 3-5.5 cm | about 3.5 |

Reading the plot:

- **Middle (about 1.5-4 cm):** roughly an inverse-power law, consistent with the 1/d² behaviour expected from a reflected point source.
- **Close range (below about 1 cm):** the curve flattens and turns over. With the emitter and photodiode side by side, the reflected spot moves outside the photodiode's field of view as the target gets very close.
- **Far range (above about 4 cm):** the response steepens because the overlap between the emitter's beam and the photodiode's view shrinks. Close to 6 cm the signal is only a few mV above the dark level, so noise also dominates.
- Points at or below zero after dark subtraction cannot be shown on a log axis and are left out of the log-log plot.

I therefore state a usable window (about 1.5-4 cm for a power-law description) instead of one formula for the whole range. For a calibration, use a lookup table or interpolation.

## Method

1. Power the circuit and let the multimeter settle, then record the dark reading with no target in range.
2. Place the target at each distance (ruler along the sensor axis) and record the output once the reading is steady.
3. Repeat for the other tests with the setup changes listed in the table.
4. Export each sheet tab as CSV and compute `output_minus_dark_mV` against that test's dark level.

## Known limitations

- Single readings per distance, with no repeats or error bars.
- Distance and angle were set by hand.
- The multimeter autoranges between mV and V, so readings above about 1 V carry fewer significant digits.
- The photodiode responds to ambient light as well as the emitter. The measurements were not made with ambient light rejection.
- Results depend on target reflectivity and the emitter current, so the data is not a general calibration.

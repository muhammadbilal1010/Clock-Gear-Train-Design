# Design Calculations — Clock Gear Train

**Author:** Muhammad Bilal (FA23-BCE-061)

## 1. Problem

Design a gear train for an analogue clock:

- Motor speed: 1 rev/min
- Motor → minute hand reduction: 1 : 60 (minute hand: 1 rev per 60 min)
- Minute hand → hour hand reduction: 1 : 12 (hour hand: 1 rev per 12 h)
- Constraints: at most 10 gears; every gear between 20 and 200 teeth.

For a meshing pair, the speed ratio is the inverse tooth ratio:

$$\frac{N_{driven}}{N_{driver}} = \frac{T_{driver}}{T_{driven}}$$

For a compound train, the overall ratio is the product of the stage ratios.

## 2. Train 1 — Motor to minute hand (1 : 60)

The motor gear is fixed at 20 teeth. Splitting 1 : 60 into two stages of roughly
√60 ≈ 7.75 each gives intermediate stages of about 1 : 8 and 8 : 60.

### Stage 1 (G1 → G2)

Scaling 1 : 8 by the 20-tooth motor gear:

$$20 : 160 = 1/8 \quad\Rightarrow\quad G1 = 20T,\; G2 = 160T$$

### Stage 2 (G3 → G4)

G3 is compounded (keyed) to the same shaft as G2, so it turns at G2's speed.
Scaling 8 : 60 by 3 keeps every gear at 20 teeth or more:

$$24 : 180 = 2/15 \quad\Rightarrow\quad G3 = 24T,\; G4 = 180T$$

### Combined

$$(20/160) \times (24/180) = (1/8) \times (2/15) = 1/60$$

Minute hand speed = 1 RPM × 1/60 = 1/60 RPM → period = **60 minutes**. ✓

## 3. Train 2 — Minute hand to hour hand (1 : 12)

Scaling 1 : 12 by 8 gives 8 : 96. With √12 ≈ 3.464, the intermediate gear sits at
8 × 3.464 ≈ 27.7 ≈ 28 teeth, splitting the train into 8 : 28 : 96.

### Stage 3 (G5 → G6)

G5 is compounded to the minute-hand shaft. Scaling 8 : 28 by 3 for the
20-tooth minimum:

$$24 : 84 = 2/7 \quad\Rightarrow\quad G5 = 24T,\; G6 = 84T$$

### Stage 4 (G7 → G8)

G7 is keyed to the same shaft as G6:

$$28 : 96 = 7/24 \quad\Rightarrow\quad G7 = 28T,\; G8 = 96T$$

### Combined

$$(24/84) \times (28/96) = (2/7) \times (7/24) = 2/24 = 1/12$$

Hour hand speed = 1/60 RPM × 1/12 = 1/720 RPM → period = **720 min = 12 hours**. ✓

## 4. Overall verification

| Quantity | Value |
|---|---|
| Motor → minute | 1 : 60 |
| Minute → hour | 1 : 12 |
| Motor → hour | 1 : 720 |
| Minute hand period | 60 min |
| Hour hand period | 720 min = 12 h |
| Gears used | 8 (limit 10) |
| Smallest gear | 20T — G1 (minimum 20) |
| Largest gear | 180T — G4 (maximum 200) |

All ratios are exact, so there is no cumulative timing error from the gear train.

## 5. Notes on physical sizing

The ratio design fixes tooth counts only. Once a module *m* is chosen for a
meshing pair, pitch diameter = *m* × *T* and centre distance = *m*(T₁ + T₂)/2.
Pairs on compound shafts (G2/G3, G6/G7) and the coaxial minute/hour outputs
(G4/G5 driving onward, G8) must be laid out so the minute and hour hands end
up coaxial in a physical clock — the diagram in the report shows the train
unfolded for clarity.

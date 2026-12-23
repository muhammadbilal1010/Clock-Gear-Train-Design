# Clock Gear Train Design

**Author:** Muhammad Bilal (FA23-BCE-061)

An engineering design of the compound gear train for an analogue clock: a motor running at **1 revolution per minute** is reduced to a minute hand that turns once per hour and an hour hand that turns once every twelve hours, using just **8 gears**.

![Complete clock gear train](images/clock-gear-train.png)

*Blue gears: motor → minute hand (1 : 60). Orange gears: minute hand → hour hand (1 : 12). Dashed lines mark compound shafts — two gears keyed together so they rotate at the same speed.*

## Design requirements

| Requirement | Value |
|---|---|
| Motor speed | 1 rev/min |
| Motor → minute hand reduction | 1 : 60 |
| Minute hand → hour hand reduction | 1 : 12 |
| Minute hand period | 60 minutes |
| Hour hand period | 12 hours |
| Maximum number of gears | 10 |
| Teeth per gear | 20 – 200 |

A single gear pair cannot give 1 : 60 within the tooth limits (a 20-tooth driver would need a 1,200-tooth driven gear), so each reduction is split into **two compound stages**. Splitting a reduction *R* into two roughly equal stages (each ≈ √R) keeps the largest gear as small as possible.

## How it works

```text
Motor (1 RPM)
  └─ G1 20T ──► G2 160T ┐ compound shaft
                G3 24T ──► G4 180T = MINUTE HAND (1 rev / 60 min)
                           G5 24T ──► G6 84T ┐ compound shaft
                                      G7 28T ──► G8 96T = HOUR HAND (1 rev / 12 h)
```

### Train 1 — Motor to minute hand (1 : 60)

√60 ≈ 7.75, so the reduction is split into stages of about 1 : 8 and 8 : 60.

| Stage | Pair | Ratio |
|---|---|---|
| 1 | G1 = 20T (motor) → G2 = 160T | 20 : 160 = 1/8 |
| 2 | G3 = 24T (compound with G2) → G4 = 180T (minute hand) | 24 : 180 = 2/15 |

The raw second stage 8 : 60 is scaled ×3 to 24 : 180 so every gear has at least 20 teeth.

$$(20/160) \times (24/180) = (1/8) \times (2/15) = 1/60$$

### Train 2 — Minute hand to hour hand (1 : 12)

Scaling 1 : 12 by 8 gives 8 : 96, and √12 ≈ 3.464 puts the intermediate at 8 × 3.464 ≈ 28 teeth, splitting it into 8 : 28 : 96.

| Stage | Pair | Ratio |
|---|---|---|
| 3 | G5 = 24T (compound with minute shaft) → G6 = 84T | 24 : 84 = 2/7 |
| 4 | G7 = 28T (compound with G6) → G8 = 96T (hour hand) | 28 : 96 = 7/24 |

The raw first stage 8 : 28 is scaled ×3 to 24 : 84 for the 20-tooth minimum.

$$(24/84) \times (28/96) = (2/7) \times (7/24) = 1/12$$

## Gear specification

| Gear | Teeth | Role | Shaft |
|---|---:|---|---|
| G1 | 20 | Motor gear (driver) | Motor |
| G2 | 160 | Reduction stage 1 (driven) | Compound with G3 |
| G3 | 24 | Stage 2 driver | Compound with G2 |
| G4 | 180 | Minute hand output | Minute hand, compound with G5 |
| G5 | 24 | Stage 3 driver | Minute hand shaft |
| G6 | 84 | Stage 3 driven | Compound with G7 |
| G7 | 28 | Stage 4 driver | Compound with G6 |
| G8 | 96 | Hour hand output | Hour hand |

## Verification

| Check | Required | Achieved |
|---|---|---|
| Motor → minute reduction | 1 : 60 | (20/160)(24/180) = **1/60** ✓ |
| Minute → hour reduction | 1 : 12 | (24/84)(28/96) = **1/12** ✓ |
| Motor → hour reduction | 1 : 720 | 1/60 × 1/12 = **1/720** ✓ |
| Minute hand period | 60 min | 1 ÷ (1/60) = **60 min** ✓ |
| Hour hand period | 12 h | 720 min = **12 h** ✓ |
| Number of gears | ≤ 10 | **8** ✓ |
| Minimum teeth | ≥ 20 | **20** (G1) ✓ |
| Maximum teeth | ≤ 200 | **180** (G4) ✓ |

Output speeds: minute hand 1/60 RPM, hour hand 1/720 RPM. Both ratios are exact fractions, so the clock keeps perfect time ratio-wise — there is no rounding error in the train.

## Design considerations

- **Balanced stage ratios** (≈√R per stage) minimise the diameter of the largest gear for a given total reduction.
- **Minimum 20 teeth** on every gear avoids the undercutting and weak tooth roots that very small pinions suffer; intermediate ratios were scaled up (×3) to respect this without changing the ratio.
- **Compound shafts** (G2+G3, G4+G5, G6+G7) let two reductions share one shaft, which is how 1 : 720 is reached with only 8 gears.
- Tooth counts are the design output; module, pitch diameters and centre distances depend on the chosen module (centre distance = module × (T₁+T₂)/2 for each meshing pair) and are not fixed by the ratio design — see [design calculations](docs/design-calculations.md).

## Repository contents

- [`report/Clock-Gear-Train-Design.pdf`](report/Clock-Gear-Train-Design.pdf) — full design report
- [`docs/design-calculations.md`](docs/design-calculations.md) — stage-by-stage calculations and verification
- [`images/`](images/) — gear train diagram

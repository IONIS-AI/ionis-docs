---
description: >-
  IONIS model validation results: the first out-of-sample test (3Y0K), point tests,
  and historical in-sample comparisons with VOACAP.
---

# Validation Reports

Automated test results from IONIS model evaluations.

## Current Status: IONIS V22-gamma + PhysicsOverrideLayer (Phase 4.0)

!!! info "V22-gamma Production"
    V22-gamma extends V20 with solar depression features and a deterministic
    PhysicsOverrideLayer for high-band night closure.

    | Metric | V22-gamma | V20 Baseline |
    |--------|-----------|--------------|
    | Pearson (random-split fit) | +0.459 | **+0.4879** |
    | RMSE (random-split fit) | **0.835σ** | 0.862σ |
    | KI7MT operator tests | **17/17** | 16/17 |
    | TST-900 band x time | **9/11** | — |
    | Parameters | **205,621** | 203,573 |

    Checkpoint: `ionis_v22_gamma.safetensors` (805 KB)
    PhysicsOverrideLayer: deterministic clamp for freq >= 21 MHz night paths.

## Out-of-sample test: 3Y0K Bouvet Island (March 2026)

The first test on data from after training, in a region with no training data: the 3Y0K
DXpedition to Bouvet Island (JD04, 1–14 March 2026). The data is published on
[SourceForge](https://sourceforge.net/projects/ionis-ai/files/dxpeditions/)
(`3y0k-bouvet-island-2026.sqlite`, SHA-256 `926b424c0d59f9d6…`), and recomputing V22-gamma's
predictions from it with `ionis-validate` reproduces the stored predictions.

| Source | Paths | V22-gamma Pearson | RMSE vs predicting the mean | VOACAP Pearson |
|--------|-------|-------------------|-----------------------------|----------------|
| RBN (source family V22-gamma was trained on) | 548 | −0.05 | 9.8 dB vs 8.5 dB | −0.10 |
| PSK Reporter (never used in training) | 6,416 | −0.18 | 12.7 dB vs 7.4 dB | +0.15 |

V22-gamma showed no skill on either source. The RBN sample is small, so treat it as indicative.
The PSK Reporter test changes source and paths together, so it can't isolate either. VOACAP is
compared by correlation only, because its SNR assumes its own transmit power and antennas.

## Mode-Aware Validation

IONIS predicts signal-to-noise ratio (SNR) — a physical quantity. The operational
question **"Can I work this path right now, on my mode?"** is answered by applying
mode-specific thresholds to that prediction:

Historical recall figures, measured on decoded spots and completed QSOs (which IONIS was partly
trained on), so they can't show whether the model knows when a band is closed:

| Mode Family | Threshold | Recall | Interpretation |
|-------------|-----------|--------|----------------|
| WSPR | -28 dB | ~97% | Model sees nearly all beacon paths |
| FT8/FT4 | -20 dB | 93.29% | Digital modes decode deep in the noise |
| CW | -10 dB | 93.77% | Most CW-viable paths detected |
| RTTY | -5 dB | 99.37% | Contest anchoring taught RTTY ceiling |
| SSB | +5 dB | **98.40%** | Contest anchoring taught voice ceiling |

Curriculum: WSPR provided the floor (-28 dB) and contest logs the ceiling (+10 dB).

### VOACAP Comparison Context

[VOACAP](https://www.voacap.com/) ([ITS/NTIA](https://www.its.bldrdoc.gov/)) was designed for **SSB voice circuits** using 1960s-era ionosonde
coefficients. It has no concept of digital mode decode thresholds.

- **SSB is the only direct comparison** — both models target voice-viable paths
- **For digital modes (FT8, FT4, WSPR) and CW/RTTY**, IONIS provides predictions where no comparable reference model exists
- When FT8 operators use VOACAP and find "closed" paths that are wide open at -20 dB, that's not a VOACAP failure — it was never designed for that world

## [PSK Reporter](https://pskreporter.info) Acid Test (2026-02-10)

!!! note "84.14% recall on independent PSK Reporter spots (V20) — decodes only"
    Validated against 100K spots from 16.5M PSK Reporter observations.
    Real solar conditions (SFI=140, Kp=1.6). Data the model has never seen.

    Every spot is a decode, so recall only measures how often the model calls a
    heard path open; with no closed paths in the test, it can't show whether the
    model tells open from closed. A stricter test of V22-gamma, predicted against
    observed SNR on 8.37M PSK Reporter paths, found essentially no correlation
    (+0.021). PSK Reporter wasn't a training source, so that test changes source
    and paths together; the 3Y0K RBN test below is the same-source check. See [what independent data shows](../physics-vs-ml.md#what-independent-data-shows).

    | Test | Recall | Notes |
    |------|--------|-------|
    | IONIS vs VOACAP (training domain) | 96.38% | Contest paths |
    | **PSK Reporter (independent)** | **84.14%** | Acid test |

    **By Mode:**

    | Mode | Recall | Spots |
    |------|--------|-------|
    | FT8 | 83.61% | 91,682 |
    | WSPR | 100% | 4,729 |
    | FT4 | 82.30% | 2,729 |
    | CW | 59.33% | 804 |

    **By Band:**

    | Band | Recall | Notes |
    |------|--------|-------|
    | 15m-10m | 94-96% | F2 mastery |
    | 20m-17m | 81-89% | Solid |
    | 160m-80m | 45-69% | NVIS gap |

    Recall fell 3 points with real SFI (140 vs 150 default): the model responds to its SFI
    input. That alone doesn't show it learned the physics.

## IONIS vs VOACAP (2026-02-11)

!!! note "IONIS 96.38% vs VOACAP 75.82% — 1M Contest QSOs (in-sample for IONIS)"
    Comparison on 1,000,000 contest QSO paths, which are part of IONIS's training data.
    Recall on completed QSOs; the result tables were later lost.

    | Model | Overall Recall | vs VOACAP |
    |-------|----------------|-----------|
    | **IONIS** | **96.38%** | **+20.56 pp** |
    | VOACAP | 75.82% | — |

    See [IONIS vs VOACAP](step_i_voacap_comparison.md) for
    full results by mode, band, and methodology.

## Prediction Quality (2026-02-09)

!!! note "IONIS V13 r=+0.3675 vs VOACAP r=+0.0218 (in-sample for IONIS)"
    100K signatures drawn from IONIS's training data, per-band Pearson correlation.
    In-sample for IONIS; the VOACAP results were later lost. VOACAP anti-correlated on
    low bands (160/80/60/40/30m).

    See [Prediction Quality](step_k_quality_test.md) for full band-by-band results.

## Link Budget Battery (2026-02-11)

!!! success "24 Profiles Tested — Full Discrimination Curve Mapped"
    Validated V20 model predictions across 24 station profiles from
    WSPR baseline (0 dB) to EME (+70.8 dB) against 3 ground truth sources.

    **Discrimination Curve (RBN, 56.7M paths):**

    | Profile | Advantage | Recall | Tier |
    |---------|-----------|--------|------|
    | wspr | +0.0 dB | 15.61% | baseline |
    | qrp_portable | +11.0 dB | 91.86% | **GOLDILOCKS** |
    | home_station | +31.0 dB | 100.00% | saturated |
    | contest_cw | +53.0 dB | 100.00% | saturated |

    Station profiles provide the "gearbox" for operational predictions. Recall here is on
    decoded spots, so it doesn't show whether the model predicts closed paths.

    See [Link Budget Battery](v20_link_budget_battery.md) for
    full 24-profile results, per-band analysis, and solar breakdowns.

## Curriculum Learning

The training data was assembled in this order:

1. **WSPR (floor)**: 10.8B observations at -28 dB — "what barely possible looks like"
2. **RBN DXpedition (rare)**: 91K from 152 DXCC — "unusual paths exist"
3. **Contest (ceiling)**: 6.34M proven QSOs at +10 dB — "strong signals exist"



## Test Suite

!!! note "V22-gamma: KI7MT 18/18, TST-900 9/11 (29 tests)"
    The V22-gamma test suite validates operator-grounded physics and band x time
    discrimination. Replaces the V20 62-test battery with focused physics gates.

| Group | Tests | Purpose |
|-------|-------|---------|
| KI7MT Operator Tests | 18 | Operator-grounded paths from 49K QSOs + 5.7M contest signatures |
| TST-900 Band x Time | 11 | Band discrimination across day/night/twilight periods |

The KI7MT tests include 4 gates: raw model (16/17), PhysicsOverrideLayer (17/17),
zero regressions, and acid test verification.

## Documentation

- [Link Budget Battery](v20_link_budget_battery.md) — 24-profile station discrimination test
- [IONIS vs VOACAP](step_i_voacap_comparison.md) — 1M path comparison (historical, in-sample)
- [Prediction Quality](step_k_quality_test.md) — 100K path Pearson correlation comparison (historical, in-sample)
- [Test Specification](test_specification.md) — TST-100 through TST-800 test suite

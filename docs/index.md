---
template: home.html
description: >-
  IONIS predicts HF propagation using physics-constrained neural networks trained
  on signatures built from 10.2 billion real amateur radio observations. Open source, self-hosted, and every
  result reproducible from the published data and code.
---

# IONIS Sovereign AI Lab

> *"The logs have been speaking for decades, but nobody is listening."*

Every day, millions of radio contacts are logged — WSPR beacons, RBN spots, contest
QSOs, PSK Reporter decodes. They contain the ground truth of HF propagation: what
actually worked, when, and under what conditions. Until now, that data sat in archives,
unused for prediction.

---

## What is IONIS?

**IONIS** (Ionospheric Neural Inference System) is a machine learning engine that
predicts HF radio propagation using real-world observations instead of theoretical models.

IONIS answers one question: **"Can I work this path right now, on my mode?"**

One model predicts the signal level. A mode-aware threshold layer converts that into
operational verdicts for six mode families — from WSPR at -28 dB to SSB at +5 dB. One
forward pass, six answers.

## Learning From What Was Actually Heard

Physics-based models such as [VOACAP](https://www.voacap.com/) represent decades of ionospheric research
and remain valuable references. IONIS takes a different route: it learns from what the amateur radio
networks actually recorded, and holds the result to ionospheric physics.

- **Mode-aware**: one prediction gives verdicts for WSPR, FT8, CW, RTTY and SSB, each against its own decode threshold
- **Observed, not assumed**: trained on propagation signatures built from 10.2 billion real observations
- **Held to physics**: deterministic rules close paths the ionosphere cannot support
- **Checkable**: the data, the weights and the code are published, and the results reproduce from them

## The IONIS Approach

IONIS is built on four pillars:

1. **Massive observational data**: 10.2 billion observations from five sources (WSPR, RBN, PSK Reporter, contest logs and DXpeditions), summarised into 175 million propagation signatures
2. **Neural network with physics constraints**: The model can't violate known ionospheric physics
3. **Mode-aware prediction**: One SNR prediction yields six operational verdicts (WSPR, FT8, CW, RTTY, SSB)
4. **Open validation**: the model is scored against data it never trained on, and the results are published, including where it falls short. On independent [PSK Reporter](https://pskreporter.info) data, V22-gamma's SNR predictions are not yet correlated with what was observed; see [what independent data shows](model/physics-vs-ml.md#what-independent-data-shows)

The model predicts signal-to-noise ratio — a physical quantity that is mode-agnostic.
The threshold layer applies mode-specific decode limits to determine operational
viability. The physics doesn't change by mode; only the minimum signal required to use
it does.

## Current Status

**IONIS V22-gamma + PhysicsOverrideLayer** is the production model. Trained on 20M WSPR + 4.55M DXpedition (50x) + 6.34M Contest signatures (~31M rows), with a deterministic post-inference clamp for high-band night closure. It correctly predicts:

- Higher solar flux (SFI) improves propagation (monotonic)
- Geomagnetic storms (Kp) degrade propagation (monotonic)
- Path geometry, time of day, seasonal effects, and solar depression angle
- High-band closure at night (PhysicsOverrideLayer)

| Metric | Value |
|--------|-------|
| **Pearson correlation** | +0.459 |
| **RMSE** | 0.835σ (~5.6 dB) |
| **KI7MT operator tests** | 17/17 PASS |
| **TST-900 band x time** | 9/11 |
| **Parameters** | 205,621 |

V22-gamma passes all 17 operator-grounded tests and 9 of 11 band × time tests. Its known limits are documented on the [model card](https://huggingface.co/ionis-ai/ionis-v22-gamma) and worked on in the open: it predicts typical behaviour rather than a specific day, its day/night response is weak on the bands no physics rule covers, and paths with little training data are guesses (the [browser demo](https://huggingface.co/spaces/ionis-ai/path-prediction) flags them).

## Data Sources

| Source | Volume | Mode Coverage | Purpose |
|--------|--------|---------------|---------|
| **WSPR** | 10.94B spots | WSPR (-28 dB) | Signal floor, continuous baseline |
| **RBN** | 2.26B spots | CW, RTTY | Machine-decoded SNR, DXpedition coverage |
| **Contest Logs** | 234M QSOs | SSB, CW, RTTY, Digi | Ground truth — proof the band was open |
| **PSK Reporter** | 514M+ spots (~26M/day, live) | FT8, FT4, WSPR | Real-time validation and future training |
| **Solar Indices** | 77K rows | — | SFI, Kp, SSN conditions (2000-2026) |

## Infrastructure

Self-hosted, no cloud dependencies:

| Host | Role |
|------|------|
| **Threadripper 9975WX** | Control node — ClickHouse, CUDA, Go pipelines |
| **Mac Studio M3 Ultra** | Sage node — PyTorch training |
| **EPYC 7302P** | Forge node — backup/replica |

## Documentation

- [Model](model/index.md) — IonisGate architecture, training methodology, validation results
- [Testing](testing/index.md) — Install, run, and report — beta testing for operators
- [Pipeline Apps](tools/index.md) — WSPR, solar, contest, RBN, PSK Reporter ingesters
- [DevOps](devops/index.md) — Hardware, pipeline runbook, operations
- [About](about/ethos.md) — Ethos, credits, data privacy

## Open Source

All code, data pipelines, and documentation are open source. The goal is a reproducible, verifiable propagation prediction system that anyone can run.

*Built by KI7MT. No cloud. No vendor lock-in. Just physics and data.*

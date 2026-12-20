---
description: >-
  The plan for the next IONIS model (V28): learning whether a path is open, not just how strong it is
  when heard, built on suggestions from the HamSCI community, with an evaluation designed so the results
  can be trusted.
---

# The Next Model: V28

**Status:** plan settled and reviewed (December 2026); the training pipeline is being proven now.

!!! note "Why V28, not V23"
    Model versions V23 to V27 were tried in February 2026 and rejected; each is documented, with its root
    cause. The next model takes the next number, so it is never confused with the old V23.

## Where V22-gamma stands

V22-gamma, the current model, fits the data it was trained on, but it does not carry over to paths it
hasn't seen. Its own day-to-night swing is only 1–2 dB; the day and night behaviour comes from
physics rules added on top. On the first genuinely out-of-sample test, the 3Y0K Bouvet Island DXpedition
(March 2026), it showed no skill. The published figures have been corrected to say so
(see the [Validation Overview](validation/index.md)).

The cause is in the training data. Each signature is the median SNR of spots that were *decoded*, so the
model learned "how strong is a signal when it's heard", never "is the path open". A band that is closed
simply leaves no rows.

## What the community taught us

After we shared IONIS on the HamSCI group and the amateur radio forums, people who know this data far
better than we do pointed us at the problems and the fixes. V28 is built on what they said.

| Contributor | Point | Where it goes in V28 |
|---|---|---|
| **Phil, VK7JJ** | The model's day/night response is nearly flat, even on well-covered paths | The central problem V28 exists to solve |
| **David L.** | Model "heard or not" and "how strong" separately (a hurdle model), with effects for each transmitter and receiver; narrow time buckets; drop idle receivers; check influential points and residuals | The core of the V28 model |
| **Rob Robinett, AI6VN** | WsprDaemon records when receivers were actually listening, and their noise, cycle by cycle (CC BY 4.0) | Proof that a missing spot was a real "not heard", not a receiver that wasn't on |
| **Gwyn Griffiths, G3ZIL** | WsprDaemon's calibrated noise measurements; noise differs 2.5–8 dB between sites; frequency spread stops WSPR decoding signals that are there | Receiver noise in the model; spread handled as its own failure |
| **Pierre Fogal, VE3KTB** | Signals visible but undecodable at 80°N | Spread excluded from the first fit, modelled later |
| **M0AGP** | JTDX and WSJT-X report SNR differently | Each decoder's threshold estimated, not assumed |
| **Steve, AD0AE** | Show predicted against observed, honestly | The evaluation below |

## The approach

### 1. Learn "open or not" from proven absences

A missing spot can mean the path was closed, but also that nobody was listening, the transmitter was off,
the signal was too weak for that receiver's noise, or too spread to decode. V28 counts a missing spot as
"not heard" only when:

- the **receiver was provably listening** (WsprDaemon's per-cycle records, with health checks), and
- the **transmitter was provably on the air** (heard by a nearby station at the same time, or on a proven
  schedule), and
- the decode **could not simply have been lost** on its way into the archive. There is a known gap: WSPR
  spots in the first ten minutes of each hour are depleted from October 2023 to May 2025. Those cycles are
  marked *unknown*, never "not heard".

### 2. Predict path loss, and let each station be itself

V28 predicts **path loss**, the ionosphere's part. Transmit power, each station's antenna and site,
and the receiver's noise are separate terms. Where WsprDaemon measures the noise, the decode threshold is
known for every cycle. A transmitter's power can vary by 14 dB or more and antennas are unrecorded, so
station effects are estimated, and tested on stations the model has never seen.

### 3. Prove the method on simulated data first

Before any real fit, the model must recover known answers from simulated data built to be hard: sparse
coverage, near-threshold paths, correlated stations. A plain statistical version comes first; a neural
network is used only if it does better.

### 4. An evaluation designed to be trusted

- **A held-out year.** Training ends on 15 November 2025. The year after it is never trained on during
  design.
- **A sealed test.** Everything from 1 June 2026, including the VK9XY Christmas Island DXpedition and CQ WW CW
  2026, is sealed: scored once, at the end, after the rule for what counts as a win has been written down.
- **Hard splits.** Paths held out in both directions; whole regions held out; transmitters *and* receivers the
  model has never seen; buffers in time and distance so neighbouring data can't leak across.
- **Real baselines.** Climatology (the usual signal for that path, band, time and solar flux) and persistence
  (yesterday on the same path), not just "the average". To be published, V28 must beat climatology.
- **VOACAP, fairly.** Its own reliability figure as its probability of "open", its standard sunspot input, and
  comparisons only where they're like for like.
- **Honest uncertainty.** Spots aren't independent, so confidence intervals come from resampling whole
  weather episodes and stations, not individual spots.
- **Scores by regime.** Distance, band, day/night/terminator, season, solar flux, geomagnetic activity
  including storm recovery, latitude zone, sporadic-E season, the equatorial anomaly, land and sea.

### 5. A pipeline that can't lose its results

Every run starts from one command and one configuration. It records exactly which code, data and software
it used, saves every prediction, checks its own figures twice, and copies itself to backed-up storage. Before
it's trusted with V28, it has to reproduce V22-gamma.

!!! success "First result: the pipeline reproduces V22-gamma (9 December 2026)"
    V22-gamma's training recipe, re-run through the new pipeline from the published signatures v1.0, five
    times with different random seeds, on the same Mac Studio M3 Ultra:

    | | Five seeds | V22-gamma, as recorded |
    |---|---|---|
    | Pearson correlation (fit, on a random split of the training data) | +0.473 ± 0.019 | +0.459 |
    | Square root of the Huber loss (published as V22-gamma's "RMSE") | 0.831 ± 0.012 | 0.835 |
    | **True RMSE** | **1.41σ** | never reported |
    | RMSE of simply predicting the average | 1.59σ | |

    V22-gamma's recorded figures fall inside the seed-to-seed spread, so the recipe reproduces. The run took
    79 minutes for all five seeds; the original took 4 h 16 min for one, because its data loader handed rows to
    the GPU one at a time.

    Two things it taught us. The figure published as V22-gamma's "RMSE" was the square root of the Huber
    loss; its true RMSE is about 1.41σ, only about 12 % better than predicting the average, even on data it
    was trained on. And the same recipe varies by about ±0.02 in correlation from the random seed alone, so
    V28's comparisons use several seeds.

## Milestones

| | Milestone | Passes when |
|---|---|---|
| M0 | The test harness | Splits, baselines and the sealed set are fixed |
| M0b | The pipeline | It reproduces V22-gamma from a configuration alone |
| M1 | Geometry check | The odd midday dip in earlier tests is explained by distance and skip, or isn't |
| M2 | Listening and completeness | Archive gaps measured; receivers and transmitters qualified, with measured error rates |
| M3 | The model, on a subset | It recovers simulated answers, then shows a physically correct day/night cycle on real data without the physics rules |
| M4 | New inputs, one at a time | Each kept only if it helps on held-out data |
| M4b | Signatures v2 | Published, with the held-out data as its own split; v1.0 unchanged |
| M5 | Train, evaluate, publish | Beats climatology and V22-gamma on the sealed test, by the rule written in advance; or we publish the negative |

## What V28 will and won't claim

V28 is a **hindcast**: it predicts propagation given the day's *observed* solar and geomagnetic
conditions. That's the right first step, and it's what an operator's "what's open given today's
conditions" needs. True nowcasting (only data available at that moment) and forecasting (days ahead) are
later stages, evaluated on their own.

## Credits

Spot and noise data from WsprDaemon (https://wsprdaemon.org), CC BY 4.0.

The RMS and FFT noise measurements are described in G. Griffiths, R. Robinett and G. Elmore, "Estimating LF-HF
Band Noise While Acquiring WSPR Spots", *QEX*, September/October 2020.

Our thanks to everyone above, and to the HamSCI community for taking this seriously enough
to tell us what was wrong.

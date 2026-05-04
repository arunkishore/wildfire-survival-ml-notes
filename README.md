# Wildfire Survival ML — Competition Notes & Methodology

> **Status:** At competition close, this work ranked **#9 on the public leaderboard** for the [WiDS Global Datathon 2026](https://www.kaggle.com/competitions/WiDSWorldWide_GlobalDathon26/leaderboard) wildfire survival prediction challenge. Final standings may change after private leaderboard evaluation; detailed methodology notes will be published after official results are announced.

## Why this exists

I'm building [**Tenax AI**](https://tenaxai.com) — applied ML for wildfire risk analysis. The WiDS 2026 challenge closely mirrors one class of problems we care about: estimating how quickly wildfire activity may affect communities or infrastructure given limited early-stage observations.

I've been participating in this competition because:

- **It keeps our methods honest.** Public leaderboards force a clean evaluation discipline that internal benchmarks often lack.
- **It exposes us to the frontier.** Top participants push techniques we wouldn't otherwise see in production literature.
- **It's a forcing function for rigor.** Tiny labeled datasets (N≈220 here, similar to many real-world risk problems) reward careful methodology over algorithmic complexity.

## What the problem is (high level)

The WiDS 2026 challenge asks competitors to predict, for each wildfire event, the probability that the fire reaches an evacuation-zone centroid within multiple time horizons (12h, 24h, 48h, 72h). The evaluation metric combines:

- **C-index** — does the model's risk ranking match the true time-to-event ordering?
- **Weighted Brier Score** — are the probability estimates well-calibrated at each horizon?
- **Right-censoring** — handled via IPCW (inverse probability of censoring weights)

This is a survival analysis problem with strict early-warning constraints — the same shape as many real-world catastrophe modeling tasks.

## Why it's hard

- **Tiny dataset.** ~221 training events. Most modern ML techniques overfit before they help.
- **Heterogeneous fire behavior.** Spread rates depend on terrain, fuel, weather, and ignition geometry — none of which are perfectly captured by the available features.
- **Censored observations.** Many fires don't reach a community within the observation window — naive labeling produces severe bias.
- **Asymmetric error costs.** The metric heavily weights well-calibrated probabilities at intermediate horizons (24h, 48h), which is exactly the regime where most operational decisions are made.

## What I'm exploring

A few directions I've found productive (without going into specifics that affect ongoing competition strategy):

- Gradient boosted survival analysis (GBSA) as a backbone, with cross-validated bagging
- IPCW-weighted gradient boosting for horizon-specific calibration
- Honest evaluation under GroupKFold to detect identity-leakage in features
- Negative-results discipline: documenting what doesn't work, on tiny datasets especially

A more detailed methodology writeup — including reproducible baseline code, a survey of techniques that didn't work, and lessons from working with small survival datasets — will be released here after WiDS announces final standings.

## Why this matters for Tenax AI

Wildfire risk is fundamentally an early-warning problem. The difference between a 24h and 48h prediction shapes evacuation decisions, resource allocation, and insurance pricing. Methods robust enough to be useful at N≈221 with right-censored data are the same kinds of methods needed for real-world problems where labeled outcomes are rare and the cost of miscalibration is high.

Competing here keeps our work grounded in measurable rigor — and the techniques and negative results we encounter feed directly back into how we build at Tenax AI.

## Repository status

This is a placeholder. The full methodology repo will go live after [WiDS](https://www.widsworldwide.org/) official final standings are public, with:

- A reproducible lightweight baseline notebook
- Documentation on metric decomposition, data structure observations, and external data exploration
- An honest negative-results catalog
- Lessons specific to ML on tiny survival datasets

## Contact

Building [Tenax AI](https://tenaxai.com).

---

*This work is independent and reflects personal participation in a public ML competition.*

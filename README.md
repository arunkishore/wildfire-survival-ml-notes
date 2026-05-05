# Wildfire Survival ML Notes

> **Status:** At competition close, this work ranked **#9 on the public leaderboard** for the [WiDS Global Datathon 2026](https://www.kaggle.com/competitions/WiDSWorldWide_GlobalDathon26/leaderboard) wildfire survival prediction challenge. Final standings may change after private leaderboard evaluation. I will publish fuller methodology notes after the official results are public.

## Why I worked on this

I'm building [**Tenax ai**](https://tenaxai.com), where we work on applied ML for wildfire risk analysis. The WiDS 2026 challenge was close enough to the problems I care about in the real world that I did not want to treat it as just another Kaggle competition.

The task was simple to describe and hard to solve: given limited early information about a wildfire, estimate the probability that it reaches a community over several time horizons. That is very close to the kind of question wildfire-risk teams, emergency planners, insurers, and infrastructure operators need to answer under uncertainty.

I participated because it forced me to test my modeling instincts in a public, measurable setting. In a startup, it is easy to convince yourself that an internal benchmark is good enough. A public leaderboard is less forgiving. It also gave me a compact sandbox for questions that come up constantly in wildfire risk work: how to reason with tiny datasets, how to evaluate time-to-event predictions, how to handle censored outcomes, and how to keep probability estimates calibrated when the stakes are operational rather than academic.

## The problem, in plain English

The competition is a survival prediction problem. For each wildfire event, models estimate whether the fire reaches an evacuation-zone centroid within multiple time windows: 12h, 24h, 48h, and 72h.

The score combines three ideas:

- **Ranking:** does the model order high-risk fires ahead of lower-risk fires?
- **Calibration:** when the model says a fire has a 70% chance of reaching a community by a given horizon, is that probability meaningful?
- **Censoring:** how do we score events where the outcome is only partially observed?

That combination matters in real deployment. A wildfire model is not useful only because it ranks threats correctly. It also has to express uncertainty well enough to support decisions about alerts, resource allocation, portfolio exposure, and response timing.

## What made it hard

The dataset was small: roughly a few hundred labeled training events. That changes the modeling game completely. On a dataset this small, it is easy to make a model more complicated and less useful at the same time.

A few challenges stood out:

- **Small-data overfitting.** Many standard ML upgrades looked promising locally but failed to generalize.
- **Censored labels.** Some events do not cleanly say "hit" or "did not hit" within the observation window, so naive classification framing can be misleading.
- **Geospatial structure.** Fire identity, distance, terrain, and context interact in ways that are easy to leak into validation if folds are not designed carefully.
- **Metric tension.** Good ranking and good probability calibration are related, but not identical. Improving one can hurt the other.
- **Operational time horizons.** Intermediate horizons matter a lot. In the real world, the difference between a 24h and 48h forecast can change what action is possible.

## What I explored

I am intentionally not publishing the final competition strategy yet, but these are the broad areas I worked through:

- Gradient boosted survival models as a time-to-event backbone
- IPCW-weighted objectives for censored data
- Horizon-specific calibration models
- Grouped validation to detect identity leakage
- Geospatial and incident-context feature experiments
- External wildfire data matching at a high level
- Post-processing for monotonic time-horizon probabilities
- A long negative-results log of methods that looked reasonable but did not help

The negative results were as useful as the positive ones. I spent a lot of time trying ideas that are normally attractive -- more model families, more external features, more blending, more calibration layers -- and repeatedly found that they became liabilities when the sample size was this small. That was frustrating, but useful. It forced the work back toward measurement, validation, and problem structure.

## Early learnings

These are the lessons I am comfortable sharing before final standings are public:

1. **Metric design changes the modeling problem.** A hybrid survival metric is not the same as optimizing a generic classifier. Ranking, calibration, and censoring each pull the model in different directions.

2. **Validation discipline matters more than model variety on tiny datasets.** With only a few hundred examples, careless cross-validation can make almost any feature look useful.

3. **Negative results are part of the asset.** I spent a meaningful amount of time ruling out approaches that seemed plausible: broader ensembles, naive calibration, some external feature families, and several forms of model diversity. Documenting those failures made the final search more focused.

4. **Probability calibration is an operational problem, not just a scoring trick.** In wildfire risk, a calibrated 24h probability is valuable because decisions have deadlines. A better score is useful only if it corresponds to better timing and confidence.

5. **External data is not automatically signal.** Fire perimeters, weather, terrain, and incident metadata are all tempting additions. The hard part is separating useful context from features that simply memorize identity or add noise.

6. **Small structured datasets reward humility.** The most important signal was not always in the fanciest model. Often it came from understanding what the data structure and evaluation metric were really asking for.

## Why this matters for Tenax ai

At Tenax ai, the practical problem is not just "predict wildfire risk." It is to turn incomplete, noisy, and time-sensitive signals into decisions that people can trust. That means the modeling work has to stay close to the operational question: what can someone do with this forecast, and how much confidence should they place in it?

Competitions like this are useful because they compress that challenge into a measurable benchmark. They force discipline: no hand-waving, no vague accuracy claims, no untested assumptions. Either the model ranks and calibrates well under the metric, or it does not.

The work here feeds back into how I think about wildfire risk products: survival modeling, uncertainty, calibration, small-data validation, and the gap between a technically good model and a decision-ready one.

## What is not included yet

This repository is currently a public placeholder and progress note. It does **not** include:

- Final submission files
- Test-row predictions
- Row-level analysis
- Private leaderboard strategy
- Full submission history
- Competition-sensitive post-processing details

I will add a reproducible baseline and a more detailed methodology writeup after the official final standings are public.

## Planned follow-up

After results are final, I plan to add:

- A lightweight baseline notebook
- Notes on the competition metric and survival framing
- A sanitized negative-results catalog
- A short writeup on what I learned about tiny survival datasets
- Selected code that is useful for learning without exposing final competition-specific tactics

## Contact

I'm building [Tenax ai](https://tenaxai.com). If you work on wildfire risk, geospatial ML, insurance exposure, emergency response, or climate risk infrastructure, I would be glad to compare notes.

---

*This work is independent and reflects personal participation in a public ML competition.*

# Model-Registry-And-CICD

### Ship models like software: a registry with stages, automated tests for models, and a deployment pipeline with a way back.

![Chain P](https://img.shields.io/badge/Chain%20P-0284C7?style=for-the-badge) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge)](LICENSE-GPL) [![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue?style=for-the-badge)](LICENSE-AGPL)

[📖 Lesson Plan](docs/LESSON_PLAN.md) · [🎮 Interactive Tour](docs/interactive/index.html)

<!-- SCREENSHOT PLACEHOLDER: docs/screenshots/overview.png -->

> ⬜ **Scaffold pending.** Directory created to portfolio standard; full content (README, lesson plan, tour + quiz, skeleton code) still to be built. Part of **Chain P — MLOps & Applied ML**.

## Why This Was Built

Models get deployed by hand far more often than anyone admits — someone copies a pickle file to a server
and hopes. That's indefensible for something making real decisions, and it's the gap this project closes.

A registry gives every model a version and a stage (staging, production, archived), and CI/CD gives you
automated checks before promotion: does it beat the current model, does it meet latency requirements, does
it behave on known edge cases. Then promotion becomes a decision with evidence rather than a leap.

## Why This Matters (Industry Application)

MLOps engineering is one of the fastest-growing specializations, precisely because so many organizations
can build models and so few can operate them. Applying real software engineering discipline — versioning,
testing, staged rollout, rollback — to ML is exactly the value an MLOps hire brings.

## Topics Covered

| Area | What this project covers |
|------|--------------------------|
| Registry | Versioning models with stages and lineage |
| Model tests | Automated checks before promotion |
| Promotion | Staging → production with evidence, not vibes |
| CI/CD | Pipelines that retrain, validate, and deploy |
| Rollback | Reverting to the previous model quickly |
| Lineage | Tracing a prediction back to code, data, and run |

## How This Connects

Chain P (MLOps). Consumes **Experiment-Tracking**; deploys through **Serving-And-Rollback**; borrows CI practice from **Chain J**.

---
Dual licensed — [GPL v3](LICENSE-GPL) and [AGPL v3](LICENSE-AGPL).

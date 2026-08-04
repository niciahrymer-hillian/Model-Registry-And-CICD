# 📖 Lesson Plan — Model-Registry-And-CICD

> **Chain P — MLOps & Applied ML** | Ship models like software: a registry with stages, automated tests for models, and a deployment pipeline with a way back.

## What This Project Is

Treat models as versioned artifacts with a promotion pipeline: automated checks, staged rollout, and a rollback that works.

## Learning Objectives

By the end I can:

1. Register models with versions, stages, and lineage.
2. Write automated **model tests** that gate promotion.
3. Promote staging → production based on evidence, not intuition.
4. Build a CI/CD pipeline that retrains, validates, and deploys.
5. Roll back to a previous model version quickly.
6. Trace a prediction back to its code, data, and training run.

## Software You Will Use

- MLflow Model Registry.
- GitHub Actions.
- Docker.
- pytest for model tests.

## Build Order

1. Register a trained model and assign it a stage.
2. Write tests: performance floor, latency ceiling, known edge cases.
3. Wire a pipeline that runs the tests on every candidate.
4. Promote a model only when all checks pass.
5. Deploy the promoted version; verify lineage is traceable.
6. Practise a rollback and time how long it takes.

## Common Mistakes to Avoid

- Promoting on a single aggregate metric with no edge-case checks.
- No rollback plan, so a bad model stays live while you debug.
- Losing lineage, making it impossible to say what produced a prediction.
- Testing the model but never the serving code around it.
- Manual deployment steps that are skipped under pressure.

## Check Your Understanding

The quiz covers registry stages, what a model test should assert, and what makes rollback fast.

## Why This Matters (Industry Application)

MLOps engineering is one of the fastest-growing specializations, precisely because so many organizations
can build models and so few can operate them. Applying real software engineering discipline — versioning,
testing, staged rollout, rollback — to ML is exactly the value an MLOps hire brings.

## Reflection Questions

- What performance floor would you set, and what happens if a candidate is better on average but worse for one subgroup?
- How fast is your rollback, honestly, measured rather than assumed?

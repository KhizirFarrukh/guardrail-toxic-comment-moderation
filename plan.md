# Plan: Guardrail (Toxic Comment Moderation)

## Objective

**Given:** A comment.

**Produce:** probabilities for six toxicity labels and a routing decision.

## Success criteria

- The targets under Evaluation below are met, or the shortfall is explained.
- A working deliverable: a moderation queue demo with the three routing bands.
- Another person can reproduce the results from a clean clone.

## Phases

### Phase 0: Setup and data

- Create the environment and pin dependencies.
- Obtain the data from the sources in [info.md](info.md), read the licence terms and record versions.
- Note the known issues before modelling: Jigsaw Wikipedia talk-page comments, multi-label and heavily imbalanced. Content is offensive by nature.
- Fix the evaluation split and random seeds before training anything.

### Phase 1: Baseline

TF-IDF with one-vs-rest logistic regression.

### Phase 2: Fine-tune

A transformer with a multi-label head and class-weighted loss.

### Phase 3: Threshold per label

Optimise each threshold for its own precision target.

### Phase 4: Audit identity bias

Template sentences mentioning identity groups and subgroup AUC.

### Phase 5: Triage

Auto-allow, human review and auto-hide bands.

### Phase 6: Package and write up

- Build the deliverable: a moderation queue demo with the three routing bands.
- Add tests for data processing and evaluation code.
- Write up results, failure cases and limitations, and update the README with run instructions.

## Models to compare

TF-IDF logistic regression, DistilBERT, RoBERTa.

Start with the simplest option and keep each added piece of complexity only if it measurably helps.

## Evaluation

Mean column-wise ROC-AUC (target 0.98), per-label PR-AUC and subgroup false positive rates.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Neutral identity mentions flagged as toxic | Augment with neutral examples and re-measure |
| Committing offensive text to the repository | Keep data out of git and use mild examples in docs |

## Tools

Python, transformers, scikit-learn, FastAPI, Streamlit

## Progress

- [ ] Phase 0: Setup and data
- [ ] Phase 1: Baseline
- [ ] Phase 2: Fine-tune
- [ ] Phase 3: Threshold per label
- [ ] Phase 4: Audit identity bias
- [ ] Phase 5: Triage
- [ ] Phase 6: Package and write up

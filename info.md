# Toxic Comment Moderation

**Project name:** Guardrail
**Category:** Multi-label NLP
**Difficulty:** Intermediate

## Overview

Multi-label tagging of toxicity, threats, insults and identity hate. Includes per-label threshold tuning, bias measurement across identity terms, and a human-review escalation queue.

## Motivation

Moderation teams cannot read everything; a good model triages comments while keeping people in charge of the hard calls.

## Problem definition

- **Input:** A comment
- **Output:** probabilities for six toxicity labels and a routing decision

## Data

Jigsaw Wikipedia talk-page comments, multi-label and heavily imbalanced. Content is offensive by nature.

- <https://www.kaggle.com/competitions/jigsaw-toxic-comment-classification-challenge/data>

## Approach

- **Baseline:** TF-IDF with one-vs-rest logistic regression.
- **Fine-tune:** A transformer with a multi-label head and class-weighted loss.
- **Threshold per label:** Optimise each threshold for its own precision target.
- **Audit identity bias:** Template sentences mentioning identity groups and subgroup AUC.
- **Triage:** Auto-allow, human review and auto-hide bands.

**Models compared:** TF-IDF logistic regression, DistilBERT, RoBERTa.

## How success is measured

Mean column-wise ROC-AUC (target 0.98), per-label PR-AUC and subgroup false positive rates.

## Challenges

- Neutral identity mentions flagged as toxic.
- Committing offensive text to the repository.

## Deliverable

A moderation queue demo with the three routing bands.

## Technology

Python, transformers, scikit-learn, FastAPI, Streamlit

## Possible extensions

- Robustness to deliberate misspellings.

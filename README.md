# Guardrail: Toxic Comment Moderation

Multi-label tagging of toxicity, threats, insults and identity hate. Includes per-label threshold tuning, bias measurement across identity terms, and a human-review escalation queue.

> **Status: planning.** This repository currently holds the project documentation. There is no code and there are no results yet.

## What it does

Moderation teams cannot read everything; a good model triages comments while keeping people in charge of the hard calls.

| | |
|---|---|
| **Input** | A comment |
| **Output** | probabilities for six toxicity labels and a routing decision |
| **Category** | Multi-label NLP |
| **Difficulty** | Intermediate |

## Planned work

1. **Baseline**
2. **Fine-tune**
3. **Threshold per label**
4. **Audit identity bias**
5. **Triage**

The end product: a moderation queue demo with the three routing bands.

## Data

Jigsaw Wikipedia talk-page comments, multi-label and heavily imbalanced. Content is offensive by nature.

- <https://www.kaggle.com/competitions/jigsaw-toxic-comment-classification-challenge/data>

Data is not stored in this repository. Download it into `data/` (git-ignored) and follow each source's licence and terms.

## Getting started

```bash
git clone <this-repository-url>
cd guardrail-toxic-comment-moderation
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

Run instructions will be added as the code is written.

**Planned stack:** Python, transformers, scikit-learn, FastAPI, Streamlit

## Planned layout

```text
data/        raw and processed data (not committed)
notebooks/   exploration
src/         pipeline, training and evaluation code
tests/       unit tests
reports/     figures and written results
```

## Documentation

- [plan.md](plan.md): how the work will be done
- [info.md](info.md): full project description

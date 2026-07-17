# Causally-Consistent Counterfactual Recourse for Diabetes Risk

Explainable AI course project. Counterfactual explanation tools like DiCE tell someone what
would need to change for a model's prediction to flip -- but they change features independently,
and can recommend combinations that are not jointly realistic (e.g. "increase insulin resistance
while blood glucose drops," which does not happen together physiologically). This project
measures how often that happens and compares three ways to fix it.

**[Read the full report](./project_report.docx)** for method details, cited causal graph,
and limitations. This README is a summary.

## Results

Evaluated on 25 test-set patients predicted high-risk, using a random forest classifier trained
on the Pima Indians Diabetes dataset.

| Method | Patient coverage | Causal consistency | Mean normalized distance |
|---|---|---|---|
| Baseline DiCE (unconstrained) | 100% | 86% | 4.23 |
| Filtered DiCE | 100%* | 100% (by selection) | 3.94 |
| Structural (ours) | 60% | 100% (by construction) | 1.14 |

\*Sample-dependent, not guaranteed. Structural's consistency is mathematically guaranteed by
construction, not just observed -- see the report for why.

Headline finding: 14% of baseline DiCE's counterfactuals are causally inconsistent, most often
by suggesting Insulin and Glucose move in opposite directions when the underlying (literature-
grounded) relationship says they should move together. Filtering removes this at no coverage
cost in this sample; a structural method that only varies the actual root cause (BMI) and
derives the rest guarantees consistency by construction, but fails to find a recommendation for
40% of patients because it only has one lever to work with. Neither method is a strict win --
the report treats this as a real trade-off, not a solved problem.

## Repo contents

- `counterfactual_recourse_week1.ipynb` -- the full pipeline: data loading/cleaning, baseline
  classifier, all three counterfactual methods, the causal-consistency scorer, batch evaluation,
  and an interactive Gradio demo cell.
- `project_report.docx` -- full write-up: problem statement, related work, causal graph with
  citations, methods, results, and limitations.

## Running it

Open the notebook in Google Colab and run all cells top to bottom:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/fidashameer/xai-counterfactual-recourse/blob/main/counterfactual_recourse_week1.ipynb)

The last cell launches an interactive demo (via Gradio) that lets you pick a patient and see all
three methods' recommendations side by side. It prints a public `gradio.live` link when it
finishes running -- that link only stays active while the Colab cell is running.

## Known limitations

See the report for the full list. Briefly: the causal graph is a literature-grounded
simplification, not a validated causal model; the structural equations are simple linear
regressions with low explained variance; the dataset is small (768 rows) and widely used in
tutorials, so results demonstrate the method rather than clinical validity. This is a research
prototype and has not been validated for clinical use.

## Author

Fida M S

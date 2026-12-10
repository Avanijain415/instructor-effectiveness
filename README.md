# Instructor Effectiveness Modeling

Analysis of instructor effectiveness for an EdTech platform, using batch-level data on learner outcomes, engagement and feedback.

## What's inside
- `instructor_effectiveness.ipynb`: the complete analysis (EDA, effectiveness score, aggregation to instructor level, model, evaluation, interpretation)
- `instructor_effectiveness_dataset.csv`: the dataset (2,000 batches, 120 instructors, 25 courses)

## Approach
1. **Effectiveness score:** course-adjusted learning outcomes (score improvement 40%, completion 35%, quiz score 25%), averaged per instructor with shrinkage for small sample sizes, then split into Low / Medium / High tiers.
2. **Model:** logistic regression that predicts the tier from engagement and feedback features only, so the target isn't circular.
3. **Result:** macro F1 of about 0.74 (repeated 5-fold CV) vs 0.17 for a baseline. No Low/High mix-ups.

## How to run
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook instructor_effectiveness.ipynb
```
Keep the CSV in the same folder as the notebook.

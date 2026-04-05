# 05 — Validation & Metrics

## Purpose

Define **exactly how you'll know** if the hypothesis was right or wrong. This step closes the loop — without it, you're shipping features, not validating hypotheses.

## What It Does

- Takes all previous documents as input
- Defines specific metrics tied to the hypothesis success criteria
- Designs the validation experiment (A/B test, fake door, cohort analysis, etc.)
- Sets measurement timeframes and statistical thresholds
- Creates a decision framework: what do you do with the results?

## How to Use

1. Copy the prompt from `Guided-Validation-Metrics.md`
2. Paste all previous documents in the input sections
3. Engage in the guided Q&A
4. Receive a validation plan with metrics, experiment design, and decision criteria

## Output

A validation plan that tells you exactly what to measure, how to measure it, when to evaluate, and what to do with the results.

## Tips

- Define your metrics BEFORE you build — changing metrics after seeing results is cheating
- Keep the metric set small — 1 primary metric, 2-3 secondary, and 1-2 guardrail metrics
- Guardrail metrics are things that should NOT get worse (e.g., page load time, error rate)
- Be realistic about sample sizes — if you have 100 users, you can't run a statistically significant A/B test

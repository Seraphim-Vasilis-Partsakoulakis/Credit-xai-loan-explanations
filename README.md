# Credit-xai-loan-explanations
Exact Shapley PD explanations (pp), 7% manual-review routing, expected net value comparison (EUR), and payment scenario testing on two loan applications.

# Week 10 — Explain Two New Loan Files

Explainable AI walkthrough for two fictional loan applications (`N01`, `N02`) using the Lecture 10 four-row scoring rule (`utilization >= 60%` and `past late`), exact two-feature Shapley attributions, expected value analysis, and payment scenario testing.

## What's Inside
1. **Inputs, Predicted PD & Shapley Explanations (pp):** Computes utilization, model inputs, and predicted 12-month PD (`N01`: 8%, `N02`: 4%) against `D01` (2% PD) and four donors `D01–D04` (4.25% mean PD). Shows all four intermediate scores/means, both ordered increments, averaged Shapley contributions, and the add-up check (`0.0`).
2. **7% Routing Rule & Expected Value (EUR):** Routes `N01` to `manual_review` and `N02` to `standard` checks while comparing weighted repayment gain, weighted default loss, expected net (`N01`: €108.00 vs. `N02`: −€6.00), and break-even PD (`20.00%` vs. `3.75%`).
3. **N01 Payment Scenarios & Limitations:** Tests €0, €50, €100, €150, and €200 balance payments with fixed past late flag, credit limit, and payoff terms, identifying **€200** (55% utilization, 3% PD) as the first payment that changes the route and explaining why this is only a model scenario.
4. **Charts & Review Documentation:** Side-by-side Shapley contributions bar chart (pp) and `N01` payment scenario line plot vs. the 7% cutoff, plus data/variable documentation, comparison paragraph, and short review note.

## Tech Stack
Python · NumPy · pandas · Matplotlib · Google Colab

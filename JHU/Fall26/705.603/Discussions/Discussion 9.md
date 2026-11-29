Based on our previous error analysis where errors clustered in `"unknown"` categories, isolated single-swipe daytime purchases, and high-dollar near-misses, I implemented and tested three specific refinements on the out-of-time test set (`222,432` transactions, `647` frauds totaling `$328,036`):

3 Refinements:
1. Personalized Circadian & Customer Spend Profiling: To stop penalizing legitimate night-owl shoppers (False Positives) while catching isolated daytime single-swipe frauds (False Negatives), I engineered causal expanding per-customer features: circular hour distance (`cust_hour_circadian_dist`, measuring how far a swipe's hour is from *that specific cardholder's* usual shopping hours), historical late-night swipe rate (`cust_hist_late_night_rate`), and customer-specific spend Z-scores (`cust_amt_zscore` and `amt_to_cust_mean_ratio`).
2. Deterministic Category Recovery, Category-Conditional Spend Z-Scores & Causal Merchant Risk Encoding: Because `merchant` and `category` are missing independently (~10% each), ~90% of rows with `category == "unknown"` still had a valid `merchant` name. Using a training-set `merchant -> category` lookup table recovered 90.2% of missing categories in the test set (shrinking `"unknown"` rows from `10.0%` down to `<1.0%`). On top of that, I added category-specific spend Z-scores (`(amt - cat_mean) / cat_std`) and smoothed empirical Bayes merchant fraud risk (`merchant_risk_score`).
3. Expected-Value Cost Decision Rule (P(fraud)) x amt > C): Following a classmate's suggestion from last week, I converted the model's balanced scores into prior-calibrated posterior probabilities (p(true)) via Bayes' rule and tested an explicit economic rule: flagging a transaction when expected fraud loss exceeds a false-alarm cost threshold (p(true) x amt > C). I evaluated both a Pure Expected-Value Rule (p(true) x amt > 50) and a Hybrid Rule that flags a swipe if either p(raw) >= tau* (for high-certainty small swipes) or (p(true) x amt > 25 and p(raw) >= 0.85).

Comparative Results:

| Model / Refinement Stage | Test PR-AUC | Precision | Recall | F1 Score | TP / FP / FN | Missed Fraud Loss ($FN) | Dollar Capture Rate |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Iteration 1 Baseline** (20 feats, flat tau*) | 0.9256 | 89.98% | 83.31% | 0.8652 | 539 / 60 / 108 | $36,246 | 88.95% |
| **+ Refinement 1** (Circadian & Customer Spend Z) | 0.9396 | 91.42% | 85.63% | 0.8843 | 554 / 52 / 93 | $27,797 | 91.53% |
| **+ Refinement 2** (Cat Recovery, Cat Spend Z, Merch Risk) | **0.9490** | 89.03% | 89.03% | **0.8903** | 576 / 71 / 71 | $19,833 | 93.95% |
| **+ Refinement 2 (Tuned `leaves=31`, flat tau\*** | **0.9536** | **92.54%** | 88.25% | **0.9035** | 571 / 46 / 76 | $18,622 | 94.35% |
| **+ Refinement 3A (Pure Rule: p(true) x amt > 50)** | 0.9490 | 90.14% | 72.02% | 0.8007 | 466 / 51 / 181 | $12,550 | 96.17% |
| **+ Refinement 3B (Hybrid Rule: tau* OR p(true) x amt > 25)** | 0.9490 | 84.31% | **91.34%** | 0.8769 | **591 / 110 / 56** | **$7,047** | **97.85%** |

*(Across the candidate models, adding Refinements 1 & 2 also lifted **Random Forest** Test PR-AUC from `0.8645` to `0.9000`, F1 = 0.8242, and **Logistic Regression** Test PR-AUC from `0.2255` to `0.2679` F1 = 0.4041.)*

Reflection:
- Most impactful refinements:
  Refinement 2 (Category Recovery + Category-Conditional Spend Z-Scores) gave us the biggest jump in ranking quality, pushing `amt_cat_zscore` to the most important feature in the entire model (permutation importance `0.5570`, overtaking raw `amt`). Recovering 90.2% of the missing `"unknown"` categories via merchant lookup and normalizing spend within each category cut `"unknown"`-category False Negatives by 62.1% (from 29 down to 11). Refinement 1 was right behind it, cutting isolated single-swipe False Negatives by 48.8% (from 86 to 44) and daytime False Negatives by 43.9% (from 57 to 32) because a sudden `$900` daytime swipe now spikes against that customer's personal historical mean even without a multi-swipe burst.
- Encountered trade-offs:
  Testing the Expected-Value Rule (Refinement 3) revealed a fascinating trade-off:
  - When a Pure p(true) x amt > 50 rule was used, the Dollar Capture Rate jumped to 96.17% (catching almost every large fraud), but transaction-count Recall dropped from 89.03% down to 72.02% (`181 FN`). Why? Because even if the model is 99% sure a `$12` gas-station swipe is fraudulent, 0.99 x 12 = 11.88 < 50, so a pure dollar rule completely ignores small "card-testing" probe frauds!
  - Switching to the Hybrid Rule (Stage 3B) fixed the probe-blindness and pushed Recall to 91.34% and Dollar Capture to 97.85% (cutting unmitigated fraud losses by 80.6%, from `$36,246` down to just `$7,047`), with the expected trade-off that Precision dipped from 89.03% to 84.31% (`110 FP` vs. `71 FP`) as the model became more aggressive on `$300–$800` purchases.

SecureBank requirements connection:
SecureBank's baseline requirement is to beat the legacy system's ~70% Precision and ~70% Recall, with historical excellence defined at 85–90% Precision and Recall. With Refinements 1 & 2 utilizing the tuned flat threshold, the `HistGradientBoosting` model hit 92.54% Precision and 88.25% Recall (F_1 = 0.9035), and under the Hybrid Expected-Loss rule it achieved 84.31% Precision and 91.34% Recall while stopping 97.85% of all fraud dollars, giving SecureBank administrators a clear operational dial between minimizing card-freeze friction and maximizing dollar recovery.
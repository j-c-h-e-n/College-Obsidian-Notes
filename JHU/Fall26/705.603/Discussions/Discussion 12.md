Now that your SecureBank fraud detection model has been refined and validated, it is time to think about how to deploy it in a real-world environment. Deployment is where technical design meets operational reality. It requires planning for reliability, monitoring, and ongoing improvement once the system is live.

> NOTE: While scalability is certainly important to keep in mind, we do not wholly address it in this course! This is reserved for a _Software Systems Design_ course.

---

In your post, describe your plan for deploying the SecureBank fraud detection system by **Sunday, November 22**. Address the following questions:

1. How would you move your model from a development environment to production?
2. Once deployed, what metrics would you track to ensure continued model health and accuracy?
3. How would you plan for retraining or updates if performance begins to degrade?


#### 1. Moving from Development to Production
- Package the Full Bundle + Container: First, I would serialize not just the trained `HistGradientBoosting` weights, but the entire inference bundle (`model_{version_id}.joblib`), including the calibrated threshold $\tau^*$, the `merchant -> category` recovery map, category spend stats, and the customer rolling-state schema, so the training-serving skew is really minimized. Everything gets packaged into our `python:3.9-slim` Docker image and verified against automated smoke tests (`unit_test.py`, `unit_test_2.py`, and our `executables/*.sh` scripts) in CI before deployment.
- Rollout in Phases: Instead of immediately cutting over 100% of card authorizations to the new model, I would first strategically deploy it in small batches alongside SecureBank's legacy system for a trial period of, for example, 1-2 weeks. Live traffic hits `/predict` and writes to `logs/log_{timestamp}.json`, while the legacy system still makes the actual freeze/approve decisions. Once we verify that we can hit our desired metrics/expectations, we would shift to a slightly wider rollout with an instant rollback capability to the previous version if anything spikes.

#### 2. Metrics to Track Once Deployed
Because true fraud labels arrive with a label delay (it can take days or weeks for a cardholder to notice a fraudulent charge and file a dispute/chargeback), we have to track both immediate proxy signals and delayed ground-truth metrics from our `logs/log_{timestamp}.json` files:
- System and Operational Health (Real-Time): `/predict` p95/p99 latency (keeping card authorization checks under ~50 ms), HTTP error rates, and container RAM usage for the in-memory customer state cache.
- Daily Input and Prediction Drift:
  - Alert Rate/Positive Prediction Rate: If the percentage of flagged transactions suddenly jumps from, for example, ~0.3% to 1.5% overnight, we are likely incorrectly freezing legitimate customers before chargeback data even arrives.
  - Feature Drift (PSI): Tracking Population Stability Index on our top features (`amt_cat_zscore`, `amt_sum_1h`, `cust_amt_zscore`) and monitoring the rate of `"unknown"` categories or unseen merchants to catch upstream data-pipeline breaks early.
- Delayed Business and Model Accuracy (Weekly/Monthly once chargebacks settle):
  - Online Precision (False Decline Rate): Measured via customer support disputes and confirmed legitimate overrides on blocked cards.
  - Online Recall and Dollar Capture Rate: Measured by matching settled chargebacks against our logged predictions to see what percentage of fraud events and total fraud dollars we caught vs. missed.

#### 3. Plans When Performance Degrades
In our out-of-time test split, we already saw that December holiday volume nearly doubled and cut the base fraud rate in half (`0.47%` down to `0.17%`), causing recall to dip. To handle degradation systematically:
- Tiered Triggers (Threshold First, Full Retrain Second):
	- Quick Adjustment: If PR-AUC is still healthy (`>0.90`) but the alert rate or Precision/Recall balance drifts because of a seasonal volume shift (like Black Friday/December), we can recalibrate the decision threshold $\tau^*$ (or our expected-value cost cutoff $C$) on the most recent labeled validation window without needing a full retrain.
	- Full Retrain: If settled Precision or Recall drops below **80%** (getting too close to our 70% requirement), PR-AUC drops by more than **3–4%**, or feature PSI crosses `0.2`, we trigger `/create_dataset` followed by `/train_model` using the latest confirmed data from `data_sources/`.
- Safe Promotion Gate: Because our `HistGradientBoosting` model trains in under a minute on CPU, we can run retraining on a regular monthly cadence (or on-demand when a drift trigger fires). Every newly trained candidate (`model_{new_version_id}.joblib`) is automatically evaluated on a recent chronological holdout split and only promoted to the active default model if it beats the currently deployed version on both PR-AUC and calibrated $F_1$ (while keeping Precision and Recall above 70%). If it doesn't beat the incumbent, the system keeps the current model live and alerts the team to investigate new fraud patterns or feature gaps.
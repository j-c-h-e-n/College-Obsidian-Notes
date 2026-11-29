Identify TWO key design decisions in your proposed system (e.g., data ingestion, thresholding strategy, feature storage). Be specific and realistic — the goal isn’t to report the answers, but to show how you would reason through evaluating architectural and design choices in a system. For each decision, describe:

- What analysis you plan to execute to evaluate or validate it.
- How you will assess the outcome — what criteria, measurements, or evidence will tell you that your decision is sound (or needs revision).


#### 1. Feature and Customer Data Storage (Tokenization and Encryption)
In our current architecture, `/predict` only receives 8 transaction fields, so the backend has to enrich each request with customer demographics (`dob`, `city_pop`, `long`) and rolling 1h/6h/24h swipe history. At the same time, storing raw credit card numbers (`cc_num`), names, and addresses in memory or writing them into `logs/log_{timestamp}.json` creates a major security risk (PII exposure). One design decision is to pre-aggregate customer rolling state into an in-memory lookup dictionary tokenized by a SHA-256 hash of `cc_num` (stripping raw names and street addresses from the runtime cache and JSON audit logs) and encrypting stored state bundles at rest, rather than querying the raw `customer_release.csv` and `transactions_release.parquet` files on disk per request.

- **Analysis:**
	1. Latency and Memory Benchmarking: To find an ideal balance between security and storage capability, we can run a load test with multiple `/predict` calls across three proposed storages: reads from raw CSV/Parquet files on disk, an encrypted local SQLite-like lookup, and the hashed in-memory state cache with encrypted disk snapshots. We'll capture the p50, p95, and p99 inference latency and container RAM usage with respect to the number of tracked customers, scaling from 750 to 100,000+ simulated datapoints.
	2. Security Auditing: To ensure our security is sufficient while maintaining data integrity we will inspect all generated artifacts in our storage and logs to verify that hashing `cc_num` and dropping raw PII fields (`first`, `last`, `street`) causes zero feature degradation while preventing plaintext card numbers from leaking into logs.
- **Outcome Assessment:**
	- Memory and performance assessments are hard to figure out and apply a quantitative measurement. What we can do is observe how the API endpoints behave and whether or not they feel slow or "good enough". Performance is expected to fare worse as datasets scale and grow and this is an assessment that is expected to be refined over time. As a general rule of thumb, memory and latency performance need to be optimized if an action takes long enough where a workflow is interrupted (hanged requests, out of memory crashes, etc).
	- Leakage: 0 occurrences of raw 16-digit `cc_num` or customer names in `securebank/logs/` while aiming to maintain 100% feature parity (`PR-AUC` and `F1` unchanged) compared to unhashed lookups.

#### 2. Post-Deployment Ongoing Refinement (Drift-Triggered Sliding-Window Retraining vs. Static Model Deployment)
In our earlier out-of-time evaluation, we saw that when December holiday shopping hit, legitimate transaction volume doubled and the fraud base rate dropped from `0.47%` to `0.17%`, which caused our static model's recall to dip by ~6%. Because consumer habits and fraud tactics shift over time, our second design decision is how to manage ongoing model updates via `/create_dataset` and `/train_model` after deployment: specifically, choosing between a sliding-window retraining policy triggered by distribution drift (accompanied by dynamic prior-odds threshold recalibration) versus retraining on an expanding full-history window on a fixed schedule.

- **Analysis:**
	1. Chunked Replay Simulations: Using our 2-year dataset (and simulated post-deployment slices), we will replay transactions week-by-week and compare three update policies:
		- *Policy A:* Static model (trained once on the initial 70% split, never updated).
		- *Policy B:* Expanding-window retraining (re-running `/train_model` monthly on all historical data up to that point).
		- *Policy C:* Sliding-window retraining (training only on the most recent 6–12 months) + recalibrating the decision threshold $\tau^*$ on the most recent validation window whenever the logged alert rate or feature Population Stability Index (PSI) crosses a drift threshold.
	 2. Operational Cost vs. Gain Analysis: For each policy, we will track `/train_model` CPU runtime, model promotion stability, and out-of-time Precision, Recall, and Dollar Capture Rate on the subsequent month's transactions.
- **Outcome Assessment**:
	- Consistent Performance: The ongoing refinement strategy is working if out-of-time Precision and Recall remain above 85% even during high-volume seasonal shifts (like the Q4 holiday spike), whereas if Recall drops below our 70% minimum requirement between retraining cycles, our trigger window is too slow.
	- Retraining SLA: Every `/train_model` run triggered in production must complete in a reasonable amount of time without spiking `/predict` latency during model hot-swapping.
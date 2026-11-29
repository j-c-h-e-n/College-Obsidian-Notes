You’ve refined your model and planned validation. Now, let's design the system architecture that will run SecureBank’s fraud detection in practice. Focus on how components fit together. You can look into the other cases we've examined this semester for inspiration. Draw out your proposed architecture and explain the following:

- High-level Architecture describing your major components and how they interact (i.e., inputs and outputs of the particular modules).
    - e.g., Model, Data Handling, Logging, Interface, etc.
- Data Storage
- Endpoints


For SecureBank’s fraud detection prototype, I’ll keep the architecture simple and self-contained inside a single `python:3.9-slim` Docker container running Flask as it is currently configured. Rather than spinning up external databases or a separate frontend server for the project, everything runs through a modular Python backend with a lightweight web UI and local file storage.  
​  
**1. High-Level Components & How They Interact**

- Interface & API Gateway (app.py + Web UI / CLI scripts):
    - Inputs: HTTP requests from bash automation scripts (`predict.sh`, `create_dataset.sh`, `train_model.sh`), curl, or a lightweight browser UI served at `GET /` (home.html / static React + TSX build).
    - Outputs: Standardized JSON responses. It validates incoming payloads, routes work to the data or model modules, and triggers the logger before returning.
- Data Handling & Feature Engineering (modules/data/):
    - Split into two modes so offline training and live inference use the exact same features:
        - Batch Dataset Builder (Offline): Takes raw gatekeeper files (`customer_release.csv`, `transactions_release.parquet`, `fraud_release.json`), drops unlabeled rows, reconstructs missing `unix_time` from `trans_date_trans_time`, recovers missing categories using a merchant to category lookup map, and computes our 27 causal features (cyclical time, personalized circadian distance, 1h/6h/24h velocity, category spend Z-scores, and merchant risk). It outputs the engineered CSV and saves lookup statistics.
        - Real-Time Feature Enricher (Online): Since `/predict` only receives 8 transaction fields (no customer dob, city_pop, or swipe history), this module takes the incoming JSON, joins it against an in-memory customer/history state cache loaded at startup, and outputs a 28-feature vector in a few milliseconds (falling back to population averages for brand-new customers or merchants).
- Model Service (modules/model.py):
    - Startup: Loads the default versioned HistGradientBoosting model bundle and its calibrated threshold (tau*) into memory when Flask boots.
    - Training: Takes a generated dataset from `storage/datasets/`, loads it on the CPU, calibrates the threshold on the validation split, and outputs a versioned `.joblib` file plus validation metrics.
- Audit Logger (modules/logger.py):
    - Inputs: Endpoint called, timestamp, request payload, active model version, prediction/metrics output, and latency.
    - Outputs: A standalone JSON file (`securebank/logs/log_{timestamp}.json`) for every request to support post-deployment monitoring and drift checks.

  
**2. Data Storage**

To avoid managing an external database daemon inside the container for the current scope, storage is organized into four local filesystem tiers backed by an in-memory startup cache:

- `securebank/data_sources/`: Read-only raw gatekeeper files (`customer_release.csv`, `transactions_release.parquet`, `fraud_release.json`).
- `securebank/storage/datasets/`: Engineered CSV splits named `dataset_{partition_type}_{timestamp}.csv`.
- `securebank/storage/models/`: Versioned `.joblib` bundles storing the trained model, calibrated threshold, merchant/category lookup maps, and compact per-customer rolling state for fast `/predict` lookups.
- `securebank/logs/`: Individual JSON log files (`log_{timestamp}.json`) written per API request.  
    

**3.** **RESTful Endpoints**

- `POST /predict`: Accepts a single transaction JSON (`trans_date_trans_time`, `cc_num`, `unix_time`, `merchant`, `category`, `amt`, `merch_lat`, `merch_long`), enriches it with customer and rolling-window features, runs inference with the loaded default model, logs the event to `logs/log_{timestamp}.json`, and returns `{"predict": "legitimate" | "fraudulent", "fraud_probability": ..., "model_version": ...}`.
- `POST /create_dataset`: Accepts optional partitioning parameters (e.g., `partition_type`), runs the cleaning and feature engineering pipeline over `data_sources/`, writes `storage/datasets/dataset_{partition_type}_{timestamp}.csv`, logs the run, and returns dataset summary metadata.
- `POST /train_model`: Accepts an optional dataset path and configuration, trains a new HistGradientBoosting model, saves it with a unique version ID (`storage/models/model_{version_id}.joblib`), hot-reloads it as the active model, logs the training run and validation metrics to `logs/log_{timestamp}.json`, and returns the version ID and offline metrics.
- `GET /`: Serves the web interface for testing predictions and triggering dataset creation or retraining from the browser.

**4. Scaling to Full Production?**  
Right now, this single-container design is scoped for our course prototype, where keeping everything in local files and memory is fast and easy to test. However, if this system were deployed at industry scale serving hundreds of thousands of cardholders concurrently, then we would need to swap out the local storage bottlenecks for managed cloud services. For instance, we would hopefully leverage AWS (or GCP) to compartmentalize SecureBank:

- If our in-memory customer state cache outgrows a single container or needs to be shared across multiple `/predict` instances, then we could move those 1h/6h/24h velocity counters and circadian profiles into a low-latency key-value store like AWS ElastiCache (Redis) or DynamoDB.
- If daily transaction volume scales into tens of millions of rows, then writing flat CSVs and local `.joblib` files would become a massive bottleneck. We would ideally push raw and engineered datasets to S3 (queried via Athena/Spark) and track model versions in applications such as MLflow or SageMaker Model Registry.
- If `/predict` traffic spikes during peak retail periods (like the December holiday surge we saw in our test split), then we would separate `/train_model` into an async background worker so training never blocks live inference, run the stateless `/predict` containers behind an auto-scaling load balancer on ECS/EKS, and stream our `log_{timestamp}.json` events into CloudWatch or Datadog instead of writing individual files to disk.
Post an answer to the following discussion prompt on the course Discussion Board by **Sunday, October 18**:

- Define TWO clear offline metric that captures the effectiveness of the SecureBank system
    - Explain how these offline metric aligns with your requirements and business objectives.
- Train and evaluate at least TWO different models using your SecureBank dataset.
    - Briefly define your set of features.
    - Present preliminary results and compare the model performance.
        - NOTE: Perfection at this stage is not the goal. We are merely exploring.
    - Explain how do these early findings relate to the requirements in early discussions.
- Conclude with a reflection: What would you test or adjust next based on these early outcomes?


To evaluate our models against SecureBank’s ~70% baseline, I selected Precision-Recall AUC (PR-AUC) and the threshold-calibrated $F_1$-score (decomposed into Precision and Recall). Because fraud accounts for less than 0.5% of all transactions, standard accuracy or ROC-AUC would yield misleadingly inflated scores by masking poor minority-class capture; PR-AUC provides an honest evaluation of ranking quality on the true positive class. For operational deployment, optimizing the calibrated $F_1$-score on our validation set directly balances our business objectives: maximizing Recall to curb direct financial losses from unflagged fraud while preserving high Precision to avoid investigator ticket fatigue and minimize unnecessary card freezes that frustrate legitimate customers.

Using a chronological 70/15/15 split, I engineered features covering transaction scale (`amt`), short-term burst velocities (`amt_sum_1h`, `amt_sum_6h`, `amt_sum_24h`), circadian cycles (`hour_cos`, `hour_sin`), and merchant categories. One model I used, Logistic Regression, underperformed severely with a Test PR-AUC of 0.2255 and an $F_1$ of 0.3726 (25.53% Precision, 68.93% Recall), flooding the system with over 1,300 false positives even after validation threshold calibration ($\tau^* = 0.9767$). Meanwhile, HistGradientBoosting effectively modeled these non-linear interactions, achieving a Test PR-AUC of 0.9246 and a calibrated $F_1$ of 0.8670 (88.30% Precision, 85.16% Recall at $\tau^* = 0.9778$), slashing false alerts to just 73 and decisively beating the 70%/70% legacy baseline.

Based on these outcomes, I will drop Logistic Regression from our candidate pool and replace it with an alternative non-linear architecture, such as a Cost-Sensitive Random Forest or possibly a Shallow Neural Network, while adding Isotonic Regression to calibrate HistGradientBoosting’s extreme $\tau^* = 0.9778$ threshold for dashboard reporting. Additionally, to combat the performance drop observed during the December holiday shopping surge (where Recall dipped to 81.54%), I plan to test customer-level standardized velocity features (Z-scores) to distinguish macro holiday volume from genuine account compromises.
# Technical Design

## Data contracts

| Stage | Input | Output |
|---|---|---|
| Mapper | CSV with LineId and EventId | Tab-separated window, event, 1 |
| Reducer | Mapper records | CSV triples window,event,count |
| Feature converter | output.txt | features.csv with window and event columns |
| Classifier | features.csv and original structured CSV | Classification report and confusion matrix |

## Feature extraction

For a log with identifier L, the mapper computes window w = floor(L / 50). For each event e, the reducer sums the emitted counts to obtain the feature x(w,e). The pivot creates a dense window-by-event matrix with missing counts set to zero.

The reducer uses a dictionary keyed by (window,event), requiring O(K) memory for K distinct pairs. The local pipeline sorts mapper output before reduction, although the dictionary implementation does not require sorted input. A distributed deployment would require explicit Hadoop Streaming key and partition configuration; it has not been validated.

## Statistical labeling

Let p(e) be the relative frequency of event e over the input dataset. Each row receives inverse-frequency weight 1/p(e). For each window, the classifier calculates:

- R: sum of inverse-frequency weights.
- U: number of distinct event types.
- z(R), z(U): standardized values using the dataset mean and standard deviation (with a small numerical stabilizer).

The anomaly score is:

```math
S_w = 0.6 z(R_w) + 0.4 z(U_w)
```

Windows at or above the 85th percentile of S receive label 1; other windows receive label 0. Ties can cause the anomaly fraction to exceed 15%.

## Training and evaluation

```mermaid
flowchart TD
    A["Join features and pseudo-labels"] --> B["Stratified split"]
    B --> C["80% training"]
    B --> D["20% testing"]
    C --> E["Oversample anomaly rows"]
    E --> F["Random Forest"]
    F --> G["Predict anomaly probability"]
    D --> G
    G --> H{"Probability ≥ 0.3?"}
    H -->|Yes| I["Anomaly"]
    H -->|No| J["Normal"]
    I --> K["Evaluate against pseudo-labels"]
    J --> K
```

The model uses 200 trees, maximum depth 12 and balanced class weights. Anomaly training rows are resampled with replacement to 70% of the normal training count. The test set is not resampled. The split and resampling use seed 42; the forest itself does not set a seed.

Accuracy = (TP + TN) / (TP + TN + FP + FN).

Anomaly precision = TP / (TP + FP).

Anomaly recall = TP / (TP + FN).

## Validation risks

The mapper uses LineId while labeling uses zero-based row position. For one-based or non-contiguous identifiers, the resulting windows can differ. Check record membership, not merely the presence of matching window IDs.

The labels are derived from the same event data used to construct features. Global rarity, normalization and quantile statistics also use test records. Consequently the reported metrics describe agreement with the heuristic and may overestimate generalization. For a stronger experiment, use independent anomaly labels, split before fitting preprocessing statistics, and evaluate on separate log sessions or time periods.

## Validation checklist

- Confirm the input sample and required CSV columns.
- Verify window alignment and merged row counts.
- Check that aggregated counts equal the number of successfully parsed logs.
- Record class distribution before and after training resampling.
- Fix the forest seed and dependency versions for reproducibility.
- Report confusion matrix, precision, recall and F1 on untouched test data.
- Benchmark distributed execution separately if deploying to Hadoop.

No new training run or distributed benchmark was performed for this documentation revision. The original source files are unchanged.

# HDFS Log Anomaly Detection — MapReduce & Machine Learning

![Python](https://img.shields.io/badge/Language-Python-blue)
![MapReduce](https://img.shields.io/badge/Processing-MapReduce-orange)
![Pandas](https://img.shields.io/badge/Data-Pandas-purple)
![Random Forest](https://img.shields.io/badge/ML-Random_Forest-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

## Overview

A window-based anomaly detection prototype for Hadoop Distributed File System (HDFS) logs. The pipeline combines MapReduce-style event frequency aggregation with Random Forest classification to identify unusual log activity. The experiment uses a structured 100,000-log sample and was conducted in Colab using a local streaming pipeline.

## System Architecture

```mermaid
flowchart TB
    A["Structured HDFS logs · CSV"]
    subgraph MR["MapReduce-style feature extraction"]
        B["Mapper · LineId / 50"]
        C["Sort · window and event"]
        D["Reducer · event counts"]
        E["Pandas pivot · features.csv"]
        B --> C --> D --> E
    end
    subgraph L["Heuristic label generation"]
        F["Row-index windows"]
        G["Event rarity + event diversity"]
        H["85th percentile threshold"]
        F --> G --> H
    end
    A --> B
    A --> F
    E --> I["Join on window ID"]
    H --> I
    I --> J["Stratified 80/20 split"]
    J --> K["Training-only oversampling"]
    K --> M["Random Forest · 200 trees"]
    J --> N["Held-out test features"]
    M --> O["Probability threshold · 0.3"]
    N --> O
    O --> P["Classification report and confusion matrix"]
    classDef source fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef process fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef labels fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef result fill:#dcfce7,stroke:#16a34a,color:#14532d
    class A source
    class B,C,D,E,I,J,K,M,N process
    class F,G,H labels
    class O,P result
```

## Key Features

- Fixed-size log windows and event-frequency feature extraction.
- MapReduce-style mapper and reducer communicating through standard streams.
- Window-level feature matrix using Pandas.
- Statistical pseudo-labeling based on event rarity and diversity.
- Random Forest classification with training-only minority oversampling.
- Adjustable decision threshold and confusion-matrix evaluation.

## Technology Stack

| Component | Implementation |
|---|---|
| Dataset | Structured HDFS logs, 100k sample |
| Processing | Python streaming, local shell pipeline |
| Feature engineering | Pandas |
| Classification | scikit-learn Random Forest |
| Visualization | Matplotlib |
| Experiment environment | Google Colab |

## Repository Structure

```text
.
├── mapper.py             # Extract window/event keys
├── reducer.py            # Aggregate event frequencies
├── feature_converter     # Convert counts to feature matrix
├── ML(random_forest).py  # Label, train and evaluate
├── Shell command         # Original Colab pipeline command
├── docs/
│   └── technical-design.md
├── README.md
└── LICENSE
```

## Dataset and Processing Workflow

The input CSV must contain numeric `LineId` and categorical `EventId` columns. The mapper assigns each log to a window using integer division by 50. The reducer counts each event within each window. A pivot converts the counts into one row per window and one column per event type, filling missing combinations with zero.

The classifier independently creates pseudo-labels from event rarity and unique-event counts, merges them with the feature matrix, and trains on an 80% stratified split. The remaining 20% is used for evaluation.

## Model Configuration

| Parameter | Value |
|---|---|
| Window size | 50 log records (index-based, not time-based) |
| Label threshold | 85th percentile of heuristic score |
| Trees | 200 |
| Maximum depth | 12 |
| Class weight | Balanced |
| Minority resampling | 70% of normal training count |
| Test fraction | 20% |
| Split seed | 42 |
| Decision threshold | 0.3 |

## Reported Experiment Results

| Metric | Previously reported |
|---|---:|
| Accuracy | 95% |
| Anomaly recall | 97% |
| Anomaly precision | 78% |

![Reported confusion matrix](https://github.com/user-attachments/assets/b5f3673a-3758-4c29-9f23-61adb8cb494d)

These are the results reported in the original project documentation, not a newly reproduced benchmark. They measure agreement with heuristic labels, not independently confirmed HDFS failures. The current code plots a confusion matrix; feature-importance visualization is not implemented.

## Reproducing the Experiment

Use a Linux shell or Colab. Clone the repository and place the original structured sample, named `HDFS_100k.log_structured.csv`, in its root. The exact sample is not included.

```bash
git clone https://github.com/sumithreddy11/-HDFS-log-anomaly-detection-Map-Reduce-.git
cd ./-HDFS-log-anomaly-detection-Map-Reduce-
```

```bash
python -m pip install pandas numpy scikit-learn matplotlib
# Remove notebook-only magic from temporary script copies
sed '1{/^%%writefile /d;}' mapper.py > /tmp/hdfs_mapper.py
sed '1{/^%%writefile /d;}' reducer.py > /tmp/hdfs_reducer.py
python /tmp/hdfs_mapper.py < HDFS_100k.log_structured.csv | sort | python /tmp/hdfs_reducer.py > output.txt
python feature_converter
python 'ML(random_forest).py'
```

Before interpreting the results, verify that the mapper's LineId-based windows match the classifier's zero-based row-index windows. The commands are a source-derived reproduction guide, not a tested run.

## Technical Documentation

See [Technical Design](docs/technical-design.md) for the data contracts, labeling equations, evaluation methodology and validation limitations.

## Known Limitations

- Local streaming simulation; distributed scalability has not been measured.
- Heuristic labels and full-dataset rarity statistics introduce circularity and potential evaluation leakage.
- Window identifiers can differ between feature extraction and label generation.
- Reducer retains all key counts in memory.
- Dataset and pinned dependency versions are not included.
- Random Forest has no fixed model seed; exact metrics may vary.

## References

- [Loghub datasets](https://github.com/logpai/loghub)
- [Apache Hadoop](https://hadoop.apache.org/)
- [scikit-learn](https://scikit-learn.org/)

## License

[MIT](LICENSE)

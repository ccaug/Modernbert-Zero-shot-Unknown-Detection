# Modernbert-Zero-shot-Unknown-Detection

## Overview

This repository contains a comprehensive implementation of an **Out-of-Distribution (OOD) aware network attack classification system** using ModernBERT embeddings, prototype-based classification, and FAISS-based retrieval with uncertainty estimation. The system is designed for **LatinCom 2026** and provides extensive evaluation metrics, ablation studies, and individual attack reports.

## Key Features

### Core System Components

- **ModernBERT Embedding Models** - Both fine-tuned and base models for comparison
- **Prototype-Based Classification** - Uses class prototypes with cosine similarity for OOD detection
- **FAISS Retrieval** - Nearest neighbor search with uncertainty estimation (K=30)
- **Decision Fusion** - Combines prototype similarity, FAISS similarity, and uncertainty signals
- **Threshold Calibration** - Uses real unknown data (no synthetic generation) for optimal thresholds

### Comprehensive Evaluation

- **Standard Metrics** - Accuracy, precision, recall, F1-score, MCC, Cohen's Kappa
- **Security-Specific Metrics** - FAR (False Acceptance Rate), FRR (False Rejection Rate)
- **Confidence Calibration** - Brier score, ECE, MCE
- **Per-Class Performance** - Detailed breakdown for all attack types

### Extended Contributions

- **Ablation Study** - Proves necessity of each system component
- **Statistical Significance** - McNemar's test and paired t-tests
- **SOTA Comparison** - Benchmarks against traditional ML models (Random Forest, SVM, etc.)
- **ROC & PR Curves** - Visual performance analysis
- **Threshold Sensitivity Analysis** - Optimal threshold selection
- **t-SNE Visualization** - Embedding space analysis
- **Error Analysis** - Confusion matrices and misclassification patterns

### Individual Attack Reports

- **Per-sample HTML reports** - Every attack gets a detailed report with:
  - Confidence scores and similarity metrics
  - Security recommendations and CVSS estimates
  - MITRE ATT&CK references
  - Severity assessments
  - Immediate and long-term mitigation actions

---

## Dataset Requirements

The system requires 4 datasets:

1. `training_dataset.csv` - Contains 9 known attack types for training
2. `master_security_dataset.csv` - Used for RAG index building
3. `sample_security_dataset.csv` - For testing unknown attacks (contains OOD samples)
4. `UNSW_NB15_testing-set.csv` *(optional)* - Additional test dataset

### Expected Data Format

```csv
Log,Attack Type
"your log message here","DNS Fast-Flux"
```

### Known Attack Types (9 classes)

- DNS Fast-Flux
- DoS
- DoS + Brute-Force
- FTP Brute-Force / Data Exfiltration
- HTTP C2
- ICMP Flood
- IRC C2
- P2P / UDP Scan
- Spam

---

## Installation & Setup

The notebook automatically installs required packages:

```python
!pip install faiss-cpu sentence-transformers transformers datasets scikit-learn torch pandas numpy matplotlib seaborn tqdm psutil gputil
```

---

## System Architecture

```text
Input Text → ModernBERT Encoder → Embedding
                                    ↓
                    ┌───────────────┴───────────────┐
                    ↓                               ↓
            Prototype Similarity              FAISS Retrieval
            (Global Semantic Match)          (Local Neighborhood)
                    ↓                               ↓
                    └───────────────┬───────────────┘
                                    ↓
                            Decision Fusion
                                    ↓
                    ┌───────────────┴───────────────┐
                    ↓                               ↓
                Known Attack                   UNKNOWN_ATTACK
```

---

## Output Files

### Evaluation Results

| File | Description |
|------|-------------|
| `ood_final_comparison.csv` | All model metrics comparison |
| `ood_unknown_detection.csv` | Unknown detection by attack type |
| `ood_performance_comparison.csv` | Performance metrics |
| `ood_confusion_matrix.png` | Confusion matrix visualization |
| `ood_research_report.txt` | Complete research report |

### Enhanced Analysis Files

| File | Description |
|------|-------------|
| `ablation_study_results.csv/.png` | Component necessity analysis |
| `sota_comparison_results.csv/.png` | State-of-the-art comparison |
| `roc_pr_curves.png` | ROC and Precision-Recall curves |
| `threshold_sensitivity.png` | Threshold optimization analysis |
| `tsne_visualization.png` | Embedding space visualization |
| `confusion_matrix_detailed.png/.csv` | Detailed confusion analysis |
| `top_misclassifications.csv` | Most common misclassifications |
| `latincom_2026_enhanced_results.json` | All results combined |

### Individual Attack Reports (HTML)

```text
latincom_2026_individual_reports/
├── index.html                    # Master navigation page
├── all_attacks_summary.csv       # Complete data export
├── known_attacks_correct/        # Correctly classified known attacks
├── unknown_attacks_detected/     # Detected unknown attacks
└── known_attacks_misclassified/  # Misclassified samples
```

Each HTML report includes:

- Confidence scores and similarity metrics
- Security recommendations with CVSS scores
- MITRE ATT&CK references
- Severity assessment (CRITICAL/HIGH/MEDIUM/LOW)
- Immediate actions (0-4 hours) and long-term recommendations

### Timing Analysis Files

| File | Description |
|------|-------------|
| `finetuned_model_per_sample_timing.csv` | Per-sample timing for OOD Finetuned model |
| `base_model_per_sample_timing.csv` | Per-sample timing for OOD Base model |
| `batch_processing_analysis.csv` | Batch size vs throughput analysis |
| `attack_type_timing.csv` | Timing breakdown by attack type |

---

## Usage

Run the notebook cells sequentially:

1. **Cells 1-2**: Install packages and imports
2. **Cells 3-11**: Define system components
3. **Cell 12**: Upload required datasets
4. **Cells 13-15**: Data preparation and FAISS index building
5. **Cells 16-20**: Model evaluation and comparison
6. **Cells 21-23**: Confusion matrix and performance analysis
7. **Cell 24**: Research report generation
8. **Cell 25**: Download results
9. **Cell 26**: Complete metrics evaluation + individual reports
10. **Cell 27**: Enhanced contributions (ablation, SOTA, ROC, t-SNE)
11. **Cell 28**: Comprehensive time measurement

---

## Key Results (Sample)

| Model | Accuracy | Known Acc | Unknown Acc | F1 Macro |
|-------|----------|-----------|-------------|----------|
| OOD Finetuned ModernBERT | 73.50% | 61.59% | 100.00% | 0.7019 |
| OOD Base ModernBERT | 36.75% | 53.26% | 0.00% | 0.4405 |
| Random Forest | 81.52% | 81.52% | 0.00% | 0.8547 |

---

## Performance Metrics

- **Total inference time (800 samples)**: ~24 seconds
- **Average per-sample time**: 30-31 ms
- **Throughput**: ~33 samples/second
- **GPU Speedup**: ~9.9x over CPU

---

## Citation

If you use this code for research, please cite:

```bibtex
@inproceedings{latincom2026_ood_rag,
  title={OOD-Aware RAG-Based Network Attack Classification Using ModernBERT},
  author={[Authors]},
  booktitle={LatinCom 2026},
  year={2026}
}
```

---

## License

[Specify your license here]

---

## Acknowledgments

- ModernBERT models from Hugging Face
- FAISS library for efficient similarity search
- UNSW-NB15 dataset for additional evaluation

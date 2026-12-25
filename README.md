# Hindi Named Entity Recognition (NER) using Qwen2.5

## Resume

[View Resume (Google Drive)](https://drive.google.com/drive/folders/1fHe3VMT_7bYVwzXNxP1xN3OSBWnxC5)

## Reproduction

The experiments were conducted using Google Colab and Kaggle notebooks with a Tesla T4 GPU.

1. Clone this repository:
   ```bash
   git clone https://github.com/Rishv120/hindi-ner-assessment.git
   cd hindi-ner-assessment
   ```

2. Install the required libraries:
   ```bash
   pip install torch transformers peft datasets accelerate pandas numpy scikit-learn huggingface_hub
   ```

3. Open the main notebook:
   `notebooks/Hindi_NER_Research_Assessment_Clean.ipynb`

4. Configure access to the Hugging Face model and the required dataset.

5. Run the notebook cells in order to reproduce preprocessing, baseline evaluation, LoRA fine-tuning, and held-out test evaluation.

6. Open the ablation notebook:
   `notebooks/Hindi_NER_Ablation_Evaluation_Clean.ipynb`

   This contains the separate 10K training-subset experiment.

**Note:** The notebooks document the experiments, but a fresh end-to-end reproduction has not been independently verified. GPU availability and access to the original training artifacts may be required.

## Project Overview

This project explores Hindi Named Entity Recognition (NER) using a generative language model. It fine-tunes `Qwen/Qwen2.5-0.5B-Instruct` using LoRA to identify and extract named entities from Hindi text.

The model identifies three entity categories:

- **PER** — Person
- **ORG** — Organization
- **LOC** — Location

The model generates structured JSON output containing the extracted entities.

## Dataset

- **Dataset:** AI4Bharat Naamapadam
- **Language:** Hindi
- **Training samples:** 19,423
- **Validation samples:** 12,631
- **Test samples:** 867
- **Total samples:** 32,921

The original test split was preserved for evaluation.

## Methodology

1. Dataset loading and preprocessing.
2. Conversion of entity annotations into structured JSON targets.
3. Prompt construction for generative NER.
4. Baseline evaluation using the base model.
5. Fine-tuning using LoRA.
6. Evaluation on the held-out test set.
7. Ablation experiment using a 10K training subset.
8. Bootstrap confidence interval analysis and manual error analysis.

**Training configuration:**
- Base model: Qwen2.5-0.5B-Instruct
- Fine-tuning: LoRA
- LoRA rank: 8
- LoRA alpha: 16
- Learning rate: 2e-4
- Epochs: 1
- Effective batch size: 16
- Precision: FP16

## Results

| Experiment | Overall F1 |
|---|---:|
| Base model (baseline) | 0.0770 |
| Main fine-tuned model | 0.4812 |
| 10K training ablation | 0.4842 |

The main fine-tuned model was selected based on validation loss. The small difference between the main experiment and the ablation is not sufficient to conclude that the 10K subset performs better.

### Main Model — Per-Class F1

| Entity | F1 |
|---|---:|
| PER | 0.4717 |
| ORG | 0.3931 |
| LOC | 0.5747 |

### Additional Evaluation

- Baseline-to-main F1 improvement: **0.4042**
- Bootstrap resamples: **2,000**
- Bootstrap confidence interval: **0.3751–0.4303**
- Invalid JSON outputs reduced from **31.26%** in the baseline to **0.81%** in the main model.

### Inference Performance

The main fine-tuned model was evaluated on all 867 held-out test examples.

| Metric | Result |
|---|---:|
| Test examples | 867 |
| Total inference time | 682.26 seconds |
| Total time (minutes) | 11.37 minutes |
| Average time per example | 0.787 seconds |

The measured inference time for the main model was approximately **11 minutes and 22 seconds** across the complete test set.

### Error Analysis

A manual analysis was conducted on 30 randomly selected sentences containing model errors, sampled from 707 unique error-containing sentences using random seed 42.

| Error Category | Count |
|---|---:|
| False positives | 9 |
| Wrong entity type / segmentation | 5 |
| Entity boundary errors | 8 |
| Missed entities | 2 |
| Mixed errors | 4 |
| Invalid JSON | 2 |
| **Total** | **30** |

**Key observations:**
- False positives were the most frequent error category.
- Entity boundary errors indicate difficulty identifying the exact span of an entity.
- Wrong type and segmentation errors show confusion between entity categories or entity boundaries.
- Two invalid JSON outputs reached the 192-token generation limit, suggesting possible output truncation.

This analysis is based on a 30-example sample and is intended to provide qualitative insight into model behaviour, not a complete classification of all test errors.

## Repository Structure

- `notebooks/` — Main assessment and ablation notebooks.
- `baseline/` — Baseline metrics and prompt.
- `evaluation/` — Fine-tuned evaluation and bootstrap results.
- `ablation/` — Ablation metrics, configuration, and experiment notes.
- `training/` — Training configuration, summaries, and logs.
- `experiment_log.md` — Experiment history.
- `final_results_summary.json` — Consolidated results.
- `cleaning_report.json` and `cleaning_audit.json` — Dataset quality reports.
- `tokenization_report.json` — Tokenization statistics.

## Limitations

- The ablation experiment was conducted separately after GPU quota limitations.
- Only one training run was performed for each configuration; results may vary across random seeds.
- The model is a small language model and may make entity-boundary, classification, or extraction errors.
- The experiments were conducted in Colab and Kaggle environments; a fresh end-to-end reproduction has not yet been verified.

## Technologies

Python, PyTorch, Hugging Face Transformers, PEFT, LoRA, Pandas, NumPy, and Scikit-learn.

## Research and Data Availability

### Fine-tuned Model

The fine-tuned LoRA adapter is available on Hugging Face:

[Hindi NER — Qwen2.5-0.5B](https://huggingface.co/Rishv120/hindi-ner-qwen2.5-0.5b)

The adapter requires the original base model, `Qwen/Qwen2.5-0.5B-Instruct`, to run.

### Dataset

The dataset reference is available here:

[Hindi NER — Naamapadam](https://huggingface.co/datasets/Rishv120/hindi-ner-naamapadam)

Dataset redistribution and licensing are still being reviewed. No processed dataset files are included in this public GitHub repository.

## Acknowledgements

Thanks to AI4Bharat for providing the Naamapadam dataset and to the open-source Hugging Face ecosystem for the tools used in this project.

## Research Resources and References

1. **Naamapadam Dataset:** Mhaske et al. (2023). *Naamapadam: A Large-Scale Named Entity Annotated Data for Indic Languages.* Proceedings of ACL 2023.  
   https://aclanthology.org/2023.acl-long.582/

2. **Qwen2.5:** Qwen Team (2024). *Qwen2.5 Technical Report.*  
   https://arxiv.org/abs/2412.15115

3. **LoRA:** Hu et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models.*  
   https://arxiv.org/abs/2106.09685

4. **Hugging Face Transformers:** Documentation for model loading, tokenization, and training.  
   https://huggingface.co/docs/transformers

5. **Hugging Face PEFT:** Documentation for parameter-efficient fine-tuning and LoRA adapters.  
   https://huggingface.co/docs/peft

6. **AI4Bharat Naamapadam:** Original dataset repository.  
   https://huggingface.co/datasets/ai4bharat/naamapadam



## LoRA preflight
- Status: passed
- Trainable parameters: 4,399,104
- Trainable proportion: 0.8826%
- Probe loss: 0.4809
- GPU memory during preflight: 3.24 GB

## LoRA training
{
  "completed": true,
  "optimizer_steps": 1214,
  "training_time_seconds": 2469.6584167419996,
  "training_time_minutes": 41.16097361236666,
  "best_validation_loss": 0.09733921317640667,
  "final_validation_loss": 0.09737328849502314,
  "peak_gpu_memory_gb": 11.383816719055176,
  "gpu": "Tesla T4"
}

## LoRA training run — completed

- Optimizer steps: 1214
- Training duration: 41.16 minutes
- GPU: Tesla T4
- Peak memory: 11.38 GB
- Best checkpoint: 1200
- Best validation loss: 0.097339
- Final validation loss: 0.097373
- Best adapter: training_run/best_adapter
- Training log: training_run/logs/training_logs.jsonl
- Validation log: training_run/logs/validation_logs.jsonl
- Checkpoint restore was not tested; training completed in one session.


## Fine-tuned test evaluation and bootstrap

{
  "test_rows": 867,
  "bootstrap_replicates": 2000,
  "seed": 20261224,
  "method": "Paired sentence-level bootstrap with replacement",
  "results": {
    "PER": {
      "baseline": {
        "precision": 0.06584992343032159,
        "recall": 0.05443037974683544,
        "f1": 0.0595980595980596,
        "f1_ci_95": [
          0.042432711240608864,
          0.07790414259961001
        ]
      },
      "finetuned": {
        "precision": 0.4592326139088729,
        "recall": 0.48481012658227846,
        "f1": 0.47167487684729065,
        "f1_ci_95": [
          0.42814852439373813,
          0.5119921216911041
        ]
      },
      "f1_improvement": 0.41207681724923106,
      "improvement_ci_95": [
        0.36865926734342697,
        0.45437504429495845
      ]
    },
    "ORG": {
      "baseline": {
        "precision": 0.07926829268292683,
        "recall": 0.14857142857142858,
        "f1": 0.10337972166998012,
        "f1_ci_95": [
          0.08286414353493977,
          0.12484439781956168
        ]
      },
      "finetuned": {
        "precision": 0.3732876712328767,
        "recall": 0.41523809523809524,
        "f1": 0.3931469792605951,
        "f1_ci_95": [
          0.34823070028467684,
          0.43707511150155426
        ]
      },
      "f1_improvement": 0.289767257590615,
      "improvement_ci_95": [
        0.24370974942150647,
        0.33462138907906747
      ]
    },
    "LOC": {
      "baseline": {
        "precision": 0.07391304347826087,
        "recall": 0.05537459283387622,
        "f1": 0.0633147113594041,
        "f1_ci_95": [
          0.0425531914893617,
          0.08680843354297547
        ]
      },
      "finetuned": {
        "precision": 0.5829145728643216,
        "recall": 0.5667752442996743,
        "f1": 0.5747316267547481,
        "f1_ci_95": [
          0.527680574151032,
          0.6189736199853848
        ]
      },
      "f1_improvement": 0.511416915395344,
      "improvement_ci_95": [
        0.4608861278744712,
        0.5601433614302059
      ]
    },
    "OVERALL": {
      "baseline": {
        "precision": 0.07391511683357177,
        "recall": 0.08035251425609125,
        "f1": 0.07699950322901143,
        "f1_ci_95": [
          0.06538643327697502,
          0.08922031505716806
        ]
      },
      "finetuned": {
        "precision": 0.47096774193548385,
        "recall": 0.4919647485743909,
        "f1": 0.48123732251521295,
        "f1_ci_95": [
          0.4533647978162621,
          0.5073715917355055
        ]
      },
      "f1_improvement": 0.4042378192862015,
      "improvement_ci_95": [
        0.37506927635925585,
        0.4303056214246225
      ]
    }
  },
  "overall_probability_gain_positive": 1.0
}

## Manual error analysis — 30 examples

Primary error categories:
- False positives: 9/30
- Wrong type / segmentation: 5/30
- Boundary errors: 8/30
- Missed entities: 2/30
- Mixed errors: 4/30
- Invalid JSON: 2/30

Sample: 30 distinct error-containing sentences, random seed 42, selected from 707 unique error sentences.


## Error analysis — Generation truncation

- Two of the 30 manually inspected errors produced invalid JSON.
- Both generated exactly 192 new tokens.
- Both outputs ended mid-JSON.
- Likely cause: max_new_tokens=192 generation limit.
- Full fine-tuned test invalid JSON rate: 7/867 (0.81%).
- Baseline and fine-tuned inference used the same generation limit.
- Potential improvement: test a larger generation budget using
  validation data before selecting a final inference configuration.


## Ablation — 10,000 training examples
{
  "completed": true,
  "optimizer_steps": 625,
  "training_time_minutes": 21.36545254536668,
  "best_validation_loss": 0.10370676557729232,
  "final_validation_loss": 0.10370676557729232,
  "peak_gpu_memory_gb": 10.412574768066406,
  "gpu": "Tesla T4"
}


## Compute limitation — Colab GPU quota

- Platform: Google Colab Free.
- GPU: Tesla T4, 14.56 GB.
- Main training completed successfully.
- 10,000-example ablation training completed successfully.
- GPU quota was exhausted during ablation test evaluation.
- No paid compute was purchased.
- Trained adapters and checkpoints were preserved in Google Drive.
- Planned recovery: evaluate the saved ablation adapter using free GPU access on Kaggle.
- Kaggle migration and evaluation are pending confirmation.



## Final Ablation Study: 10k vs 19,423 Training Examples

| Entity | 10k F1 | 19,423 F1 |
|---|---:|---:|
| PER | 0.4852 | 0.4717 |
| ORG | 0.3841 | 0.3931 |
| LOC | 0.5732 | 0.5747 |
| OVERALL | 0.4842 | 0.4812 |

### Training cost

- 10k training duration: 21.37 minutes.
- 19,423 training duration: 41.16 minutes.
- 10k best validation loss: 0.103707.
- 19,423 best validation loss: 0.097339.
- 10k invalid JSON: 8/867.
- 10k inference time on Kaggle T4: 805.77 seconds.

### Interpretation

The 10k experiment achieved an overall F1 of
0.4842, compared with
0.4812 for the larger
training experiment.

The difference is small. The smaller dataset achieved comparable
performance with approximately 48.1% less training time.

This is a single-seed comparison and does not establish statistical
superiority of either training-set size.

### Platform migration

The main experiment was trained and evaluated using Colab Free.
Colab GPU quota exhaustion interrupted the ablation evaluation.
The saved adapter was transferred to Kaggle, where the remaining
evaluation was completed on a free Tesla T4 GPU.

An incompatible TorchAO installation was removed before the
adapter loaded successfully. No additional training was required.


## Final research results consolidation

{
  "primary_model": "Qwen/Qwen2.5-0.5B-Instruct",
  "primary_training_size": 19423,
  "primary_checkpoint": 1200,
  "primary_selection_basis": "Lowest observed validation loss",
  "baseline_f1": 0.07699950322901143,
  "main_finetuned_f1": 0.48123732251521295,
  "ablation_10k_f1": 0.4841950502327861,
  "main_validation_loss": 0.09733921317640667,
  "ablation_validation_loss": 0.10370676557729232,
  "main_training_minutes": 41.16097361236666,
  "ablation_training_minutes": 21.36545254536668,
  "main_test_invalid_json": 7,
  "ablation_test_invalid_json": 8,
  "main_bootstrap": "/content/drive/MyDrive/Hindi_NER_Assessment/evaluation/bootstrap_results.json",
  "error_analysis": "/content/drive/MyDrive/Hindi_NER_Assessment/evaluation/error_analysis_30_classified.jsonl",
  "ablation_predictions": "/content/drive/MyDrive/Hindi_NER_Assessment/ablation_10k/evaluation/predictions.jsonl",
  "compute": "Colab Free Tesla T4 and Kaggle Free Tesla T4",
  "paid_compute": false
}

### Primary model selection

The 19,423-example model remains the primary published model
because it achieved the lower validation loss.

The 10,000-example experiment is reported as a data-size
ablation. Its slightly higher test F1 is not used to select
the primary model.

The difference between the two ablation configurations
is small and was evaluated using one seed per configuration.
No claim of statistical superiority is made.

### Evaluation limitations

The baseline prompt was adjusted after inspecting an initial
test example. This limitation is disclosed in the report.
The held-out test results should therefore be interpreted
with appropriate caution.

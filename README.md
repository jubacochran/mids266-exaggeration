# Exaggeration Detection in Health Science Press Releases

This repository studies whether health-science press releases accurately reflect the claims made in their underlying scientific abstracts. Using paired press release and abstract data annotated for exaggeration, understatement, or faithful reporting, the project compares domain-specific and general-purpose language models for exaggeration detection under limited-data conditions.

The central finding is that domain-specific pretraining mattered more than newer model architecture in this setting: **PubMedBERT with LoRA achieved the strongest held-out performance at macro F1 0.453 ± 0.0417**, outperforming RoBERTa, DeBERTa, and ChatGPT 5.4 zero-shot/few-shot prompting.

## Highlights

- **Best model:** PubMedBERT + LoRA, macro F1 **0.453 ± 0.0417** on the held-out test set.
- **Model comparisons:**
  - RoBERTa + LoRA: **0.437 ± 0.0435**
  - DeBERTa frozen: **0.303 ± 0.0461**
  - DeBERTa + LoRA: **0.296 ± 0.0382**
  - ChatGPT 5.4 zero-shot / few-shot: **0.38 / 0.40**
- **Prior-art comparison:** the best result here remains below the **0.611** macro F1 reported by Augenstein and Wright \(2021\), whose setup used a different semi-supervised PET and multi-task learning pipeline.
- **Efficiency result:** LoRA matched or exceeded full fine-tuning while updating only a small fraction of model parameters.
- **Deployment result:** post-training quantization reduced model size while largely preserving performance for PubMedBERT.

## Research Questions

This work evaluates four connected questions:

1. Does domain-specific pretraining improve exaggeration detection relative to general-domain pretraining?
2. Does LoRA improve performance under a relatively small paired abstract/press-release dataset?
3. How do PubMedBERT and RoBERTa compare with DeBERTa and ChatGPT 5.4?
4. Can post-training quantization preserve useful performance for deployment in limited-resource settings?

## Method

The repository includes experiments for:

- **Domain-specific vs general-domain encoders**: PubMedBERT vs RoBERTa
- **Architecture comparison**: PubMedBERT / RoBERTa vs DeBERTa and ChatGPT 5.4
- **Fine-tuning strategy**: frozen baselines, full fine-tuning, and **LoRA**
- **Hyperparameter search**: **Optuna**-based tuning
- **Evaluation**: repeated multi-seed experiments and **statistical testing**
- **Compression**: **post-training quantization**

## Repository Structure

- `src/` — training, evaluation, quantization, and data utilities
- `configs/` — experiment configurations for frozen, full, and LoRA runs
- `scripts/` — shell entrypoints for training and quantization workflows
- `notebooks/` — exploratory analysis, Optuna studies, and supporting experiments
- `results/` — experiment outputs, summaries, and Optuna plots
- `data/` — tracked split definitions

## Quick Start

Install dependencies:

```bash
pip install -r requirements.txt
```

Run a configured experiment:

```bash
bash scripts/run_experiment.sh configs/pubmedbert_lora_optuna.yaml
```

## Notes on the Included Artifacts

- The notebooks are preserved as working research artifacts.
- Result summaries in `results/multi_seed/` provide the easiest starting point for comparing model families.
- The companion paper for this project is the source of the abstract framing, reported headline metrics, methodological summary, and author attribution reflected here.

## Citation Context

If you use this repository, please cite the companion paper and the prior exaggeration-detection work by Augenstein and Wright \(2021\) that provides the main comparison point discussed above.

# Distilling satire

Study how a small language model learns satire through dataset curation, LoRA fine-tuning and model comparison. Training and evaluation outputs require independent verification.

## Notebook guide

Open these files in Jupyter. Saved cell outputs and execution metadata have been cleared. Review data paths, model downloads and API calls before running.

- [00_project_overview_and_plan_TOPBAND_SUBMITTABLE](notebooks/00_project_overview_and_plan_TOPBAND_SUBMITTABLE.ipynb)
- [01_dataset_generation_and_curation_TOPBAND_SUBMITTABLE](notebooks/01_dataset_generation_and_curation_TOPBAND_SUBMITTABLE.ipynb)
- [02_prepare_finetune_jsonl_10_10_FIXED_SUBMITTABLE](notebooks/02_prepare_finetune_jsonl_10_10_FIXED_SUBMITTABLE.ipynb)
- [03_finetune_tinyllama_lora_10_10_SUBMITTABLE](notebooks/03_finetune_tinyllama_lora_10_10_SUBMITTABLE.ipynb)
- [04_evaluate_and_compare_models_10_10](notebooks/04_evaluate_and_compare_models_10_10.ipynb)
- [05_report_tables_and_figures_10_10](notebooks/05_report_tables_and_figures_10_10.ipynb)

This source selection excludes the original data, credentials and model weights. Some experiments require additional local inputs.

## Running the notebooks

Start with the seed headlines in 00 and review the curated pairs in 01. Use 02 to prepare the three JSONL splits. Check for repeated source headlines across splits before training the LoRA adapter in 03. Compare the base and adapted models on identical held-out headlines in 04. Use 05 for the tables. Teacher generation can incur API costs. Word overlap measures reuse of the source wording and cannot tell whether a headline is funny.

Use a separate environment for this project. Install the main packages with `python -m pip install jupyterlab -r requirements.txt`. Run `python check_example.py` to check `token_overlap_ratio` on small inputs without loading a model or reading the study data. Open the notebooks with `jupyter lab`. Check any installation cells against your hardware before running them.

# Distilling satire

I wanted TinyLlama to turn a news headline into satire with just a few edits. When choosing examples for fine-tuning, I looked for headlines where the original story was still recognisable.

The curation notebook rejects pairs with less than 30% token overlap and sets some near copies aside for review. You’ll need your own headline pairs and a copy of TinyLlama to train the adapter. The fine-tuning results still need to be verified.

## Notebook guide

- [00. Study design](notebooks/00_project_overview_and_plan_TOPBAND_SUBMITTABLE.ipynb)
- [01. Choosing headline pairs](notebooks/01_dataset_generation_and_curation_TOPBAND_SUBMITTABLE.ipynb)
- [02. Preparing the training and evaluation files](notebooks/02_prepare_finetune_jsonl_10_10_FIXED_SUBMITTABLE.ipynb)
- [03. Fine-tuning TinyLlama with LoRA](notebooks/03_finetune_tinyllama_lora_10_10_SUBMITTABLE.ipynb)
- [04. Comparing the original and fine-tuned models](notebooks/04_evaluate_and_compare_models_10_10.ipynb)
- [05. Tables and figures](notebooks/05_report_tables_and_figures_10_10.ipynb)

## Running the notebooks

Start with the seed headlines in 00 and review the curated pairs in 01. Use 02 to prepare the three JSONL splits. Check for repeated source headlines across splits before training the LoRA adapter in 03. Compare the base and adapted models on identical held-out headlines in 04. Use 05 for the tables. Teacher generation can incur API costs. Word overlap measures reuse of the source wording and cannot tell whether a headline is funny.

You can test `token_overlap_ratio` on a few short strings locally, without paying for an API call.

```sh
# In a separate Python environment
python -m pip install jupyterlab -r requirements.txt
python check_example.py
jupyter lab
```

Review the installation cells and model settings before training. The notebooks retain the written analysis without saved outputs or execution counts.

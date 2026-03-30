# LLM Persona Impersonation

A study investigating how well Large Language Models can impersonate an individual based on a dataset of their personal opinions and language style.

## Overview

This project compares three prompting strategies for LLM-based persona impersonation:
- **Zero-Shot Prompting** — baseline, no examples provided
- **Few-Shot Prompting** — 5 fixed Q&A examples as context
- **RAG (Retrieval-Augmented Generation)** — dynamically retrieves the most semantically similar examples

## Results

| Method | Cosine Similarity | ROUGE-1 | Style Consistency |
|---|---|---|---|
| Zero-Shot | 0.4939 | 0.2257 | 0.8734 |
| Few-Shot | **0.6077** | **0.2575** | **0.8890** |
| RAG | 0.5615 | 0.2465 | 0.8869 |

Few-shot prompting achieved the highest semantic similarity (0.61), while all methods showed a performance drop when tested on an unseen persona, confirming persona-specific behavior.

## Tech Stack
- Python, Google Colab
- OpenAI API (GPT-4o-mini)
- Sentence Transformers (all-MiniLM-L6-v2)
- ROUGE Score, Scikit-learn

## Files
- `aditi_phadke_llm_impersonation.ipynb` — full experiment notebook
- `dataset_ap_final.json` — personal Q&A dataset (Aditi)
- `dataset_sm_final.json` — personal Q&A dataset (teammate)
- `results_all.csv` — detailed results for all methods
- `results_summary_teammate.csv` — summary scores on teammate data
- `results_summary_own.csv` — summary scores on own data (generalizability)

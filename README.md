# Multi-Stage RAG for Zero-Shot Chest X-ray Report Generation

An optimized, zero-shot **Sequential Two-Stage Retrieval-Augmented Generation (RAG)** framework that decouples visual feature extraction from diagnostic summarization to generate structured radiology reports. 

By utilizing **RadCLIP** for medical vector embeddings and **BioMistral-7B** for generative clinical text modeling, this architecture eliminates clinical hallucinations without requiring parameter fine-tuning.

---

## Key Features
* **Sequential Two-Stage Architecture:** Separates the cognitive load of the LLM into `Image ➔ Findings` (Stage 1) and `Findings ➔ Impression` (Stage 2).
* **Patient Leakage Prevention:** Adheres strictly to the official MIMIC-CXR patient splits to ensure zero data leakage.
* **Targeted Class Balancing:** Programmatic extraction of an equally distributed subset of cases across all 14 CheXpert pathology categories.
* **Clinical LLM-as-a-Judge:** Utilizes a custom extraction prompt to evaluate clinical accuracy using strict **Macro F1-Scores**, penalizing the omission of rare pathologies.

---

## Architecture Overview

Compared to standard single-pass RAG pipelines, this repository introduces a decoupled workflow:

1. **Unified RAG (Baseline):** The target image vector queries a single ChromaDB database to retrieve full historical reports, attempting to write both sections at once.
2. **Sequential 2-Stage RAG (This Work):**
   * **Stage 1 (Visual):** Target X-ray queries a visual database. The LLM receives historical *Findings* and synthesizes a new visual *Findings* section.
   * **Stage 2 (Diagnostic):** The newly generated *Findings* text is embedded to query a diagnostic database. The LLM receives historical *Impressions* as a stylistic guide and synthesizes the final clinical *Impression*.

---

## Experimental Results

Evaluated on an isolated test set of 1,214 images from the MIMIC-CXR dataset on a single NVIDIA A100 GPU:

| Evaluation Tier | Metric | Score |
| :--- | :--- | :--- |
| **Stage 1: Findings (Lexical)** | ROUGE-1 <br> ROUGE-L <br> BLEU-4 | **0.2867** <br> **0.1803** <br> **0.0232** |
| **Stage 2: Impression (Lexical)** | ROUGE-1 <br> ROUGE-L <br> BLEU-4 | **0.1500** <br> **0.1225** <br> **0.0203** |
| **Clinical Efficacy (LLM-Judge)** | Macro Precision <br> Macro Recall <br> **Macro F1-Score** | **0.1911** <br> **0.2174** <br> **0.1926** |

> **Note:** The Unified Framework baseline suffered complete structural failure (Impression BLEU-4 of 0.0007), proving that separating the visual and diagnostic tasks is essential for zero-shot clinical reasoning.

---

## Prompt Optimization & Guardrails

To eliminate the greedy decoding loops and clinical hallucinations ("Context Bleed") standard in zero-shot medical generation, the following generation parameters and firewall instructions were implemented:

* **Repetition Penalty:** `repetition_penalty=1.15` to resolve deterministic infinite loops.
* **Prompt Firewalls:** Strict constraints explicitly forbidding the model from inventing or copying specific dates, laboratory results, or imaginary histories.


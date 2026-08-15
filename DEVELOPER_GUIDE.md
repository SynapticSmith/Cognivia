# Cognivia: Developer Guide & Tutorial

Welcome to the **Cognivia** developer guide. This document provides a complete, step-by-step tutorial aimed at a developer with zero prior knowledge of the project. It covers the full scope of the project, including its architecture, setup requirements, data augmentation, model fine-tuning, inference, and evaluation.

---

## 1. Project Overview & Architecture

**Cognivia** is an evidence-based artificial intelligence therapist for Cognitive Behavioral Therapy (CBT). The project’s main purpose is to automate the process of:
1. Identifying **Cognitive Distortions** from user statements (e.g., in a psychological consultation context).
2. Generating a professional, empathetic, and structured **Rational Response** based on CBT principles.

### The Pipeline Architecture

The overall pipeline consists of three main stages:

1. **CBT Expert Seed Curation:**
   The base of the model's knowledge comes from the `data/CBT_Cognitive_Triplet_Dataset.xlsx` file. This dataset contains examples formatted as:
   `{"Thought": "...", "Cognitive Distortion": "...", "Rational Response": "..."}`
   These examples were curated from CBT literature and serve as reference seeds.

2. **CBT Cognitive Triplet Dataset Augmentation:**
   To fine-tune a model effectively, a larger dataset is needed. The project leverages an existing dataset, **PsyQA**, and uses large language models (LLMs) to augment it.
   - **Stage 1 (Distortion Identification):** Uses DeepSeek to analyze PsyQA questions and identify their cognitive distortions (`src/identify_distortion.py`).
   - **Stage 2 (Response Generation):** Uses GPT-5 Mini (or equivalent) to generate professional CBT rational responses for these questions (`src/generate_response.py`).

3. **Task-oriented LoRA Fine-tuning & Inference:**
   The augmented dataset is used to fine-tune an LLM (such as Qwen2.5-7B-Instruct) using LoRA (Low-Rank Adaptation). The project provides scripts for running inference with the fine-tuned model (`src/fine-tuned_model_generate.py`).

4. **Evaluation:**
   The output of the fine-tuned model is evaluated using multiple criteria, including NLP metrics (like BLEU, ROUGE, and GLUE) and custom cognitive evaluation metrics (`src/evaluation_with_NLP.py`, `src/evaluate_with_existing_criteria.py`, `src/evaluation_with_CogEval_criteria.py`).

---

## 2. Setup Requirements

### 2.1. Clone the Repository
Start by getting the source code:
```bash
git clone https://github.com/SNOWTEAM2023/Cognivia.git
cd Cognivia
```

### 2.2. Install Dependencies
Make sure you have Python installed. The project requires several packages, such as `pandas`, `requests`, `openai`, `openpyxl`, `nltk`, `rouge_score`, `sacrebleu`, and `scikit-learn`.
```bash
pip install -r requirements.txt
```

### 2.3. Prepare the Dataset
The core augmentation pipeline relies on the **PsyQA** dataset. Due to usage policies, the raw PsyQA data is not included in the repository.
1. Download the PsyQA dataset from its official source.
2. Ensure you have an Excel file containing user questions, and update the script paths to point to this file (typically named `questions.xlsx`).

### 2.4. API Keys Configuration
The project relies on external APIs (OpenAI, DeepSeek, SiliconFlow). You must obtain API keys for these services and configure them in the source code where placeholders like `api_key = "your_deepseek_api"` or `os.getenv("YOUR_OPENAI_API")` exist.

---

## 3. Step-by-Step Tutorial

### Step 3.1: Data Augmentation - Identifying Cognitive Distortions
**Script:** `src/identify_distortion.py`

**Purpose:** This script takes user questions (from PsyQA) and uses DeepSeek to identify the type of cognitive distortion present in the thought.

**How it works:**
1. It loads the base `CBT_Cognitive_Triplet_Dataset.xlsx` to build a "few-shot" prompt (giving the LLM examples of what to look for).
2. It sends batches of questions to the DeepSeek API.
3. The DeepSeek API returns the identified cognitive distortions.
4. The output is saved to `src/distortion.xlsx`.

**Developer Instructions:**
1. Open `src/identify_distortion.py`.
2. Locate `api_key="your_deepseek_api"` and replace it with your DeepSeek API key.
3. Ensure the input file `questions.xlsx` exists in the expected directory.
4. Run the script:
   ```bash
   python src/identify_distortion.py
   ```

### Step 3.2: Data Augmentation - Generating Rational Responses
**Script:** `src/generate_response.py`

**Purpose:** This script takes the `Thought` and `Cognitive Distortion` (output from Step 3.1) and generates a structured, five-paragraph empathetic response.

**How it works:**
1. It reads `distortion.xlsx` (generated in the previous step).
2. It samples reference examples from `CBT_Cognitive_Triplet_Dataset.xlsx`.
3. It constructs a prompt instructing the LLM (GPT-5 Mini or equivalent) to act as a CBT psychologist and generate a response without section headers, following strict relational boundary integrities.
4. It calls the OpenAI API to generate the responses.
5. The result is saved to `src/response.xlsx`, forming your "Augmented CBT Cognitive Triplet Dataset".

**Developer Instructions:**
1. Set the `YOUR_OPENAI_API` environment variable, or edit `src/generate_response.py` to include your OpenAI API key directly.
2. Run the script:
   ```bash
   python src/generate_response.py
   ```

### Step 3.3: Model Fine-Tuning
The `response.xlsx` generated in step 3.2 must be converted into standard conversational JSONL formats (e.g., `{"user": "...", "assistant": "..."}`) depending on the fine-tuning framework you are using.
The repository does not contain the exact fine-tuning script, as fine-tuning is performed on platforms like Silicon Flow or Aliyun Model Studio using LoRA. The outcome of this step is a fine-tuned LoRA adapter on top of a model like Qwen2.5-7B-Instruct.

### Step 3.4: Inference with Fine-Tuned Model
**Script:** `src/fine-tuned_model_generate.py`

**Purpose:** Once the model is fine-tuned, this script runs the fine-tuned model over a test dataset to generate CBT responses.

**How it works:**
1. It reads a test dataset (`test.xlsx`).
2. It connects to the SiliconFlow API, calling the specific `FINE_TUNED_MODEL_ID`.
3. It saves the responses alongside the original thoughts into `Cognivia_response.xlsx` (or `src/Cognivia_response.xlsx`).

**Developer Instructions:**
1. Open `src/fine-tuned_model_generate.py`.
2. Replace `api_key = "your_siliconflow_api"` with your SiliconFlow API key.
3. Ensure the `INPUT_FILE` path correctly points to your test dataset.
4. Run the script:
   ```bash
   python src/fine-tuned_model_generate.py
   ```

### Step 3.5: Evaluation
After generating responses with your fine-tuned model, you need to evaluate the quality of the outputs. The project offers three distinct evaluation methods.

#### A. NLP Metrics Evaluation
**Script:** `src/evaluation_with_NLP.py`
This script compares the model's generated responses (`Cognivia_response.xlsx` or `Cogvinia_response.xlsx`) against a set of reference answers (`test.xlsx`). It calculates ROUGE, BLEU, and a custom semantic similarity GLUE score.
**Instructions:**
```bash
python src/evaluation_with_NLP.py
```
*Note: Ensure the file paths and column names in the script match your actual output files.*

#### B. Existing Criteria Evaluation (LLM-as-a-Judge)
**Script:** `src/evaluate_with_existing_criteria.py`
This script uses an LLM to evaluate the generated responses. It scores the outputs on a 0-10 scale for specific metrics: Relevance, CBT Structure, and Helpfulness.
**Instructions:**
```bash
python src/evaluate_with_existing_criteria.py
```

#### C. CogEval Criteria Evaluation
**Script:** `src/evaluation_with_CogEval_criteria.py`
Similar to the script above, this evaluates outputs, but specifically focuses on the custom "CogEval" criteria designed by the authors (as mentioned in the README: Semantic Fidelity, Robustness, Deployment Feasibility, Relational Boundary Integrity).
**Instructions:**
```bash
python src/evaluation_with_CogEval_criteria.py
```

---

## 4. Summary Workflow

If you are a developer looking to reproduce the entire pipeline end-to-end, your workflow looks like this:

1. **Setup:** Install dependencies and obtain PsyQA `questions.xlsx`.
2. **Augment:** Run `identify_distortion.py`, then `generate_response.py`.
3. **Format & Train:** Format the augmented data to JSONL and fine-tune your model via your chosen platform.
4. **Generate:** Run `fine-tuned_model_generate.py` on a test set.
5. **Evaluate:** Run `evaluation_with_NLP.py`, `evaluate_with_existing_criteria.py`, and `evaluation_with_CogEval_criteria.py` on the outputs.

Welcome to Cognivia!

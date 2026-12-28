# Week 11 – LLM Sampling Strategies: Temperature, Top-K and Top-P

## 1. Overview

This practical explores different Large Language Model (LLM) sampling strategies and investigates how decoding parameters influence response generation, output diversity, and answer quality.

The experiment uses **Qwen2.5-0.5B-Instruct** to compare Greedy Decoding, Temperature Sampling, Top-K Sampling, and Top-P (Nucleus) Sampling.

## 2. Objectives

- Understand different LLM decoding and sampling strategies.
- Explore the effect of temperature on generated responses.
- Implement Top-K and Top-P sampling.
- Compare deterministic and probabilistic text generation.
- Evaluate generated answers using a Golden Question Set.
- Analyze hallucinations and other response-quality issues.
- Visualize sampling performance using a comparison graph.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Implementation |
| PyTorch | Deep learning framework |
| Hugging Face Transformers | Loading and running the LLM |
| Qwen2.5-0.5B-Instruct | Language model |
| Pandas | Result analysis |
| Matplotlib | Visualization |
| FastAPI | Interactive web application |

## 4. Sampling Strategies

### Greedy Decoding
Selects the token with the highest probability at every generation step.

### Temperature Sampling
Controls the randomness of token selection.
- Low temperature produces more predictable responses.
- High temperature produces more diverse responses.

### Top-K Sampling
Restricts token selection to the K most probable tokens.

### Top-P Sampling
Selects tokens from the smallest group whose cumulative probability reaches the specified threshold.

## 5. Project Structure

```text
Week 11/
│
├── app.py
├── evalkit.py
├── golden.json
├── requirements.txt
├── sweep.py
├── review.py
│
├── static/
│   └── index.html
│
├── results/
│
├── sweep_raw.csv
├── sweep_summary.csv
└── pass_rate.png
```

## 6. Implementation

### Step 1: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 2: Run the Sampling Experiment

```bash
python sweep.py --quick
```

The quick experiment evaluates five questions using five sampling configurations.

### Step 3: Analyze Results

The experiment generates:

- `sweep_raw.csv` – Individual generated answers and automatic evaluation labels.
- `sweep_summary.csv` – Aggregated sampling performance.
- `pass_rate.png` – Graph comparing pass rates.

### Step 4: Manual Review

Open `sweep_raw.csv` and use the `reviewed_label` column to manually verify the automatic evaluation labels.

Run:

```bash
python review.py
```

### Step 5: Launch Interactive Application

```bash
uvicorn app:app --reload --host 127.0.0.1 --port 8001
```

Open the application:

```text
http://127.0.0.1:8001
```

The interactive interface allows users to experiment with temperature, Top-K, Top-P, and greedy decoding.

## 7. Experimental Results

The quick experiment produced the following results:

| Sampling Configuration | Pass Rate |
|---|---:|
| Greedy | 100% |
| Temperature = 0.3 | 90% |
| Temperature = 1.2 | 60% |
| Temperature = 1.2, Top-K = 10 | 80% |
| Temperature = 1.2, Top-P = 0.9 | 60% |

**Observations:**

- Greedy decoding achieved the highest pass rate in this quick experiment.
- Lower temperature produced more consistent answers.
- Higher temperature increased response variability and hallucinations.
- Top-K sampling improved the pass rate compared with temperature-only sampling at 1.2.
- Top-P sampling produced varied responses and demonstrated the effect of nucleus sampling.

*Note: These results are from the quick experiment and are not a complete evaluation of the model.*

## 8. Evaluation Categories

The evaluation system uses the following labels:

- `correct`
- `hallucination`
- `over_confidence`
- `missed_refusal`
- `unhelpful_refusal`
- `verbosity`
- `language_gap`

## 9. Interactive Application

The FastAPI application provides:

- Model-based next-token probability visualization.
- Adjustable temperature, Top-K, and Top-P parameters.
- Greedy decoding option.
- Generation of multiple responses using different seeds.
- Interactive comparison of generated outputs.

## 10. Conclusion

This practical demonstrates how different sampling strategies influence LLM response generation and quality.

The experimental results show that decoding parameters significantly affect response consistency, diversity, and factual reliability. Greedy decoding achieved the highest pass rate in the quick experiment, while Top-K and Top-P demonstrated different approaches to controlling randomness.

The practical provides hands-on experience with LLM inference, sampling strategies, automated evaluation, result analysis, and interactive model experimentation.


# Week 9 – BERT vs GPT-2: Real Attention Visualization

## Overview
This practical focuses on extracting and visualizing actual attention weights from pretrained Transformer models using PyTorch and Hugging Face Transformers. It compares BERT and GPT-2 to understand how different attention mechanisms process input tokens.

The experiment generates attention heatmaps to visualize the relationships between tokens and understand the difference between bidirectional attention and causal attention.

## Objectives
- Understand the attention mechanism in Transformer models.
- Load pretrained BERT and GPT-2 models.
- Extract actual attention weights from the models.
- Convert input sentences into tokens using pretrained tokenizers.
- Visualize attention weights using heatmaps.
- Compare bidirectional attention in BERT with causal attention in GPT-2.
- Understand how different attention heads capture token relationships.

## Technologies Used
- Python
- PyTorch
- Hugging Face Transformers
- Matplotlib
- Seaborn
- Jupyter Notebook

## Models Used

| Model | Model Name | Attention Type |
|---|---|---|
| BERT | bert-base-uncased | Bidirectional Attention |
| GPT-2 | gpt2 | Causal (Autoregressive) Attention |

## Project Structure
```text
Week 9/
│
├── Week_9_Gen_AI.ipynb
└── README.md
```

## Implementation

1. Install the required libraries: PyTorch, Transformers, Matplotlib, and Seaborn.
2. Import the required Python libraries.
3. Load the pretrained BERT and GPT-2 tokenizers and models.
4. Set the models to evaluation mode.
5. Accept a sentence as input from the user.
6. Tokenize the input sentence using both tokenizers.
7. Extract attention weights using `output_attentions=True`.
8. Select the final Transformer layer and the first attention head.
9. Convert the attention weights into numerical arrays.
10. Visualize the attention weights using Seaborn heatmaps.
11. Compare the attention patterns of BERT and GPT-2.

## Execution

Install the required dependencies:

```bash
pip install torch transformers matplotlib seaborn
```

Open the Jupyter Notebook:

```text
Week_9_Gen_AI.ipynb
```

Execute all notebook cells in sequence.

Enter a sentence when prompted. The notebook loads both models, extracts their attention weights, displays token information, and generates attention heatmaps.

## Attention Visualization

The experiment generates two heatmaps:

### BERT Attention Heatmap
- Uses bidirectional attention.
- Each token can attend to tokens on both its left and right sides.
- Visualizes relationships between tokens using attention weights.

### GPT-2 Attention Heatmap
- Uses causal attention.
- Each token can attend only to previous tokens and itself.
- Future tokens are masked during attention computation.

## Sample Execution Results

For the input sentence:

`What is ML?`

The notebook produced the following tokenization:

**BERT tokens:**
```text
['[CLS]', 'what', 'is', 'ml', '?', '[SEP]']
```

**GPT-2 tokens:**
```text
['What', 'Ġis', 'ĠML', '?']
```

**Attention tensor shapes:**

| Model | Attention Shape |
|---|---|
| BERT | (12, 6, 6) |
| GPT-2 | (12, 4, 4) |

These dimensions represent the number of attention heads, sequence length, and sequence length respectively.

## Key Concepts Covered
- Transformer attention mechanism
- Bidirectional attention
- Causal attention
- Attention weights
- Attention heads
- Tokenization
- Pretrained Transformer models
- Attention heatmaps
- PyTorch
- Hugging Face Transformers

## Expected Outcome
Successfully extract and visualize actual attention weights from BERT and GPT-2, generate attention heatmaps, and understand the differences between bidirectional and causal attention mechanisms.

## Key Learnings
- Understanding how Transformer models process token relationships.
- Extracting attention matrices from pretrained models.
- Visualizing attention patterns using heatmaps.
- Comparing BERT and GPT-2 attention mechanisms.
- Understanding the role of different attention heads.

## Observations
1. BERT can attend to tokens on both sides.
2. GPT-2 can attend only to previous tokens and itself.
3. Each attention row contains weights that sum to approximately 1.
4. Different attention heads can learn different patterns.

# Week 8 – Scaled Dot-Product Attention and Multi-Head Attention Using PyTorch

## Overview
This practical focuses on implementing Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch. It demonstrates how Query, Key, and Value matrices are used to calculate attention scores, generate attention weights, and produce attention outputs. It also explores how multiple attention heads work together to capture different relationships between input tokens.

## Objectives
- Understand the working principle of Scaled Dot-Product Attention.
- Implement Query, Key, and Value operations using PyTorch.
- Calculate attention scores using matrix multiplication.
- Apply scaling using the square root of the key dimension.
- Convert attention scores into attention weights using Softmax.
- Understand and implement causal masking.
- Implement Multi-Head Attention using PyTorch.
- Observe attention weights and output tensor dimensions.

## Technologies Used
- Python
- PyTorch
- Visual Studio Code

## Project Structure
```text
Week 8/
│
├── main.py
├── requirements.txt
└── README.md
```

## Concepts Implemented

### 1. Scaled Dot-Product Attention
Scaled Dot-Product Attention calculates the relationship between Query (Q) and Key (K) matrices and uses the resulting attention weights to combine the Value (V) matrix.

The formula is:

Attention(Q, K, V) = Softmax(QKᵀ / √dₖ)V

Where:
- Q represents Query.
- K represents Key.
- V represents Value.
- dₖ represents the dimension of the Key vectors.
- Softmax converts attention scores into normalized weights.

### 2. Causal Masking
Causal masking prevents a token from attending to future tokens. The implementation uses an upper-triangular mask to hide future positions when causal attention is enabled.

### 3. Multi-Head Attention
Multi-Head Attention divides the Query, Key, and Value representations into multiple attention heads. Each head independently performs scaled dot-product attention. The results are then combined and passed through a final linear projection.

## Implementation
1. Import PyTorch and the math library.
2. Define the `scaled_dot_product_attention()` function.
3. Calculate Query-Key similarity using matrix multiplication.
4. Scale the attention scores using the square root of the key dimension.
5. Apply causal masking when required.
6. Calculate attention weights using Softmax.
7. Multiply attention weights with the Value matrix.
8. Create the `MultiHeadAttention` class using PyTorch's `nn.Module`.
9. Implement linear projections for Query, Key, and Value.
10. Split the input into multiple attention heads.
11. Apply Scaled Dot-Product Attention to each head.
12. Combine the attention heads and apply the final output projection.

## Execution

Install the required dependency:

```bash
pip install -r requirements.txt
```

Run the Python program:

```bash
python main.py
```

## Sample Input Dimensions

**Scaled Dot-Product Attention**

- Query shape: (1, 3, 4)
- Key shape: (1, 3, 4)
- Value shape: (1, 3, 4)

**Multi-Head Attention**

- Embedding dimension: 8
- Number of attention heads: 2
- Input shape: (1, 3, 8)

## Expected Output
The program displays:

- Query, Key, and Value tensor shapes.
- Scaled Dot-Product Attention weights.
- Scaled Dot-Product Attention output.
- Multi-Head Attention input shape.
- Number of attention heads.
- Attention weights shape.
- Multi-Head Attention output.
- Final output tensor shape.

Expected tensor shapes:

| Output | Shape |
|---|---|
| Scaled Attention Output | (1, 3, 4) |
| Multi-Head Attention Weights | (1, 2, 3, 3) |
| Multi-Head Attention Output | (1, 3, 8) |

The numerical tensor values may vary because the program uses randomly generated input tensors and randomly initialized model parameters.

## Key Concepts Covered
- Query, Key, and Value matrices
- Matrix multiplication
- Scaled Dot-Product Attention
- Softmax function
- Causal masking
- Attention weights
- Multi-Head Attention
- Linear projections
- Tensor reshaping and transposition
- PyTorch neural network modules

## Expected Outcome
Successfully implement Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch, understand how attention weights are calculated, and observe how multiple attention heads process input representations.

## Key Learnings
- Understanding the mathematical foundation of attention mechanisms.
- Implementing attention calculations using PyTorch.
- Understanding the role of Query, Key, and Value matrices.
- Learning how causal masking prevents access to future tokens.
- Understanding how Multi-Head Attention combines information from multiple attention heads.


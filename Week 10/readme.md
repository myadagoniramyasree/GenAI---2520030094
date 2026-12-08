# Week 10 – Comparison of BERT, GPT-2 and FLAN-T5 Transformer Models

## Overview
This practical focuses on comparing three different Transformer architectures: BERT, GPT-2, and FLAN-T5. Using Hugging Face Transformers, the experiment explores how these models perform different Natural Language Processing (NLP) tasks, including filling in missing words, continuing sentences, and summarizing text.

The practical demonstrates the differences between encoder-only, decoder-only, and encoder-decoder Transformer architectures.

## Objectives
- Understand different Transformer architectures.
- Load pretrained BERT, GPT-2, and FLAN-T5 models.
- Understand encoder-only, decoder-only, and encoder-decoder models.
- Perform missing-word prediction using BERT.
- Generate text using GPT-2.
- Generate text using FLAN-T5.
- Compare the capabilities of different models across NLP tasks.
- Understand the strengths and limitations of each architecture.

## Technologies Used
- Python
- Hugging Face Transformers
- PyTorch
- SentencePiece
- Jupyter Notebook

## Models Used

| Model | Pretrained Model Name | Architecture |
|---|---|---|
| BERT | bert-base-uncased | Encoder-only |
| GPT-2 | gpt2 | Decoder-only |
| FLAN-T5 | google/flan-t5-small | Encoder-Decoder |

## Project Structure
```text
Week 10/
│
├── Week_10_Ge_AI.ipynb
└── README.md
```

## Implementation

### 1. Model Loading
- Import the required classes from Hugging Face Transformers.
- Load the pretrained BERT model using the fill-mask pipeline.
- Load GPT-2 using the text-generation pipeline.
- Load FLAN-T5 using AutoTokenizer and AutoModelForSeq2SeqLM.
- Set up a generation function for FLAN-T5.

### 2. Task A – Fill in the Missing Word

Input sentence:

"The student studied hard for the [MASK]."

- BERT predicts the most likely missing words using its masked language modelling capability.
- GPT-2 continues the sentence through autoregressive text generation.
- FLAN-T5 generates an answer using an instruction-based prompt.

### 3. Task B – Continue the Sentence

Input:

"Artificial Intelligence is transforming education because"

- BERT is not designed for open-ended text generation.
- GPT-2 generates a continuation using text-generation sampling.
- FLAN-T5 generates a continuation using an instruction-based prompt.

### 4. Task C – Summarization

Input paragraph:

"Artificial Intelligence helps teachers prepare learning materials, assess student performance, provide personalized feedback, and support students with different learning needs."

- BERT is not a standard text summarization generator.
- GPT-2 attempts summarization using a text-generation prompt.
- FLAN-T5 generates a summary using its instruction-following capability.

## Execution

Install the required libraries:

```bash
pip install transformers sentencepiece
```

Open the Jupyter Notebook:

```text
Week_10_Ge_AI.ipynb
```

Execute all cells sequentially.

The notebook downloads the pretrained models, performs all three NLP tasks, and displays the generated outputs.

## Sample Execution Results

### Task A – Fill in the Missing Word

BERT top predictions from the recorded execution:

| Predicted Word | Score |
|---|---:|
| exam | 0.1257 |
| job | 0.0739 |
| exams | 0.0510 |
| day | 0.0324 |
| test | 0.0231 |

GPT-2 generated a sentence continuation, while FLAN-T5 returned:

`student`

### Task B – Continue the Sentence

GPT-2 and FLAN-T5 generated sentence continuations based on the given prompt.

BERT was identified as unsuitable for open-ended text generation in this experiment.

### Task C – Summarization

GPT-2 and FLAN-T5 generated responses to the summarization prompt. BERT was identified as not being a standard summarization generator.

The generated text can vary depending on model generation settings and execution.

## Comparison of Transformer Architectures

| Feature | BERT | GPT-2 | FLAN-T5 |
|---|---|---|---|
| Architecture | Encoder-only | Decoder-only | Encoder-Decoder |
| Main capability | Language understanding | Text generation | Instruction-based text generation |
| Attention | Bidirectional | Causal | Encoder-decoder attention |
| Missing-word prediction | Yes | Not directly | Yes, through prompting |
| Sentence continuation | Not designed for it | Yes | Yes |
| Summarization | Not a standard generator | Can attempt it | Supports it |

## Key Concepts Covered
- Transformer architectures
- Encoder-only models
- Decoder-only models
- Encoder-decoder models
- Masked Language Modelling
- Autoregressive text generation
- Instruction-based generation
- Text continuation
- Text summarization
- Hugging Face Pipelines
- Pretrained language models

## Expected Outcome
Successfully load and compare BERT, GPT-2, and FLAN-T5 using Hugging Face Transformers and understand how different Transformer architectures perform missing-word prediction, sentence continuation, and summarization tasks.

## Key Learnings
- Understanding the differences between Transformer architectures.
- Using pretrained models through Hugging Face Transformers.
- Performing masked word prediction with BERT.
- Generating text using GPT-2.
- Performing instruction-based generation with FLAN-T5.
- Comparing model capabilities across different NLP tasks.

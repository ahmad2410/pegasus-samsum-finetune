# Pegasus Fine-tuning on SAMSum

## Overview

This project demonstrates fine-tuning the **Google Pegasus model (`pegasus-cnn_dailymail`)** for **dialogue summarization** using the **SAMSum dataset**. Dialogue summarization is an important NLP task that converts conversations into concise summaries, useful in customer support, chatbots, meeting notes, and more.

With this work, we adapt a strong pretrained summarization model to perform well on conversational data, which is significantly different from news articles Pegasus was originally trained on.

---

## Key Features

- **Preprocessing & Tokenization:** Converts raw dialogues and summaries into model-ready inputs using Hugging Face `Tokenizer`.
- **Custom Dataset Handling:** Uses the SAMSum dataset, split into training, validation, and test sets.
- **Model Fine-Tuning:** Sets up Hugging Face `Trainer` for efficient fine-tuning of Pegasus on small to moderate GPU memory.
- **Evaluation with ROUGE:** Measures summarization quality with ROUGE-1, ROUGE-2, ROUGE-L, and ROUGE-Lsum metrics.
- **Memory-Efficient Training:** Uses techniques like gradient accumulation and mixed precision (`fp16`) to avoid GPU out-of-memory errors.

---

## Getting Started

### Requirements

Install the required Python packages:

```bash
pip install -r requirements.txt

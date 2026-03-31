# Hindi News Summarizer

A fine-tuned Gemma 2B model for Hindi text summarization using QLoRA on a consumer GPU.

## Demo

![Hindi News Summarizer Demo](screenshot.png)

## What it does

Takes a Hindi article as input and generates a short 2-3 sentence summary in Hindi.

## Tech Stack

- Base model: google/gemma-2b-it
- Fine-tuning method: QLoRA (4-bit quantization)
- Libraries: HuggingFace Transformers, PEFT, TRL 0.24.0
- Hardware: NVIDIA RTX 3050 4GB
- UI: Gradio

## Results

| Metric  | Score |
|---------|-------|
| ROUGE-1 | 0.107 |
| ROUGE-2 | 0.000 |
| ROUGE-L | 0.107 |

## Setup
```bash
pip install -r requirements.txt
```

## How to Run

1. Create a `.env` file and add your HuggingFace token:
```
HF_TOKEN=your_token_here
```
2. Open `hindi_summarization.ipynb` in VS Code
3. Run all cells
4. Gradio demo launches at `http://localhost:7860`

## Model

The trained model is available on HuggingFace:
[hindi-summarizer-gemma2b](https://huggingface.co/jon-snow01/hindi-summarizer-gemma2b)

## Limitations

- Trained on small synthetic dataset — may show language drift on unseen topics
- Larger training corpus like XL-Sum would improve output quality significantly
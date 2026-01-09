# CLIP Implementation Study

A personal learning project exploring **[OpenAI's CLIP](https://github.com/openai/CLIP)** (Contrastive Language-Image Pre-Training) architecture and implementation.

## Purpose

This repository is a hands-on study of how CLIP works internally:
- Understanding the model architecture (Vision Transformer + Text Transformer)
- Learning how BPE tokenization is implemented
- Exploring contrastive learning between images and text
- Studying the preprocessing and inference pipeline

## Project Structure

```
clip_openai/
├── clip/
│   ├── clip.py               # Main module: model loading, tokenization
│   ├── model.py              # CLIP architecture (ViT, ResNet, Transformer)
│   ├── simple_tokenizer.py   # Byte-level BPE tokenizer
│   └── bpe_simple_vocab_16e6.txt.gz
├── notebooks/                # Experiments and visualizations
└── main.py
```

## What I'm Learning

| Component | Concepts |
|-----------|----------|
| `model.py` | Vision encoders (ResNet/ViT), text encoder, attention mechanisms |
| `simple_tokenizer.py` | Byte-level BPE, vocabulary handling, regex patterns |
| `clip.py` | Model weight loading, image preprocessing, feature extraction |

## References

- **Original Repo**: [github.com/openai/CLIP](https://github.com/openai/CLIP)
- **Paper**: [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020)
- **Blog**: [openai.com/blog/clip](https://openai.com/blog/clip/)

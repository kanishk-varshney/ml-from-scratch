# ml-from-scratch

Modern deep learning techniques, implemented from scratch to aid understanding. One notebook per topic.

```bash
uv sync && uv run jupyter lab     # local, Apple MPS. ☁️ = needs Colab CUDA.
```

| #  | Topic | Run |
|----|-------|-----|
| 01 | Tokenization (BPE) | 💻 |
| 02 | Embeddings | 💻 |
| 03 | Embedding Visualization | 💻 |
| 04 | Self-Attention | 💻 |
| 05 | Multi-Head Attention | 💻 |
| 06 | Positional Encoding / RoPE | 💻 |
| 07 | Transformer Block → tiny GPT | 💻 |
| 08 | Decoder vs Encoder | 💻 |
| 09 | Attention Visualization | 💻 |
| 10 | ViT Patch Embeddings | ☁️ |
| 11 | Masked Autoencoders (MAE) | ☁️ |
| 12 | Self-Supervised (DINO/MAE) | ☁️ |
| 13 | Contrastive Learning (CLIP) | ☁️ |
| 14 | Cross-Attention | 💻 |
| 15 | Vector Retrieval / Search | 💻 |
| 16 | RAG Systems | 💻 |
| 17 | LoRA / PEFT | ☁️ |
| 18 | FlashAttention | ☁️ CUDA-only |
| 19 | Interpretability | 💻 |
| 20 | Competitions / Real Tasks | ☁️ |
| 21 | Decoding & Sampling + KV cache | 💻 |
| 22 | Training & Normalization mechanics | 💻 |
| 23 | Alignment: SFT → DPO | ☁️ |

Per-topic libs added as I go. Use `uv add <pkg>` to install topic-specific packages. 21–23 are optional extensions.

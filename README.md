## mini-gpt-hindi
A small decoder-only transformer (GPT-style) built from scratch in PyTorch
and trained on Hindi Wikipedia text. The goal is to understand how each part
works and to measure what changes when I change one thing at a time.

## What I built
- Character-level tokenizer for Hindi (Devanagari)
- Bigram baseline
- Causal self-attention, multi-head attention, feed-forward layer,
  residual connections, LayerNorm
- Training and evaluation loop with a train/validation split

## Data
- First 2,000 articles of Hindi Wikipedia, 3 million characters used
- Cleaned to Devanagari plus basic punctuation and digits, which reduced
  the vocabulary from 1,074 to 114 characters
- Trade-off: this removed English letters, so some quotes/names are missing

## Results so far
| Model | Params | Train loss | Val loss |
|---|---|---|---|
| Bigram | 13k | 2.63 | 2.68 |
| Transformer (4 heads, 2 layers) | 118,514 | 1.98 | 2.09 |

Adding attention lowered validation loss by about 0.6.

## Ablations (in progress)
- [x] 1 head vs 4 heads, LayerNorm on/off (table to add)
- [ ] Learned position embeddings vs RoPE
- [ ] Character vs byte vs BPE tokenizer
- [ ] LayerNorm vs RMSNorm
- [ ] KV cache speedup
- [ ] Attention heatmap dashboard

## What I learned / what went wrong
[yours] Write 3-4 honest sentences: what confused you, one mistake you made
(for example, the session reset and variables disappeared), and what you
understood after fixing it.

## How to run
1. Open the notebook in Google Colab and choose a T4 GPU.
2. Run all cells from the top.

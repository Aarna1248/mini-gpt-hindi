# mini-gpt-hindi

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
- First 2,000 articles of Hindi Wikipedia (about 11.3M characters)
- Cleaned to Devanagari plus basic punctuation and digits. This reduced the
  vocabulary from 1,074 to 122 characters (114 in the 3M-character subset
  used for training)
- Trade-off: this removed English letters, so some quotes and names are missing
- Split: 90% train, 10% validation

## Models and training
| | Bigram | Transformer |
|---|---|---|
| Context length | 8 | 64 |
| Layers / heads | none | 2 layers, 4 heads |
| Embedding size | n/a | 64 |
| Parameters | about 13k | 118,514 |
| Steps / learning rate | 3000 / 1e-2 | 3000 / 1e-3 |

Batch size 32, AdamW optimiser, T4 GPU on Colab.

## Results so far
| Model | Train loss | Val loss |
|---|---|---|
| Bigram | 2.63 | 2.68 |
| Transformer | 1.98 | 2.09 |

The transformer reached about 0.6 lower validation loss. The two models differ
in several ways (context length, depth, feed-forward layer, parameter count),
so this is not a clean test of attention alone. The ablations below are meant
to separate these effects.

## Ablations (in progress)
- [ ] 1 head vs 4 heads, LayerNorm on/off
- [ ] Learned position embeddings vs RoPE
- [ ] Character vs byte vs BPE tokenizer
- [ ] LayerNorm vs RMSNorm
- [ ] KV cache speedup
- [ ] Attention heatmap dashboard

## What I learned / what went wrong
(Write 3-4 sentences in your own words here before committing.)

## Limitations
- Small model and short training, and each experiment is run once
- Generated text looks like Hindi but is not fluent

## How to run
1. Open `mini_gpt_hindi.ipynb` in Google Colab.
2. Runtime, then Change runtime type, then T4 GPU.
3. Runtime, then Run all. The Hindi Wikipedia data downloads automatically.

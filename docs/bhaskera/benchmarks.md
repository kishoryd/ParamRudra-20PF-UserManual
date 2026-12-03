---
icon: material/speedometer
---

# Benchmarks on PARAM Rudra

## Introduction


All combinations of **5 models × 5 strategies × 5 node counts (8, 16, 32, 64, 128)** were run on
PARAM Rudra in November 2026:

!!! info "How these numbers were measured"
    - Each run trains for 10 steps with LoRA, then evaluates once on about 256 held-out
      conversations. Sequence length 4096, 2 × A100 80 GB per node.
    - **Time to train** is projected for **one pass over a 1.24-billion-token training set**
      from the measured speed over steps 3–10; startup (5–20 min) is excluded.
    - **MFU** is the share of the GPUs' peak bf16 maths speed spent on model work. For MoE
      models it counts only the active parameters.
    - Runs hit by a faulty GPU, node or network were rerun automatically; the tables show the
      successful attempt.
    - \* At least one step of this run took more than 1.5× its median step time (a slow node or
      network hiccup). Slow steps are included in the numbers.
    - The training data was a 528,450-conversation ChatML instruction dataset (1.24 B real tokens);
      evaluation used a separate 3,000-conversation set.

## Fastest setup per model (128 nodes, 256 GPUs)

| Model | Strategy | Tokens / s | MFU | Time to train | Eval accuracy |
|---|---|---|---|---|---|
| Qwen3-14B | QLoRA + DDP | 424,899 | 34.4% | 49 min | 65.5% |
| Qwen3-30B-A3B (MoE) | Pipeline | 386,473 | 7.7% | 53 min | 67.1% |
| Llama-3.3-70B | QLoRA + DDP | 103,481 | 38.8% | 3.3 h | 62.8% |
| Mistral-Large-123B | QLoRA + DDP | 57,457 | 37.3% | 6.4 h | 71.9% |
| Qwen3-235B-A22B (MoE) | Pipeline | 80,110\* | 9.9% | 4.3 h | 68.0% |

## Scaling with node count

Each cell is **time to train one epoch (MFU)**. "Out of memory" means the model does not fit
that strategy on 80 GB GPUs.

### Qwen3-14B

| Strategy | 8 nodes | 16 nodes | 32 nodes | 64 nodes | 128 nodes | Peak GPU memory |
|---|---|---|---|---|---|---|
| DDP | 14.1 h (31.6%) | 7.2 h (31.1%) | 3.6 h (30.9%) | 1.8 h (30.4%) | 54 min (31.1%) | 32 / 80 GB |
| QLoRA + DDP | 12.5 h (35.5%) | 6.3 h (35.4%) | 3.2 h (35.2%) | 1.8 h (30.9%)\* | 49 min (34.4%) | 16 / 80 GB |
| Pipeline | 19.1 h (23.2%) | 9.6 h (23.2%) | 4.8 h (23.3%) | 2.4 h (23.1%) | 1.2 h (22.9%) | 16 / 80 GB |
| HSDP | 34.8 h (12.8%) | 18.1 h (12.3%) | 18.6 h (6.0%)\* | 4.5 h (12.2%) | 3.7 h (7.6%) | 24 / 80 GB |
| FSDP | 37.7 h (11.8%) | 20.3 h (11.0%) | 14.3 h (7.8%) | 8.8 h (6.8%) | 5.9 h (4.7%) | 10 / 80 GB |

### Qwen3-30B-A3B (MoE)

| Strategy | 8 nodes | 16 nodes | 32 nodes | 64 nodes | 128 nodes | Peak GPU memory |
|---|---|---|---|---|---|---|
| DDP | 3.1 days (1.5%) | 37.8 h (1.4%) | 20.4 h (1.4%) | 10.2 h (1.3%) | 5.2 h (1.3%) | 61 / 80 GB |
| QLoRA + DDP | 2.7 days (1.7%) | 33.0 h (1.7%) | 17.0 h (1.6%) | 10.9 h (1.3%)\* | 4.3 h (1.6%) | 23 / 80 GB |
| Pipeline | 12.3 h (8.9%) | 6.1 h (9.0%) | 3.1 h (8.8%) | 1.6 h (8.7%) | 53 min (7.7%) | 25 / 80 GB |
| HSDP | 6.7 days (0.7%) | 3.7 days (0.6%) | 2.1 days (0.5%) | 29.4 h (0.4%) | 18.6 h (0.4%) | 38 / 80 GB |
| FSDP | 7.7 days (0.6%) | 6.3 days (0.4%)\* | 3.3 days (0.4%) | 2.0 days (0.3%) | 33.4 h (0.2%) | 10 / 80 GB |

### Llama-3.3-70B

| Strategy | 8 nodes | 16 nodes | 32 nodes | 64 nodes | 128 nodes | Peak GPU memory |
|---|---|---|---|---|---|---|
| DDP | out of memory | out of memory | out of memory | out of memory | out of memory | — |
| QLoRA + DDP | 2.2 days (39.1%) | 26.5 h (39.0%) | 13.3 h (38.9%) | 6.6 h (38.9%) | 3.3 h (38.8%) | 55 / 80 GB |
| Pipeline | 2.8 days (31.0%) | 33.7 h (30.6%) | 16.9 h (30.5%) | 8.4 h (30.5%) | 4.6 h (28.1%)\* | 44 / 80 GB |
| HSDP | 7.1 days (12.1%) | 3.6 days (11.9%) | 43.6 h (11.9%) | 22.0 h (11.8%) | 18.3 h (7.0%) | 51 / 80 GB |
| FSDP | 7.7 days (11.5%) | 3.8 days (11.2%) | 46.6 h (11.0%) | 25.7 h (10.7%) | 20.8 h (6.2%) | 19 / 80 GB |

### Mistral-Large-123B

| Strategy | 8 nodes | 16 nodes | 32 nodes | 64 nodes | 128 nodes | Peak GPU memory |
|---|---|---|---|---|---|---|
| DDP | out of memory | out of memory | out of memory | out of memory | out of memory | — |
| QLoRA + DDP | 4.1 days (38.8%) | 2.1 days (38.6%) | 24.9 h (38.6%) | 12.4 h (38.5%) | 6.4 h (37.3%) | 78 / 80 GB |
| Pipeline | 5.2 days (30.8%) | 2.6 days (30.9%) | 31.3 h (30.5%) | 15.5 h (30.8%) | 7.8 h (30.7%) | 50 / 80 GB |
| HSDP | 13.4 days (11.8%) | 6.8 days (11.8%) | 3.4 days (11.8%) | 41.0 h (11.6%) | 35.2 h (6.8%) | 50 / 80 GB |
| FSDP | 14.2 days (11.3%) | 7.0 days (11.5%) | 3.5 days (11.2%) | 44.4 h (10.8%) | 37.9 h (6.3%) | 23 / 80 GB |

### Qwen3-235B-A22B (MoE)

| Strategy | 8 nodes | 16 nodes | 32 nodes | 64 nodes | 128 nodes | Peak GPU memory |
|---|---|---|---|---|---|---|
| DDP | out of memory | out of memory | out of memory | out of memory | out of memory | — |
| QLoRA + DDP | out of memory | out of memory | out of memory | out of memory | out of memory | — |
| Pipeline | 2.6 days (10.9%) | 31.0 h (11.0%) | 17.8 h (9.5%) | 7.8 h (10.8%) | 4.3 h (9.9%)\* | 45 / 80 GB |
| HSDP | 30.4 days (0.9%) | 16.0 days (0.9%) | 9.7 days (0.7%)\* | 6.6 days (0.6%) | 3.6 days (0.5%) | 54 / 80 GB |
| FSDP | 30.7 days (0.9%) | 17.1 days (0.8%) | 12.4 days (0.6%) | 10.0 days (0.4%) | 5.3 days (0.3%) | 29 / 80 GB |

## What the results show

- **QLoRA, DDP and Pipeline scale almost linearly**: doubling the nodes nearly halves the time,
  and MFU stays flat from 8 to 128 nodes. Qwen3-14B with QLoRA goes from 12.5 h on 8 nodes to
  49 min on 128 nodes.
- **For dense 70 B–123 B models, QLoRA + DDP is the fastest** (37–39% MFU), followed by
  Pipeline (28–31%).
- **FSDP and HSDP are 3–4× slower and lose efficiency at 128 nodes** (MFU 5–7%), because they
  move model weights over the network every step.
- **MoE models need the Pipeline strategy.** With other strategies they run at 0.2–1.7% MFU.
- **Accuracy agrees across strategies.** Within each model, eval accuracy differs by about one
  point or less between strategies and node counts, so the choice of strategy is about speed
  and memory, not quality.


## Multimodal models: pictures, video, audio and image classes

Measured in December 2026 with the current code, 10 training steps per run on 2 × A100 80 GB per node.

!!! info "How these numbers were measured"
    - **Qwen3-VL and Qwen2.5-Omni** train a LoRA adapter (rank 16) on the language model with the encoders frozen, the starter configs in
      `configs/multimodal/`, sequence length 2,048 and 2 rows per GPU. Pictures are capped at 1 megapixel; video at 2 frames per second and 16 frames.
    - **Image classifiers** (ViT, DINOv2) are full fine-tunes on Food-101 pictures at 224 × 224, with a fixed number of pictures per GPU for each model;
      pictures per second are measured, not worked out from the batch size.
    - Tokens per second and step time are the median of steps 4 to 10; startup is excluded. MFU counts the language model and the encoder.

### Strategy comparison (5 nodes, 10 A100 80 GB, 10 steps)

Tokens per second over all GPUs (median of steps 4 to 10), with step time, MFU and peak memory per GPU. For image classifiers the tokens are image patches; pictures per second are tokens per second divided by the patches per picture (197 for ViT-B/L, 257 for ViT-H and DINOv2).

| Input | Model | DDP | FSDP2 | HSDP | Best |
|---|---|---|---|---|---|
| Image | Qwen3-VL-2B | 24.4k tok/s · 0.70 s · 13 % · 16 GiB | 6.1k tok/s · 1.76 s · 5 % · 13 GiB | 11.0k tok/s · 1.42 s · 6 % · 15 GiB | DDP |
| Image | Qwen3-VL-8B | 7.9k tok/s · 1.80 s · 23 % · 29 GiB | 2.7k tok/s · 6.41 s · 7 % · 19 GiB | 2.6k tok/s · 4.11 s · 10 % · 26 GiB | DDP |
| Image | Qwen3-VL-32B | 1.8k tok/s · 5.86 s · 30 % · 78 GiB | 454 tok/s · 25.03 s · 7 % · 27 GiB | 746 tok/s · 15.02 s · 12 % · 52 GiB | DDP |
| Image | Qwen3-VL-30B-A3B (MoE) | 1.3k tok/s · 13.46 s · 1 % · 71 GiB | 343 tok/s · 34.51 s · 0 % · 23 GiB | 502 tok/s · 24.85 s · 1 % · 46 GiB | DDP |
| Video | Qwen3-VL-2B | 39.5k tok/s · 0.77 s · 11 % · 16 GiB | 17.4k tok/s · 1.84 s · 5 % · 14 GiB | 21.6k tok/s · 1.48 s · 6 % · 15 GiB | DDP |
| Video | Qwen3-VL-8B | 16.8k tok/s · 1.89 s · 22 % · 30 GiB | 5.2k tok/s · 6.36 s · 7 % · 20 GiB | 7.8k tok/s · 4.22 s · 10 % · 26 GiB | DDP |
| Audio | Qwen2.5-Omni-3B | 7.0k tok/s · 0.75 s · 11 % · 15 GiB | 2.7k tok/s · 2.96 s · 3 % · 9 GiB | 3.9k tok/s · 2.01 s · 4 % · 13 GiB | DDP |
| Audio | Qwen2.5-Omni-7B | 10.5k tok/s · 0.81 s · 24 % · 23 GiB | 1.5k tok/s · 5.53 s · 4 % · 12 GiB | 2.5k tok/s · 3.30 s · 6 % · 19 GiB | DDP |
| Image classes | ViT-Base (86M) | 438.3k tok/s · 0.58 s · 7 % · – | 537.4k tok/s · 0.47 s · 9 % · – | 592.3k tok/s · 0.43 s · 10 % · – | HSDP |
| Image classes | ViT-Large (304M) | 377.0k tok/s · 0.33 s · 22 % · – | 194.6k tok/s · 0.65 s · 11 % · – | 179.0k tok/s · 0.70 s · 10 % · – | DDP |
| Image classes | ViT-Huge (632M) | 131.6k tok/s · 0.62 s · 16 % · – | 87.6k tok/s · 0.94 s · 11 % · – | 68.2k tok/s · 1.21 s · 8 % · – | DDP |
| Image classes | DINOv2-giant (1.1B) | 390.8k tok/s · 1.12 s · 85 % · 22 GiB | 233.9k tok/s · 1.87 s · 51 % · – | 209.8k tok/s · 2.09 s · 46 % · – | DDP |

### Scaling (best strategy, 10 steps)

Rows (or pictures) per second over all GPUs, and in brackets the step time. Each GPU always trains the same batch, so a flat step time means the work grows with the nodes; tokens per second are not compared here because a step's token count depends on which pictures, clips and recordings it drew.

| Input | Model | Strategy | 5 | 8 | 16 | 32 | 64 | 128 |
|---|---|---|---|---|---|---|---|---|
| Image | Qwen3-VL-2B | DDP | 29/s (0.70 s) | 44/s (0.72 s) | 82/s (0.78 s) | 166/s (0.77 s) | 356/s (0.72 s) | 111/s (4.63 s) * |
| Image | Qwen3-VL-8B | DDP | 11/s (1.80 s) | 18/s (1.80 s) | 35/s (1.84 s) | 71/s (1.80 s) | 141/s (1.82 s) | 275/s (1.86 s) |
| Image | Qwen3-VL-32B | DDP | 3/s (5.86 s) | 6/s (5.81 s) | 11/s (5.86 s) | 22/s (5.89 s) | 43/s (5.93 s) | 85/s (6.00 s) |
| Image | Qwen3-VL-30B-A3B (MoE) | HSDP | 1/s (24.85 s) | 1/s (25.56 s) | 1/s (52.04 s) * | 4/s (35.77 s) * | 7/s (37.97 s) * | 12/s (41.00 s) * |
| Video | Qwen3-VL-2B | DDP | 26/s (0.77 s) | 42/s (0.76 s) | 81/s (0.79 s) | 154/s (0.83 s) | 324/s (0.79 s) | 512/s (1.00 s) * |
| Video | Qwen3-VL-8B | DDP | 11/s (1.89 s) | 17/s (1.88 s) | 11/s (5.91 s) * | 67/s (1.92 s) | 127/s (2.01 s) | 264/s (1.94 s) |
| Audio | Qwen2.5-Omni-3B | DDP | 27/s (0.75 s) | 43/s (0.74 s) | 85/s (0.75 s) | 168/s (0.76 s) | 337/s (0.76 s) | 674/s (0.76 s) |
| Audio | Qwen2.5-Omni-7B | DDP | 25/s (0.81 s) | 40/s (0.81 s) | 75/s (0.85 s) | 145/s (0.88 s) | 298/s (0.86 s) | 539/s (0.95 s) |
| Image classes | ViT-Base (86M) | DDP | 2,225/s (0.58 s) | 3,513/s (0.58 s) | 12,345/s (0.33 s) * | 13,760/s (0.60 s) | 23,920/s (0.68 s) | 47,607/s (0.69 s) |
| Image classes | ViT-Large (304M) | DDP | 1,914/s (0.33 s) | 2,944/s (0.35 s) | 2,106/s (0.97 s) * | 7,075/s (0.58 s) * | 12,190/s (0.67 s) * | 19,253/s (0.85 s) * |
| Image classes | ViT-Huge (632M) | DDP | 512/s (0.62 s) | 786/s (0.65 s) | 518/s (1.98 s) * | 1,784/s (1.15 s) * | 2,967/s (1.38 s) * | 3,880/s (2.11 s) * |
| Image classes | DINOv2-giant (1.1B) | DDP | 1,521/s (1.12 s) | 1,465/s (1.86 s) * | 2,783/s (1.96 s) * | 5,498/s (1.99 s) * | 9,496/s (2.30 s) * | 14,391/s (3.03 s) * |

\* the step time is more than 25 % away from the 5-node step time (each GPU trains the same batch, so it should stay flat). Not yet explained; data loading and the network between nodes are the main suspects.

- **DDP is the fastest for every multimodal model that fits on one GPU**, as for text: 2 to 4 times FSDP2, because only the small adapter's gradients
  cross the network. FSDP2 and HSDP use less memory per GPU (Qwen3-VL-32B: 27 GiB instead of 78 GiB) and are the choice when DDP runs out of memory.
- **For most models the step time stays flat up to 128 nodes**, so the work done grows with the nodes. Qwen3-VL-8B goes from 11 to 275 pictures
  per second between 5 and 128 nodes at about 1.8 s a step (169,000 tokens per second at 128 nodes). Qwen3-VL-32B, Qwen3-VL-8B on video and
  both Qwen2.5-Omni models behave the same way.
- **Some runs slowed down at 64 or 128 nodes**: Qwen3-VL-2B on pictures took 4.6 s a step at 128 nodes against 0.7 s at 64, and the image
  classifiers took up to about three times as long per step from 16 nodes up. Small models do little work per step, so any wait for data or for the network
  shows. We have not found the cause yet; for these models, fewer nodes give more for each GPU hour.
- **The mixture-of-experts model (Qwen3-VL-30B-A3B) scales poorly** with every strategy here (MFU about 1 % on 5 nodes, 0.4 % at 128); for it,
  use fewer nodes.
- **DINOv2-giant under DDP** needed a fix first (a part of the model the classifier never uses stopped DDP); the numbers above are from after it.
  The 85 % MFU of its 5-node DDP run is higher than an A100 normally reaches, so treat that one figure with care until it is repeated.

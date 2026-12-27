---
icon: material/star-four-points
---

# Why ExaAI

All numbers on this page were measured on PARAM Rudra.

## Highlights

| Claim | Measurement |
|---|---|
| Scales with nodes | Qwen3-14B QLoRA: 27,463 → 424,899 tokens/s from 8 to 128 nodes (15.5× for 16× nodes); one epoch 12.5 h → 49 min |
| Large models on 80 GB GPUs | Llama-3.3-70B QLoRA peaks at 55 GB per GPU (bf16 weights alone are 141 GB); Qwen3-235B Pipeline at 45 GB |
| Right strategy matters | Qwen3-30B-A3B at 128 nodes: 33.4 h with FSDP, 53 min with Pipeline (38×) |
| Fast MoE experts | Pipeline step: Qwen3-30B-A3B 71.3 → 37.3 s; Qwen3-235B 88.3 → 47.0 s |
| Checks before queueing | Memory estimate within about 15% of the measured peak |

## Optimisation ablation

Qwen3-14B, QLoRA, 5 nodes (10 GPUs), sequence length 4096, 10 steps. One setting changed per row.

| Run | Step time | MFU | Peak memory | Real tokens/s | vs all on |
|---|---|---|---|---|---|
| All on | 4.78 s | 35.4% | 16.0 GB | 17,156 | — |
| Liger Triton kernels off | 5.27 s | 32.1% | 29.9 GB | 15,551 | 10% slower, 1.9× memory |
| Sequence packing off | 4.73 s | 35.8%\* | 16.0 GB | 9,826 | 1.75× slower |
| Flash-attention and packing off | 5.96 s | 28.4% | 16.2 GB | 8,176 | 2.1× slower |

\* MFU counts padding as work; real tokens/s shows the loss.

Effect on one epoch (1.24 B tokens):

| Setup | 8 nodes | 128 nodes |
|---|---|---|
| All on | 12.5 h | 49 min |
| Liger off | 13.8 h | 54 min |
| Packing off | 21.8 h | 1 h 26 min |
| Flash-attention and packing off | 26.2 h | 1 h 43 min |

| Optimisation | What it does |
|---|---|
| Liger Triton kernels | Fused norm, RoPE, SwiGLU and chunked loss; the full vocabulary score table is never stored |
| Sequence packing | Joins short samples into full rows; 42.5% of an unpacked batch was padding |
| Flash-attention 2 | Tiled attention in on-chip memory; enables packing |
| QLoRA | Stores the frozen model in 4 bits: Qwen3-14B 32 → 16 GB per GPU |

!!! note
    Single 10-step runs; treat differences of a few percent as noise.

## Architecture

![ExaAI architecture](../assets/bhaskera-architecture.svg)

| Layer | Role |
|---|---|
| Job scripts | `submit.sh` checks the recipe and picks the partition; `train.sbatch` starts one Ray cluster over InfiniBand |
| Data | Tokenised once into a Parquet cache; each GPU reads its share; packing on the fly |
| Model | Any Hugging Face causal LM, image-text model or image classifier; layers, experts and LoRA targets found automatically |
| Parallelism | QLoRA + DDP, DDP, Pipeline, FSDP2, HSDP; expert parallelism on DDP; context parallelism with every method but Pipeline |
| Training loop | LoRA or full fine-tuning, evaluation, MoE balance loss, checkpoints, one metrics line per step |
| After training | Ray Serve, vLLM, lm-evaluation-harness, judge, registry, export |
| Tracking | Private dashboard, MLflow, Ray Dashboard, GPU charts |

## Who it is for

| Audience | Need |
|---|---|
| Researchers and students | Adapt an open model without writing distributed code |
| Teams with large models | 70B–235B models on 8–128 nodes with known run times |
| New cluster users | Ray, NCCL, InfiniBand and partition limits handled; a web page for everything |

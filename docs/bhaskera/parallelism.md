---
icon: material/sitemap
---

# Choose a parallelism

A strategy decides how the model and the work are divided between GPUs. **QLoRA + DDP** is the default choice; larger models may need one of the others.

## Decision guide

```mermaid
flowchart TD
    A{Fits one GPU<br/>in bf16?} -->|yes| DDP[DDP]
    A -->|no| B{Mixture-of-experts?}
    B -->|no| C{Fits in 4-bit?}
    C -->|yes| Q[QLoRA + DDP]
    C -->|no| P[Pipeline]
    B -->|yes| D{Fits in 4-bit?}
    D -->|yes| Q
    D -->|no| P
    P -.->|nothing else fits| F[FSDP / HSDP]
```

`python -m bhaskera.launcher.recommend` applies these rules to a model and suggests a shipped recipe ([Evaluate, export and serve](export-and-serve.md)).

| Strategy | How it works | Best for | Avoid |
|---|---|---|---|
| DDP | Full model on every GPU; only LoRA updates cross the network | Models up to about 14B dense, Qwen3-30B-A3B | Models over 80 GB |
| QLoRA + DDP | Frozen model in 4-bit | 70B–123B dense, Sarvam-105B | — |
| Pipeline | Layers split into stages across GPUs | Very large models, Qwen3-235B-A22B | Small models |
| FSDP | Weights sharded over all GPUs, gathered every step | Only when nothing else fits | Large node counts without GPUDirect RDMA |
| HSDP | FSDP inside small GPU groups | As FSDP, group within one node | Groups across nodes |

!!! info "Why LoRA strategies scale best"
    DDP, QLoRA and Pipeline send only small adapter updates between nodes. FSDP and HSDP move weights every step; without GPUDirect RDMA this goes through host memory, so MFU drops to 5–7% at 128 nodes.

!!! note "Training all weights"
    The guide above is for LoRA. Training all weights (`lora: enabled: false`, or **The whole model** in the form) needs about 16 bytes per parameter for the weights, gradients and optimizer state, so a model over about 4B does not fit one 80 GB GPU under DDP. Use `strategy: fsdp`, which shares that state over the GPUs. The check before submitting counts it and says how many GPUs are needed.

## Configuration

=== "DDP"

    ```yaml
    training:
      distributed:
        strategy: ddp
    ```

=== "QLoRA + DDP"

    ```yaml
    model:
      quantization: qlora
    training:
      distributed:
        strategy: ddp
    ```

=== "Pipeline"

    ```yaml
    training:
      distributed:
        strategy: pipeline
        pipeline:
          stages: 4              # must divide the GPU count
          microbatches: 16       # more = less idle time
          schedule: 1f1b         # or gpipe
          activation_checkpointing: true
    data:
      runtime_packing: true
    ```

=== "FSDP / HSDP"

    ```yaml
    training:
      distributed:
        strategy: fsdp
        fsdp:
          sharding_strategy: FULL_SHARD     # HYBRID_SHARD for HSDP
          # hsdp_shard_size: 2              # GPUs per group (2 = one node)
    ```

## Expert parallelism

For mixture-of-experts models on DDP. Each GPU in a group holds `1/N` of every layer's experts; tokens move to the GPU holding their expert.

```yaml
training:
  distributed:
    strategy: ddp
    expert_parallel: 2
```

| Requirement | |
|---|---|
| Method | LoRA with frozen experts (not QLoRA, not `lora.include_experts`) |
| Divisibility | `expert_parallel` divides the expert count and the GPU count |

Qwen3-30B-A3B, LoRA, sequence 1,024, 2 × A100, 20 steps:

| | Memory per GPU | Step time | Final eval loss |
|---|---|---|---|
| DDP | 61.6 GB | ~11 s | 1.5848 |
| DDP + `expert_parallel: 2` | 34.6 GB | 4.3–5.2 s | 1.5845 |

Checkpoints, evaluation and resume work with it.

## Context parallelism (experimental)

Splits one long sequence over N GPUs with ring attention, so a sequence N times longer fits.

```yaml
model:
  attn_impl: sdpa
training:
  distributed:
    strategy: ddp
    context_parallel: 2
```

| Requirement | |
|---|---|
| Flag | `BHASKERA_EXPERIMENTAL=1` in the job |
| Models | Dense text models |
| Data | `seq_len` divisible by N; no `runtime_packing` |
| Evaluation | Loss only, no accuracy |
| Attention path | `BHASKERA_CP_IMPL=ring` (default for pieces ≥ 32 tokens) or `allgather` |

Qwen3-14B LoRA, 8,192 tokens, 2 × A100, 12 steps:

| | Memory per GPU | Time per sequence per GPU | Loss |
|---|---|---|---|
| DDP | 54.6 GB | 5.9 s | 6.22 |
| `context_parallel: 2` | 40.9 GB | 12.3 s | 6.25 |

Longer sequences (Qwen3-14B LoRA, 5 nodes, `context_parallel: 2`, short memory tests): 32,768 tokens at 42.7 GB per GPU; 65,536 tokens at 56.7 GB.

!!! tip
    Use context parallelism only when the sequence does not fit otherwise; plain DDP is faster per token.

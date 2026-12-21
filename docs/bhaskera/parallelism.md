---
icon: material/sitemap
---

# Parallelism Strategies


| Strategy | In plain words | Use it for | Avoid when |
|---|---|---|---|
| **DDP** | Every GPU holds the whole model; only the small LoRA updates cross the network | Models that fit one GPU in bf16 (≈ 14 B and below), including Qwen3-30B-A3B (MoE), where it is the fastest | The model is larger than 80 GB |
| **QLoRA + DDP** | The frozen model is stored in 4-bit so it fits one GPU | 70 B–123 B dense models: fastest at scale | MoE models: their stacked experts stay in 16 bits, so it saves little memory; Qwen3-235B does not fit |
| **Pipeline** | Model layers split into stages on different GPUs, like an assembly line | Very large models, and the fastest choice for Qwen3-235B-A22B | Very small models |
| **FSDP** | The model is cut into pieces over all GPUs and fetched every step | Only when nothing else fits | Large node counts on PARAM Rudra |
| **HSDP** | FSDP inside small groups of GPUs | As FSDP; keep a group within one node | Groups spanning nodes (no gain here) |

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
          stages: 4              # GPUs per model copy; must divide the GPU count
          microbatches: 16       # more micro-batches = less idle time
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
          # hsdp_shard_size: 2              # HSDP: GPUs per group (2 = one node)
    ```

!!! info "Why DDP, QLoRA and Pipeline scale best on PARAM Rudra"
    With LoRA the base model is frozen, so DDP, QLoRA and Pipeline only send small adapter
    updates between nodes. FSDP and HSDP instead fetch model weights over the network every
    step. Without GPUDirect RDMA those transfers go through host memory, so FSDP/HSDP efficiency
    drops at 128 nodes (MFU 5–7%).


## Expert parallelism (mixture-of-experts, DDP)

```yaml
training:
  distributed:
    strategy: ddp
    expert_parallel: 2        # groups of 2 GPUs share out the experts of every MoE layer
```

Each GPU of a group keeps half of a layer's experts and tokens travel to the GPU that holds the expert the router chose (an all-to-all, there and back). The experts, which are most of a mixture-of-experts model, take `1/N` of the memory on each GPU. It needs LoRA with frozen experts (not QLoRA, not `lora.include_experts`), a number of experts that `expert_parallel` divides, and a node count whose GPUs it divides. The preflight check on the login node tells you if one of these is wrong.

It gives the same loss and gradients as one process holding every expert (checked on CPU with 2 and 4 processes, and on two GPUs over NCCL). Measured on Qwen3-30B-A3B, LoRA, 20 steps, sequence length 1,024, two A100s on one node:

| | Memory per GPU | Time per step | Final evaluation loss |
|---|---|---|---|
| DDP, all experts on every GPU | 61.6 GB | about 11 s | 1.5848 |
| DDP with `expert_parallel: 2` | 34.6 GB | 4.3 to 5.2 s | 1.5845 |

On two nodes (four GPUs, groups of two) the same run reached about 1,600 tokens per second. Checkpoints, evaluation and resuming work with it. The benchmark tables in this guide do not include expert parallelism, so compare it with plain DDP on your own model.

## Context parallelism (long sequences, DDP), experimental

```yaml
model:
  attn_impl: sdpa
training:
  distributed:
    strategy: ddp
    context_parallel: 2       # one sequence is cut into 2 pieces over 2 GPUs
```

Set `BHASKERA_EXPERIMENTAL=1` in the job to use it. Ring attention over a group of GPUs lets a sequence N times longer fit. The group takes turns on each member's batch, so tokens per step stay as without it while activation and logits memory fall to `1/N`. Dense text models only, `data.seq_len` divisible by `N`, no `runtime_packing`; evaluation reports the loss but not the accuracy.

Two attention paths: PyTorch's ring attention (least memory, used when each piece has 32 tokens or more) and an all-gather of the keys and values (works for any piece length, but every GPU holds the full keys and values per layer); `BHASKERA_CP_IMPL=ring|allgather` chooses. On a small model it gave the same loss and gradients as the whole sequence on one GPU with both paths (float32 and bfloat16, 2 and 4 GPUs).

Measured on Qwen3-14B, LoRA, sequences of 8,192 tokens, two A100s on one node, 12 steps:

| | Memory per GPU | Time for one sequence per GPU | Loss after 12 steps |
|---|---|---|---|
| plain DDP | 54.6 GB | 5.9 s | 6.22 |
| `context_parallel: 2` | 40.9 GB | 12.3 s (two GPUs share one sequence) | 6.25 |

So it saves about a quarter of the memory here and costs about four times the speed per token. Use it only for sequences that do not fit without it; where they fit, plain DDP is faster.

The loss is worked out in pieces of 4,096 tokens, so the table of scores over the whole vocabulary is never held for the full sequence at once.
With that, Qwen3-14B LoRA at **32,768 tokens** with `context_parallel: 2` trained 6 steps on 5 nodes (10 GPUs) at 42.7 GB per GPU (it needed 67.7 GB before
the change). At **65,536 tokens** it also trained, at 56.7 GB per GPU, which still leaves room on an 80 GB card. These were short memory tests, not full training runs. Evaluation with context parallelism is still to come.

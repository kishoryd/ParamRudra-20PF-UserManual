---
icon: material/chef-hat
---

# Recipes

A recipe is one YAML file that holds everything for a run: the model, the data and the training settings. Copy a shipped recipe and change a few lines. Shipped recipes use the fastest strategy measured for each model.

## Anatomy

```mermaid
flowchart LR
    R((recipe.yaml)) --- M[model<br/>path, precision, qlora]
    R --- D[data<br/>caches, seq_len, packing]
    R --- L[lora / moe<br/>rank, targets, router]
    R --- T[training<br/>batch, lr, max_steps, strategy]
    R --- C[checkpoint · logging · monitoring]
```

| Section | Key settings |
|---|---|
| `model` | `name`, `quantization: qlora`, attention, kernels, `trust_remote_code` |
| `data` | `tokenized_path`, `val_tokenized_path`, `seq_len`, `runtime_packing` |
| `lora` | `enabled`, `r`, `alpha`, target modules |
| `moe` | router and `expert_backend` for mixture-of-experts models |
| `training` | batch, `lr`, `max_steps`, `distributed.strategy` (`ddp`, `fsdp`, `pipeline`), `hsdp_shard_size`, `stages`, `microbatches` |
| `checkpoint`, `logging`, `monitoring` | save folder and interval, MLflow run name, metrics |

Every key with its default: [Command reference](cli.md#recipe-settings). Unknown keys are reported with the closest valid name.

## Catalogue

All files are `recipes/<name>.yaml` in your run folder. All run 10 steps (`max_steps: 10`); raise it for a real run. Check first with `DRY_RUN=1 ./submit.sh recipes/<name>.yaml <nodes> 1`.

| Model | QLoRA + DDP | LoRA + DDP | Pipeline | HSDP | FSDP2 |
|---|---|---|---|---|---|
| Qwen3-14B | `qwen3-14b-qlora-ddp` | `qwen3-14b-lora-ddp` | `qwen3-14b-lora-pipeline` | `qwen3-14b-lora-hsdp` | `qwen3-14b-lora-fsdp` |
| Qwen3-30B-A3B (MoE) | `qwen3-30b-a3b-qlora-ddp` | `qwen3-30b-a3b-lora-ddp` | `qwen3-30b-a3b-lora-pipeline` | `qwen3-30b-a3b-lora-hsdp` | `qwen3-30b-a3b-lora-fsdp` |
| Llama-3.3-70B | `llama-3.3-70b-qlora-ddp` | — | `llama-3.3-70b-lora-pipeline` | `llama-3.3-70b-lora-hsdp` | `llama-3.3-70b-lora-fsdp` |
| Mistral-Large-123B | `mistral-large-123b-qlora-ddp` | — | `mistral-large-123b-lora-pipeline` | `mistral-large-123b-lora-hsdp` | `mistral-large-123b-lora-fsdp` |
| Qwen3-235B-A22B (MoE) | — | — | `qwen3-235b-a22b-lora-pipeline` | `qwen3-235b-a22b-lora-hsdp` | `qwen3-235b-a22b-lora-fsdp` |

| Recipe | Model | Strategy |
|---|---|---|
| `param-1-2.9b-lora-ddp` | `bharatgenai/Param-1-2.9B-Instruct` | DDP, eager attention |
| `param-1-7b-moe-lora-fsdp` | `bharatgenai/Param-1-7B` | FSDP |
| `param2-17b-moe-lora-fsdp` | `bharatgenai/Param2-17B-A2.4B-Thinking` | FSDP |
| `sarvam-1-2b-lora-ddp` | `sarvamai/sarvam-1` | DDP |
| `sarvam-m-24b-lora-fsdp` | `sarvamai/sarvam-m` | FSDP |
| `sarvam-30b-moe-lora-fsdp` | `sarvamai/sarvam-30b` | FSDP, stacked experts |
| `sarvam-105b-moe-qlora-ddp` | `sarvamai/sarvam-105b-1711-bf16` | QLoRA + DDP, eager attention, 2,048 tokens |

Param and Sarvam set `trust_remote_code: true`. For their MoE layers, `moe.expert_backend: auto` batches the experts (Sarvam-30B trains almost 4× faster than with the model's own loop).

| Tokenise recipe | Data |
|---|---|
| `tokenize-chatml` | `messages` column (also ShareGPT, Dolly, Q&A by changing `data.format`) |
| `tokenize-alpaca` | `instruction`, `input`, `output` |
| `tokenize-prompt-completion` | prompt and completion columns |
| `tokenize-plaintext` | books, code, articles |
| `tokenize-hf-dataset` | Hugging Face model and dataset by name |

Use the same model and `seq_len` as the training recipe. Layouts: [Prepare data](data.md).

### Node count rules

| Strategy | Nodes (2 GPUs each) |
|---|---|
| DDP, QLoRA, FSDP2 | any |
| Pipeline, 4 / 8 / 16 stages | multiple of 2 / 4 / 8 |
| HSDP, shard group 4 / 16 GPUs | multiple of 2 / 8 |

`submit.sh` checks this before submitting.

## Full recipes

### Qwen3-14B

??? example "qwen3-14b-qlora-ddp  (QLoRA + DDP)"
    ```yaml title="recipes/qwen3-14b-qlora-ddp.yaml"
    --8<-- "docs/bhaskera/files/recipes/qwen3-14b-qlora-ddp.yaml"
    ```

??? example "qwen3-14b-lora-ddp  (LoRA + DDP)"
    ```yaml title="recipes/qwen3-14b-lora-ddp.yaml"
    --8<-- "docs/bhaskera/files/recipes/qwen3-14b-lora-ddp.yaml"
    ```

??? example "qwen3-14b-lora-pipeline  (Pipeline)"
    ```yaml title="recipes/qwen3-14b-lora-pipeline.yaml"
    --8<-- "docs/bhaskera/files/recipes/qwen3-14b-lora-pipeline.yaml"
    ```

??? example "qwen3-14b-lora-hsdp  (HSDP)"
    ```yaml title="recipes/qwen3-14b-lora-hsdp.yaml"
    --8<-- "docs/bhaskera/files/recipes/qwen3-14b-lora-hsdp.yaml"
    ```

??? example "qwen3-14b-lora-fsdp  (FSDP2)"
    ```yaml title="recipes/qwen3-14b-lora-fsdp.yaml"
    --8<-- "docs/bhaskera/files/recipes/qwen3-14b-lora-fsdp.yaml"
    ```

### Qwen3-30B-A3B (MoE)

??? example "qwen3-30b-a3b-qlora-ddp  (QLoRA + DDP)"
    ```yaml title="recipes/qwen3-30b-a3b-qlora-ddp.yaml"
    --8<-- "docs/bhaskera/files/recipes/qwen3-30b-a3b-qlora-ddp.yaml"
    ```

??? example "qwen3-30b-a3b-lora-ddp  (LoRA + DDP)"
    ```yaml title="recipes/qwen3-30b-a3b-lora-ddp.yaml"
    --8<-- "docs/bhaskera/files/recipes/qwen3-30b-a3b-lora-ddp.yaml"
    ```

??? example "qwen3-30b-a3b-lora-pipeline  (Pipeline)"
    ```yaml title="recipes/qwen3-30b-a3b-lora-pipeline.yaml"
    --8<-- "docs/bhaskera/files/recipes/qwen3-30b-a3b-lora-pipeline.yaml"
    ```

??? example "qwen3-30b-a3b-lora-hsdp  (HSDP)"
    ```yaml title="recipes/qwen3-30b-a3b-lora-hsdp.yaml"
    --8<-- "docs/bhaskera/files/recipes/qwen3-30b-a3b-lora-hsdp.yaml"
    ```

??? example "qwen3-30b-a3b-lora-fsdp  (FSDP2)"
    ```yaml title="recipes/qwen3-30b-a3b-lora-fsdp.yaml"
    --8<-- "docs/bhaskera/files/recipes/qwen3-30b-a3b-lora-fsdp.yaml"
    ```

### Llama-3.3-70B

??? example "llama-3.3-70b-qlora-ddp  (QLoRA + DDP)"
    ```yaml title="recipes/llama-3.3-70b-qlora-ddp.yaml"
    --8<-- "docs/bhaskera/files/recipes/llama-3.3-70b-qlora-ddp.yaml"
    ```

??? example "llama-3.3-70b-lora-pipeline  (Pipeline)"
    ```yaml title="recipes/llama-3.3-70b-lora-pipeline.yaml"
    --8<-- "docs/bhaskera/files/recipes/llama-3.3-70b-lora-pipeline.yaml"
    ```

??? example "llama-3.3-70b-lora-hsdp  (HSDP)"
    ```yaml title="recipes/llama-3.3-70b-lora-hsdp.yaml"
    --8<-- "docs/bhaskera/files/recipes/llama-3.3-70b-lora-hsdp.yaml"
    ```

??? example "llama-3.3-70b-lora-fsdp  (FSDP2)"
    ```yaml title="recipes/llama-3.3-70b-lora-fsdp.yaml"
    --8<-- "docs/bhaskera/files/recipes/llama-3.3-70b-lora-fsdp.yaml"
    ```

### Mistral-Large-123B

??? example "mistral-large-123b-qlora-ddp  (QLoRA + DDP)"
    ```yaml title="recipes/mistral-large-123b-qlora-ddp.yaml"
    --8<-- "docs/bhaskera/files/recipes/mistral-large-123b-qlora-ddp.yaml"
    ```

??? example "mistral-large-123b-lora-pipeline  (Pipeline)"
    ```yaml title="recipes/mistral-large-123b-lora-pipeline.yaml"
    --8<-- "docs/bhaskera/files/recipes/mistral-large-123b-lora-pipeline.yaml"
    ```

??? example "mistral-large-123b-lora-hsdp  (HSDP)"
    ```yaml title="recipes/mistral-large-123b-lora-hsdp.yaml"
    --8<-- "docs/bhaskera/files/recipes/mistral-large-123b-lora-hsdp.yaml"
    ```

??? example "mistral-large-123b-lora-fsdp  (FSDP2)"
    ```yaml title="recipes/mistral-large-123b-lora-fsdp.yaml"
    --8<-- "docs/bhaskera/files/recipes/mistral-large-123b-lora-fsdp.yaml"
    ```

### Qwen3-235B-A22B (MoE)

??? example "qwen3-235b-a22b-lora-pipeline  (Pipeline)"
    ```yaml title="recipes/qwen3-235b-a22b-lora-pipeline.yaml"
    --8<-- "docs/bhaskera/files/recipes/qwen3-235b-a22b-lora-pipeline.yaml"
    ```

??? example "qwen3-235b-a22b-lora-hsdp  (HSDP)"
    ```yaml title="recipes/qwen3-235b-a22b-lora-hsdp.yaml"
    --8<-- "docs/bhaskera/files/recipes/qwen3-235b-a22b-lora-hsdp.yaml"
    ```

??? example "qwen3-235b-a22b-lora-fsdp  (FSDP2)"
    ```yaml title="recipes/qwen3-235b-a22b-lora-fsdp.yaml"
    --8<-- "docs/bhaskera/files/recipes/qwen3-235b-a22b-lora-fsdp.yaml"
    ```

### Tokenise recipes

??? example "tokenize-chatml  (Chat data)"
    ```yaml title="recipes/tokenize-chatml.yaml"
    --8<-- "docs/bhaskera/files/recipes/tokenize-chatml.yaml"
    ```

??? example "tokenize-alpaca  (Alpaca data)"
    ```yaml title="recipes/tokenize-alpaca.yaml"
    --8<-- "docs/bhaskera/files/recipes/tokenize-alpaca.yaml"
    ```

??? example "tokenize-prompt-completion  (Prompt and completion)"
    ```yaml title="recipes/tokenize-prompt-completion.yaml"
    --8<-- "docs/bhaskera/files/recipes/tokenize-prompt-completion.yaml"
    ```

??? example "tokenize-plaintext  (Plain text)"
    ```yaml title="recipes/tokenize-plaintext.yaml"
    --8<-- "docs/bhaskera/files/recipes/tokenize-plaintext.yaml"
    ```

??? example "tokenize-hf-dataset  (Hugging Face names)"
    ```yaml title="recipes/tokenize-hf-dataset.yaml"
    --8<-- "docs/bhaskera/files/recipes/tokenize-hf-dataset.yaml"
    ```

### Multimodal models

In `configs/multimodal/`. Older run folders: `cp -r $BHASKERA_KIT/configs .`. See [Multimodal](multimodal.md).

??? example "multimodal/tokenize_vision  (Tokenise images and video)"
    ```yaml title="configs/multimodal/tokenize_vision.yaml"
    --8<-- "docs/bhaskera/files/configs/multimodal/tokenize_vision.yaml"
    ```

??? example "multimodal/tokenize_audio  (Tokenise audio)"
    ```yaml title="configs/multimodal/tokenize_audio.yaml"
    --8<-- "docs/bhaskera/files/configs/multimodal/tokenize_audio.yaml"
    ```

??? example "multimodal/ddp  (Images, DDP)"
    ```yaml title="configs/multimodal/ddp.yaml"
    --8<-- "docs/bhaskera/files/configs/multimodal/ddp.yaml"
    ```

??? example "multimodal/fsdp  (Images, FSDP2)"
    ```yaml title="configs/multimodal/fsdp.yaml"
    --8<-- "docs/bhaskera/files/configs/multimodal/fsdp.yaml"
    ```

??? example "multimodal/hsdp  (Images, HSDP)"
    ```yaml title="configs/multimodal/hsdp.yaml"
    --8<-- "docs/bhaskera/files/configs/multimodal/hsdp.yaml"
    ```

??? example "multimodal/video  (Video)"
    ```yaml title="configs/multimodal/video.yaml"
    --8<-- "docs/bhaskera/files/configs/multimodal/video.yaml"
    ```

??? example "multimodal/audio  (Audio)"
    ```yaml title="configs/multimodal/audio.yaml"
    --8<-- "docs/bhaskera/files/configs/multimodal/audio.yaml"
    ```

### Other models

??? example "param-1-2.9b-lora-ddp  (Param-1-2.9B, DDP)"
    ```yaml title="recipes/param-1-2.9b-lora-ddp.yaml"
    --8<-- "docs/bhaskera/files/recipes/param-1-2.9b-lora-ddp.yaml"
    ```

??? example "param-1-7b-moe-lora-fsdp  (Param-1-7B, FSDP)"
    ```yaml title="recipes/param-1-7b-moe-lora-fsdp.yaml"
    --8<-- "docs/bhaskera/files/recipes/param-1-7b-moe-lora-fsdp.yaml"
    ```

??? example "param2-17b-moe-lora-fsdp  (Param2-17B, FSDP)"
    ```yaml title="recipes/param2-17b-moe-lora-fsdp.yaml"
    --8<-- "docs/bhaskera/files/recipes/param2-17b-moe-lora-fsdp.yaml"
    ```

??? example "sarvam-1-2b-lora-ddp  (Sarvam-1, DDP)"
    ```yaml title="recipes/sarvam-1-2b-lora-ddp.yaml"
    --8<-- "docs/bhaskera/files/recipes/sarvam-1-2b-lora-ddp.yaml"
    ```

??? example "sarvam-m-24b-lora-fsdp  (Sarvam-M, FSDP)"
    ```yaml title="recipes/sarvam-m-24b-lora-fsdp.yaml"
    --8<-- "docs/bhaskera/files/recipes/sarvam-m-24b-lora-fsdp.yaml"
    ```

??? example "sarvam-30b-moe-lora-fsdp  (Sarvam-30B, FSDP)"
    ```yaml title="recipes/sarvam-30b-moe-lora-fsdp.yaml"
    --8<-- "docs/bhaskera/files/recipes/sarvam-30b-moe-lora-fsdp.yaml"
    ```

??? example "sarvam-105b-moe-qlora-ddp  (Sarvam-105B, QLoRA + DDP)"
    ```yaml title="recipes/sarvam-105b-moe-qlora-ddp.yaml"
    --8<-- "docs/bhaskera/files/recipes/sarvam-105b-moe-qlora-ddp.yaml"
    ```

??? example "configs/text/sarvam-moe.yaml  (Sarvam-30B starter config)"
    ```yaml title="configs/text/sarvam-moe.yaml"
    --8<-- "docs/bhaskera/files/configs/text/sarvam-moe.yaml"
    ```

## Full fine-tuning

Train every weight instead of a LoRA adapter:

```yaml
lora:
  enabled: false
training:
  lr: 1.0e-5                     # LoRA uses 1e-4
  distributed:
    strategy: fsdp               # or hsdp; ddp only if the model fits one GPU
checkpoint:
  enabled: true                  # the result lives in the checkpoints
logging:
  mlflow_log_adapter: false
```

Chat, benchmark, judge, export and register take the run id, as for LoRA. They use the newest checkpoint. The first time, it is written as a normal
Hugging Face folder next to the checkpoints, which takes a few minutes and the disk space of one more copy of the model.

## Choosing nodes and hours

Checkpoints are saved every 500 steps (`checkpoint.save_every_steps`) and at the end; the newest two are kept (`keep_last_n`). A 14B LoRA checkpoint is about 1 GB. For runs longer than the partition limit, set `max_steps` for the whole run and continue with `./submit.sh resume --run <run id>` ([Resume a run](resume.md)).

One epoch of 1.24 B tokens (scale by your token count):

| Recipe | 8 nodes | 16 | 32 | 64 | 128 |
|---|---|---|---|---|---|
| Qwen3-14B QLoRA | 12.5 h | 6.3 h | 3.2 h | 1.8 h | 49 min |
| Qwen3-30B-A3B Pipeline | 12.3 h | 6.1 h | 3.1 h | 1.6 h | 53 min |
| Llama-3.3-70B QLoRA | 2.2 days | 26.5 h | 13.3 h | 6.6 h | 3.3 h |
| Llama-3.3-70B Pipeline | 2.8 days | 33.7 h | 16.9 h | 8.4 h | 4.6 h |
| Mistral-Large-123B QLoRA | 4.1 days | 2.1 days | 24.9 h | 12.4 h | 6.4 h |
| Mistral-Large-123B Pipeline | 5.2 days | 2.6 days | 31.3 h | 15.5 h | 7.8 h |
| Qwen3-235B-A22B Pipeline | 2.6 days | 31.0 h | 17.8 h | 7.8 h | 4.3 h |

## Starter configs

For untested models, copy a starter from `configs/`:

| | Text | Multimodal |
|---|---|---|
| DDP | `configs/text/ddp.yaml` | `configs/multimodal/ddp.yaml` |
| FSDP2 | `configs/text/fsdp.yaml` | `configs/multimodal/fsdp.yaml` |
| HSDP | `configs/text/hsdp.yaml` | `configs/multimodal/hsdp.yaml` |
| Pipeline | `configs/text/pipeline.yaml` | — |
| Tokenise | `configs/text/tokenize.yaml` | `tokenize_vision.yaml`, `tokenize_audio.yaml` |
| Video, audio | — | `video.yaml`, `audio.yaml` |

`configs/config.yaml` lists every option with its default. Image classifiers need no starter ([Image classifiers](multimodal.md#image-classifiers-vit)). Expert and context parallelism: [Choose a parallelism](parallelism.md).

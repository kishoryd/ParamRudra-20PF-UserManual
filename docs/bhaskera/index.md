---
icon: exaai/mark
title: ExaAI
---

# ![ExaAI, built on Bhaskera](assets/exaai-logo.svg){ width="330" }

ExaAI fine-tunes pre-trained models on an HPC GPU cluster. You provide a **model**, your **data** and a **recipe** (one YAML file). ExaAI checks the setup, requests the GPUs, runs the training across all nodes, saves checkpoints and records every run.

## Where to start

| To | Read |
|---|---|
| Learn what fine-tuning is and train a model in the dashboard | [Introduction to fine-tuning](fine-tuning-basics.md) |
| Learn how jobs, partitions and storage work on the cluster | [Introduction to HPC](hpc-basics.md) |
| Train from the command line | [Quickstart](start-here.md) |
| Go from one node to many | [Scale training](scaling.md) |
| Tune, profile and serve at scale | [Advanced usage](advanced.md) |

Terms are defined in the [Glossary](glossary.md).

Source: <https://github.com/CDACIndia/ExaAI>

## How it works

```mermaid
flowchart LR
    M[Model] --> T[Tokenise<br/>once, CPU]
    D[Data] --> T
    T --> R[Recipe<br/>YAML]
    R --> P[Preflight<br/>checks]
    P --> S[Train<br/>Slurm + Ray, GPUs]
    S --> E[Evaluate]
    E --> U[Register · Chat · Export]
```

| Stage | Command | Page |
|---|---|---|
| Get a model and data | `python -m bhaskera.downloads get` | [Downloads and versions](downloads.md) |
| Tokenise | `./submit.sh tokenize <recipe>` | [Prepare data](data.md) |
| Train | `./submit.sh <recipe> <nodes> <hours>` | [Recipes](recipes.md) |
| Watch | step log, MLflow, Ray Dashboard | [Monitor a run](monitoring.md) |
| Continue after a stop | `./submit.sh resume --run <id>` | [Resume a run](resume.md) |
| Measure | `./submit.sh eval` | [Evaluate, export and serve](export-and-serve.md) |
| Keep and use | registry, chat, export | [Model registry](registry.md) |

Everything is available from the command line ([Command reference](cli.md)) and from a web page ([Dashboard](homepage.md)).

## Features

| Area | What you get |
|---|---|
| Methods | LoRA, QLoRA (4-bit) and full fine-tuning |
| Parallelism | DDP, FSDP2, HSDP, Pipeline; expert and context parallelism (experimental) |
| Models | Text (dense and mixture-of-experts), image-video-audio models, image classifiers |
| Data | JSONL, JSON, CSV, TSV, Parquet, Arrow, plain text; Hugging Face names; named, versioned datasets |
| Safety checks | Files, libraries, GPU memory fit, partition limits and disk space are checked before submitting |
| Failures | Checkpoints, automatic restart away from a faulty node, resume, plain-language failure summary |
| Evaluation | Standard benchmarks, your own questions, media tests, model-as-judge, side-by-side compare |
| Serving | Ray Serve, vLLM; merged Hugging Face export |
| Tracking | MLflow runs, model registry, GPU energy, private web dashboard |
| Portability | Cluster facts live in a profile, not in code ([Set up another cluster](new-cluster.md)) |

## Specifications

| | |
|---|---|
| Version | 1.0.0, released 27 December 2026 — Python 3.11, PyTorch 2.8 (CUDA 12.8), transformers 5.25 |
| Module | `bhaskera/1.0.0` |
| Tested text models | Qwen3-14B, Llama-3.3-70B, Mistral-Large-123B, Qwen3-30B-A3B, Qwen3-235B-A22B, BharatGen Param, Sarvam (2B–105B) |
| Tested multimodal models | Qwen3-VL 2B, 8B, 32B, 30B-A3B; Qwen2.5-Omni 3B, 7B |
| Tested image classifiers | ViT Base, Large, Huge; DINOv2-giant |
| Scale tested | 1 to 128 nodes (256 A100 GPUs) |
| Serving | Ray Serve, vLLM 0.35 |

## Quick start

Load ExaAI:

```bash
module load bhaskera/1.0.0
```

Create your run folder:

```bash
mkdir -p /scratch/<project>/<username>/bhaskera-runs
```

Copy the job scripts and recipes into it:

```bash
cp -r $BHASKERA_KIT/. /scratch/<project>/<username>/bhaskera-runs/
```

Go to it:

```bash
cd /scratch/<project>/<username>/bhaskera-runs
```

Tokenise, once per dataset and model:

```bash
./submit.sh tokenize recipes/tokenize-chatml.yaml
```

Train (recipe, nodes, hours):

```bash
./submit.sh recipes/qwen3-14b-qlora-ddp.yaml 8 12
```

!!! note
    If `module avail bhaskera` shows nothing, see [Installation](installation.md).

Next: [Quickstart](start-here.md).

## PARAM Rudra at a glance

| Item | Value |
|---|---|
| GPUs per node | 2 × NVIDIA A100 80 GB |
| Network | InfiniBand (`ib0`); no GPUDirect RDMA |
| Storage | Keep models, data, checkpoints and logs on `/scratch` |
| Internet | Only on login01, login02, login03 and login05; compute nodes have none |

| Partition | Nodes | Max time | Use |
|---|---|---|---|
| `gpu-debug` | 1–4 | 1 h | first tries, chat, benchmarks |
| `gpu-small` | 5–25 | 24 h | training |
| `gpu-large` | 26–100 | 12 h | training |
| `gpu-massive` | 101–200 | 6 h | 128-node training |

`submit.sh` picks the partition from the node count. Policy: [Resource Management](../resource-management.md).

---

© 2026 C-DAC. All rights reserved.

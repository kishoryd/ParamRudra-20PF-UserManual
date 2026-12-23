---
icon: material/tune
---

# Advanced usage

Tuning, profiling, fault handling and serving at scale. Every command, recipe key and variable is in the [Command reference](cli.md).

## Quick path

```bash
module load bhaskera/1.0.0
cp -r $BHASKERA_KIT/. <run folder> && cd <run folder>

# suggest a method, nodes and recipe; submits nothing
./submit.sh recommend <model> --tokens 1.2e9 --hours 12

./submit.sh tokenize recipes/<tokenize recipe>.yaml

# run all checks and print the sbatch line
DRY_RUN=1 ./submit.sh recipes/<recipe>.yaml 32 4

./submit.sh recipes/<recipe>.yaml 32 4
```

## Execution model

```mermaid
flowchart LR
    A["<b>submit.sh</b><br/>preflight, partition"] --> B["<b>Slurm job</b><br/>one task per node"] --> C["<b>Ray</b><br/>one worker per GPU"] --> D["<b>Training loop</b><br/>DDP, FSDP2, Pipeline"] --> E["<b>MLflow</b><br/>metrics, adapter"]
```

Cluster facts (partitions, GPUs per node, network interface) come from the cluster profile, not from the code. See [Set up another cluster](new-cluster.md).

## Configuration

| Topic | Where |
|---|---|
| Every key with type and default | [Recipe settings](cli.md#recipe-settings) |
| Strategy settings: stages, schedule, shard group | [Choose a parallelism](parallelism.md#configuration) |
| Expert parallelism for MoE models | [Expert parallelism](parallelism.md#expert-parallelism) |
| Long sequences | [Context parallelism](parallelism.md#context-parallelism-experimental) |
| Untested models | [Starter configs](recipes.md#starter-configs) |
| Custom columns and chat templates | [Prepare data](data.md#column-layouts-dataformat) |
| Data you tokenised yourself | [Pre-tokenised data](data.md#pre-tokenised-data) |

An unknown key is reported with the closest valid name. To turn keys that have no effect into errors, set `BHASKERA_STRICT_CONFIG=1`.

## Sweeps

One job per combination; rank the trials when they finish:

```bash
bhaskera-sweep --help
python -m bhaskera.launcher.sweep report <name>
```

See [bhaskera-sweep](cli.md#bhaskera-sweep).

## Profiling and debugging

| Goal | Setting or command |
|---|---|
| Capture steps with Nsight Systems | `BHASKERA_NSYS=1` (steps 12 to 14 by default) |
| Memory snapshot on an out-of-memory error | `BHASKERA_PROFILE_OOM=1` |
| Network and GPU test | `bhaskera-diag` |
| Cause of a failed job | `bhaskera-diagnose <log>` |
| Faulty nodes | `bhaskera-nodes` |

## Fault handling

| Variable | Effect |
|---|---|
| `BHASKERA_NODECHECK=0` | Skip the node check at the start |
| `BHASKERA_AUTO_RESTART=0` | No automatic requeue after a node fault |
| `BHASKERA_MAX_RESTARTS` | Restarts allowed in a row (default 2) |
| `BHASKERA_EXCLUDE=node1,node2` | Keep jobs off these nodes |

Go back to an earlier checkpoint with `./submit.sh resume --run <run id> --step <N>`.

## Serving at scale

```bash
./submit.sh serve --run my-assistant@champion --engine vllm --tensor-parallel 2
./submit.sh serve --model <merged folder> --engine vllm --nodes 4
./submit.sh serve --run <run id> --engine auto --context-len 32000 --users 20
```

The server speaks the OpenAI chat API. Engine comparison: [Serve](export-and-serve.md#serve).

## Performance reference

[Benchmarks](benchmarks.md) lists MFU, throughput and memory for each model, strategy and node count.

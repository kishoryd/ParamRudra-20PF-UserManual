---
icon: material/chart-line
---

# Scale training

This page explains how to go from one node to many: choosing a strategy and node count, adjusting the recipe, and checking that the extra nodes are worth it. It assumes you have finished a run on one node ([Quickstart](start-here.md)).

## When to use more nodes

| Situation | Action |
|---|---|
| The run works but takes too long | Add nodes |
| The model does not fit on a GPU | Change the strategy first ([Choose a parallelism](parallelism.md)) |
| The results are poor | Improve the data or settings; more nodes give the same result, only sooner |

## Procedure

```mermaid
flowchart LR
    A["<b>1 node</b><br/>check the recipe"] --> B["<b>Strategy</b><br/>fit the model"] --> C["<b>Nodes</b><br/>pick from time"] --> D["<b>Recipe</b><br/>adjust the steps"] --> E["<b>Short test</b><br/>measure the speed"] --> F["<b>Full run</b>"]
```

### 1. Choose the strategy

```bash
./submit.sh recommend <model folder> --tokens 1.2e9 --hours 12
```

This suggests a method, node count and recipe for your model, and submits nothing.

| Strategy | Sent between nodes in each step | Speed as nodes are added |
|---|---|---|
| DDP, QLoRA + DDP, Pipeline | Small adapter updates | Stays about the same per GPU up to 128 nodes |
| FSDP, HSDP | Model weights | Drops as nodes are added |

### 2. Choose the number of nodes

With DDP, QLoRA and Pipeline, twice the nodes takes about half the time. Qwen3-14B with QLoRA, one pass over 1.24 billion tokens:

| Nodes | GPUs | Time | Speed-up over 8 nodes |
|---|---|---|---|
| 8 | 16 | 12.5 h | 1× |
| 16 | 32 | 6.3 h | 2× |
| 32 | 64 | 3.2 h | 3.9× |
| 64 | 128 | 1.8 h | 6.9× |
| 128 | 256 | 49 min | 15.3× |

Other models: [Choosing nodes and hours](recipes.md#choosing-nodes-and-hours). Pipeline and HSDP need particular node counts ([Node count rules](recipes.md#node-count-rules)). More nodes also wait longer in the queue, so the fastest job is not always the one that finishes first.

### 3. Adjust the recipe

Every GPU works on its own rows, so more GPUs means more data in each step:

```text
global batch = batch_size × grad_accum × number of GPUs
```

Decide what should happen to it:

| | Keep the global batch | Let the global batch grow |
|---|---|---|
| How | Divide `grad_accum` by the same factor as the nodes grow | Leave `batch_size` and `grad_accum` |
| `max_steps` | Unchanged | Divide by the same factor |
| Learning | Closest to the smaller run | Fewer, larger updates; may need a new `lr` |
| Use when | You want to repeat a result faster | `grad_accum` is already 1 |

For example, from 2 to 8 nodes (4× the GPUs) with `batch_size: 2`:

| Setting | 2 nodes | 8 nodes, same global batch | 8 nodes, larger global batch |
|---|---|---|---|
| `grad_accum` | 8 | 2 | 8 |
| `max_steps` | 2000 | 2000 | 500 |
| Global batch | 64 | 64 | 256 |

!!! warning "Change `max_steps` when the global batch grows"
    With the same `max_steps`, the larger job reads four times as much data and takes just as long.

When `max_steps` gets smaller, also reduce the settings counted in steps: `warmup_steps` (about 5% of the run), `eval_steps` and `checkpoint.save_every_steps`.

### 4. Measure before the full run

Run 10 to 20 steps on the node count you plan to use, and compare the `[step]` lines with your one-node run:

| Field | Healthy when scaling with DDP, QLoRA or Pipeline |
|---|---|
| `tok/s` | Grows with the number of nodes |
| `MFU` | About the same as on fewer nodes |
| `step_s` | About the same, if `batch_size` and `grad_accum` are unchanged |
| `slowest=rN` | Does not keep naming the same rank |

```text
scaling efficiency = (tok/s on N nodes) / (tok/s on 1 node × N)
```

Above 90% is good. If it is much lower, see the table below.

### 5. Run it

```bash
./submit.sh recipes/my-run.yaml 32 4
```

Before training starts, ExaAI checks every node and stops if one is faulty. If a node fails later, the job requeues without that node and goes on from the last checkpoint, at most twice.

## Low efficiency

| Symptom | Likely cause | Action |
|---|---|---|
| `MFU` drops as nodes are added | FSDP or HSDP | Use QLoRA + DDP or Pipeline if the model allows |
| `slowest=` always names the same rank | A slow GPU or node | Exclude the node with `BHASKERA_EXCLUDE` |
| `data=` is a large part of the step | Data loading | Raise `data.prefetch_batches`, and keep data on `/scratch` |
| High `pad` | Short rows padded to full length | Set `data.runtime_packing: true` |
| Slow on every multi-node run | The network is not used properly | Test it with `bhaskera-diag` ([Troubleshooting](troubleshooting.md#training)) |

## Runs longer than the time limit

Set `max_steps` for the whole run. When the job reaches its time limit, continue it:

```bash
./submit.sh resume --run <run id>
```

See [Resume a run](resume.md).

## Next steps

- [Choose a parallelism](parallelism.md): how each strategy works and its settings
- [Benchmarks](benchmarks.md): measured speed and memory for each model
- [Advanced usage](advanced.md): profiling, sweeps, expert and context parallelism

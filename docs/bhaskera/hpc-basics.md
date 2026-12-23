---
icon: material/server-network
---

# Introduction to HPC

A high-performance computing (HPC) cluster is a group of computers that many people share. This page covers its parts, how jobs run and where files belong. Examples use PARAM Rudra; other Slurm clusters work the same way.

## Differences from a single machine

| Single machine | Cluster |
|---|---|
| You run a program and it starts | You submit a **job**, and it starts when nodes are free |
| One computer does everything | You log in to one computer; your job runs on others |
| You install software as you like | You switch on installed software with `module load` |
| You can leave a program running | Every job has a time limit |
| The internet is always there | GPU nodes have no internet, so download first |

## Architecture

```mermaid
flowchart LR
    L["<b>Your laptop</b><br/>terminal and browser"] -->|SSH| N["<b>Login node</b><br/>prepare and submit"]
    N -->|sbatch| S["<b>Slurm</b><br/>queues the jobs"]
    S --> C["<b>GPU nodes</b><br/>run the job"]
    F[("<b>Shared storage</b><br/>/home and /scratch")] --- N
    F --- C
```

| Part | Purpose | Rule |
|---|---|---|
| Login node | Edit files, download, submit jobs | Never train here; such programs are stopped without notice |
| GPU node | Runs your job: 2 × A100 80 GB, 48 CPU cores | Reached only through Slurm |
| `/home` | Code and results you want to keep | 1 TiB per user |
| `/scratch` | Models, data and checkpoints of current work | 1 TiB per user; see the warning below |

!!! warning "Files on `/scratch` are temporary"
    Files that are not accessed for one week are deleted and cannot be recovered. Copy results you want to keep to `/home` and off the system. See [Policies](../policies.md) and [Data Management](../data.md).

## Partitions

A partition is a queue with its own limits. `submit.sh` chooses one from the number of nodes you ask for.

| Partition | Nodes | Longest job | Use for |
|---|---|---|---|
| `gpu-debug` | 1–4 | 1 hour | First tries, chat, benchmarks |
| `gpu-small` | 5–25 | 24 hours | Training |
| `gpu-large` | 26–100 | 12 hours | Large training |
| `gpu-massive` | 101–200 | 6 hours | Very large training |

## How ExaAI uses Slurm

Without ExaAI you would write a batch script that names the partition, nodes, time, memory, network and start-up commands. `submit.sh` does this for you:

```bash
./submit.sh recipes/my-run.yaml 8 12      # recipe, nodes, hours
```

It checks the recipe, picks the partition and your account, submits the job and prints the job id. To see everything it would do without submitting:

```bash
DRY_RUN=1 ./submit.sh recipes/my-run.yaml 8 12
```

## Managing jobs

| Task | Command |
|---|---|
| List your jobs | `squeue -u $USER` |
| See when a waiting job may start | `squeue -u $USER --start` |
| See free nodes | `sinfo -p gpu-debug,gpu-small` |
| Follow the log | `tail -f logs/<recipe>_<jobid>.out` |
| Cancel a job | `scancel <jobid>` |
| List finished jobs | `sacct -X -S today` |
| Find out why a job ended | `bhaskera-diagnose logs/<recipe>_<jobid>.out` |

The `ST` column of `squeue` shows the state:

| State | Meaning |
|---|---|
| `PD` with `Priority` or `Resources` | Waiting its turn; nothing to do |
| `PD` with a reason starting `QOS` | You are at a limit for that partition; it starts when another job of yours ends |
| `R` | Running |
| `CG` | Ending |

The [dashboard](homepage.md) shows the same information under **Jobs**.

## Good practice

- Try a new recipe on 1 node for a few steps before you ask for many nodes.
- Ask for the hours you need. Shorter jobs often start sooner.
- Keep models and data on `/scratch`, and code on `/home`.
- Stop chat servers when you finish, so the node is free for others.

## Next steps

| Goal | Page |
|---|---|
| Run your first training | [Quickstart](start-here.md) |
| Learn what fine-tuning is | [Introduction to fine-tuning](fine-tuning-basics.md) |
| Use more nodes | [Scale training](scaling.md) |
| Slurm in depth | [Batch System](../batch.md) |

---
icon: material/download
---

# Installation

There are two ways to use ExaAI on PARAM Rudra. Most users should load the module. To use ExaAI on your own GPU machines,
without Slurm, see [Option C](#option-c-without-slurm).

## Option A: Module (recommended)

```bash
$ module avail bhaskera
$ module load bhaskera/1.0.0
```

There is only one shared version, named `bhaskera/1.0.0`. The maintainers update it in place when a new release is ready (the code, the job scripts and the recipes change; the name does not), so you never have to change what you type. `module load bhaskera` with no version gives the same thing.

Your run folder keeps up by itself: each time you run `./submit.sh` or open the dashboard, the job scripts in your folder (`submit.sh` and the `*.sbatch` files) are replaced by the installed version's. A script you changed is kept next to it as `<name>.before-<date>`. Recipes, data and logs are never touched. To do it by hand: `python -m bhaskera.paths refresh <run folder>`.

The module provides:

| Item | Where |
|---|---|
| Every command (`bhaskera-dashboard`, `bhaskera-tokenize`, `bhaskera-data`, `bhaskera-evaluate`, `bhaskera-preflight` and the rest: see the [Command Reference](cli.md)) and the Python environment | on `PATH` |
| Job scripts (`submit.sh`, `train.sbatch`, `tokenize.sbatch`, `eval.sbatch`, `serve.sbatch`, `judge.sbatch`, `tool.sbatch`), tested recipes, starter configs, the vLLM and SGLang install scripts and the PARAM Rudra cluster profile | `$BHASKERA_KIT` |
| ExaAI source | `$BHASKERA_DIR` |
| vLLM 0.11 for chat servers (`--engine vllm`), and Prometheus and Grafana for the GPU charts | next to the install; found by themselves |

Copy the job scripts and recipes into your own folder on `/scratch`:

```bash
$ mkdir -p /scratch/<project>/<username>/bhaskera-runs && cp -r $BHASKERA_KIT/. /scratch/<project>/<username>/bhaskera-runs/
$ cd /scratch/<project>/<username>/bhaskera-runs
$ ls
clusters  configs  eval.sbatch  install-sglang.sh  install-vllm.sh  judge.sbatch  make-quickstart.py  recipes  serve.sbatch  submit.sh  tokenize.sbatch  tool.sbatch  train.sbatch
```

The dashboard makes `~/bhaskera-runs` from the kit by itself if you start it without a run folder. SGLang is not in the shared install: to use
`--engine sglang`, install it once into your own folder on a login node with internet (`bash install-sglang.sh /scratch/<project>/<username>/sglang`,
then `export BHASKERA_SGLANG_HOME=` that folder).

Continue with the [End-to-end Example](workflow.md).

## Option B: Your Own Installation

Install once from a login node into your `/scratch` area (5 to 15 minutes, depending on file-system load). Use this if the module is
not available, or if you want to change ExaAI's code.

```bash
$ cd /scratch/<project>/<username>
$ git clone https://github.com/kishoryd/Bhaskera.git
$ cd Bhaskera
$ BHASKERA_CUDA=12.4 bash setup.sh
$ source .venv/bin/activate
$ uv pip install "https://github.com/Dao-AILab/flash-attention/releases/download/v2.7.3/flash_attn-2.7.3+cu12torch2.6cxx11abiFALSE-cp311-cp311-linux_x86_64.whl"
$ uv pip install -r slurm/requirements-paramrudra.lock
```

!!! warning "Why each step is needed"
    - **`BHASKERA_CUDA=12.4`**: login nodes have no GPU. Without it, `setup.sh` finds no CUDA and
      installs a CPU-only PyTorch that cannot train.
    - **Prebuilt flash-attention**: `setup.sh` tries to compile flash-attention, which needs the CUDA
      compiler (`nvcc`); there is no CUDA 12 compiler module on PARAM Rudra, so that step fails. The
      prebuilt package needs no compiler. All recipes need flash-attention (sequence packing uses it).
    - **`requirements-paramrudra.lock`**: the exact package versions used for every benchmark run.
      With newer Ray and grpcio releases, multi-node jobs fail at start-up (`InvalidAuthToken`, or the
      worker nodes time out waiting for the first node).

Then tell the job scripts where ExaAI is, and copy the job scripts and recipes:

```bash
$ export BHASKERA_DIR=/scratch/<project>/<username>/Bhaskera   # the clone; add this line to ~/.bashrc
$ cp -r $BHASKERA_DIR/slurm /scratch/<project>/<username>/bhaskera-runs
```

## Option C: Without Slurm

ExaAI does not need Slurm or a shared install. Slurm is only used to get nodes; the training itself runs on Ray, which
`bhaskera-train` starts by itself. Install your own copy as in Option B on any Linux machine with NVIDIA GPUs (run
`setup.sh` on the GPU machine, or set `BHASKERA_CUDA`, so that it installs the CUDA build of PyTorch).

**One machine, all its GPUs**

```bash
$ source .venv/bin/activate
$ cp configs/text/ddp.yaml my.yaml        # set model.name and the data paths
$ bhaskera-tokenize --config my.yaml      # once per model family and dataset
$ bhaskera-train --config my.yaml         # every visible GPU; --num-workers N for fewer
$ CUDA_VISIBLE_DEVICES=0,1 bhaskera-train --config my.yaml   # or pick the GPUs
```

DDP, FSDP2, HSDP and QLoRA work the same way as in a job. Without internet on the machine, set `model.name` to a
local folder.

**Several machines, no scheduler**

Install the same copy at the same path on every machine, or on a file system they all see. Join them into one Ray
cluster and start training on the first machine:

```bash
# machine 1
$ ray start --head --port=6379 --num-gpus=8
# every other machine
$ ray start --address=<machine-1-ip>:6379 --num-gpus=8

# machine 1: --num-workers is the total number of GPUs
$ export RAY_ADDRESS=<machine-1-ip>:6379
$ bhaskera-train --config my.yaml --num-workers 16
$ ray stop                                # on every machine when done
```

If the machines have more than one network, set `NCCL_SOCKET_IFNAME` and `GLOO_SOCKET_IFNAME` to the fast interface
on every machine before `ray start`, as `train.sbatch` does inside a job.

**What works without Slurm**

| Works | Needs Slurm |
|---|---|
| Training, tokenising, data tools (`bhaskera-data`) | `submit.sh` and the queue checks |
| MLflow records in `~/mlflow-runs` (`mlflow ui --backend-store-uri ~/mlflow-runs`) | Automatic restart after a node fault |
| Resume: run `bhaskera-train` again with the same config (`checkpoint.resume_step` picks an earlier step) | The Jobs and Cluster pages of the dashboard |
| Export (`python -m bhaskera.launcher.export`), `bhaskera-infer`, `bhaskera-evaluate` | Sweeps (`bhaskera-sweep submit`) |

## Verify

```bash
$ python -c "import torch, flash_attn, bitsandbytes, bhaskera; print('OK', torch.__version__, torch.version.cuda)"
OK 2.6.0+cu124 12.4
```

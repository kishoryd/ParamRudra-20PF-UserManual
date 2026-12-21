---
icon: material/download
---

# Installation

ExaAI can be used with or without Slurm, and with or without a shared installation. Pick the row that fits you:

| Your situation | What to do |
|---|---|
| Your cluster already has ExaAI installed (on PARAM Rudra it is) | [Option A: load the module](#option-a-module-recommended) |
| A shared install exists, but your cluster has no `module` command | [Option A without modules](#option-a-without-modules) |
| A Slurm cluster, and you want your own copy: no administrator, no modulefile, or you want to change the code | [Option B: your own installation](#option-b-your-own-installation) |
| No Slurm: one GPU machine, or several machines you can log in to | [Option C: without Slurm](#option-c-without-slurm) |
| You look after a cluster and want one install for all its users | [Setting Up on Another Cluster](new-cluster.md) (the modulefile is optional there too) |

All of them install the same tested set: Python 3.11, PyTorch 2.8 (CUDA 12.8), transformers 5.25 and flash-attention 2.8.3.
Options B and C need a Linux x86-64 machine with internet for the install, and NVIDIA GPUs with a CUDA 12 driver to train.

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

### Option A without modules

If ExaAI is installed centrally but there is no `module` command, set what the module would set. Ask your administrator
for the install folder (`<prefix>` below), or put these lines in `~/.bashrc`:

```bash
$ export BHASKERA_HOME=<prefix>
$ export BHASKERA_DIR=<prefix>/src BHASKERA_KIT=<prefix>/share/kit
$ export BHASKERA_CLUSTER_PROFILE=<prefix>/share/kit/clusters/<your cluster>.yaml
$ export MLFLOW_ALLOW_FILE_STORE=true PATH=<prefix>/venv/bin:$PATH
```

Then copy the kit into your run folder as shown above and use `./submit.sh` as usual.

## Option B: Your Own Installation

Use this on a Slurm cluster where ExaAI is not installed, where you cannot or do not want to add a modulefile, or when you
want to change ExaAI's code. Nothing needs an administrator: everything goes in a folder you own. Install once from a
login node with internet (5 to 15 minutes, depending on file-system load):

```bash
$ cd /scratch/<project>/<username>
$ git clone https://github.com/kishoryd/Bhaskera.git
$ cd Bhaskera
$ BHASKERA_CUDA=12.8 bash setup.sh
$ source .venv/bin/activate
$ uv pip install -r slurm/requirements-paramrudra.lock
```

!!! warning "Why each step is needed"
    - **Run it inside the clone.** `setup.sh` writes `bhaskera-activate.sh` into the current folder, and every job sources
      it from there.
    - **`BHASKERA_CUDA=12.8`**: login nodes have no GPU. Without it, `setup.sh` finds no CUDA and installs a CPU-only
      PyTorch that cannot train. On a machine with a GPU it is not needed.
    - **flash-attention** comes as a prebuilt package for PyTorch 2.8, so no CUDA compiler is needed. `setup.sh` only
      tries to compile it when the prebuilt package does not fit (not x86-64, or another PyTorch).
    - **`requirements-paramrudra.lock`**: the exact package versions used for every benchmark run. The name says PARAM
      Rudra, but it is simply the tested set and works on any cluster. With newer Ray and grpcio releases, multi-node
      jobs fail at start-up (`InvalidAuthToken`, or the worker nodes time out waiting for the first node).

Then tell the job scripts where ExaAI is, and copy the job scripts and recipes into a run folder:

```bash
$ export BHASKERA_DIR=/scratch/<project>/<username>/Bhaskera   # the clone; add this line to ~/.bashrc
$ cp -r $BHASKERA_DIR/slurm /scratch/<project>/<username>/bhaskera-runs
$ cd /scratch/<project>/<username>/bhaskera-runs
```

On a cluster other than PARAM Rudra, tell ExaAI its partitions and nodes with a cluster profile in your run folder:

```bash
$ mkdir -p .bhaskera && cp clusters/example.yaml .bhaskera/cluster.yaml   # edit partitions, GPUs per node, memory
$ python -m bhaskera.launcher.cluster_profile show
```

Without a profile, `./submit.sh` uses the partition in `$BHASKERA_PARTITION` and the hours you give it. Everything else,
including the dashboard (`bhaskera-dashboard ray`), works as with the module.

Check the install with a short job before anything long (it runs 10 steps):

```bash
$ ./submit.sh tokenize recipes/tokenize-chatml.yaml
$ ./submit.sh recipes/qwen3-14b-qlora-ddp.yaml 1 1     # recipe, nodes, hours
```

## Option C: Without Slurm

ExaAI does not need Slurm or a shared install. Slurm is only used to get nodes; the training itself runs on Ray, which
`bhaskera-train` starts by itself. Install your own copy as in Option B on any Linux machine with NVIDIA GPUs (run
`setup.sh` on the GPU machine, or set `BHASKERA_CUDA`, so that it installs the CUDA build of PyTorch).

**One machine, all its GPUs**

1. Install your own copy as in Option B, on the GPU machine itself, and activate it:

    ```bash
    $ cd Bhaskera && source .venv/bin/activate
    ```

2. Get the model and the data onto the machine. A Hugging Face name works when the machine has internet; otherwise
   download the model folder first (`python -m bhaskera.downloads get --kind model --repo Qwen/Qwen3-14B --target models/Qwen3-14B`) and use its path.

3. Tokenise the data. Copy the tokenising config and set the model, the data file and its format:

    ```bash
    $ cp configs/text/tokenize.yaml tok.yaml     # model.name, data.train_path, data.format
    $ bhaskera-tokenize --config tok.yaml
    ```

    It prints two folders: the training and the validation cache.

4. Make the training config. Copy a starter, set the same `model.name`, and put the two printed folders into
   `data.tokenized_path` and `data.val_tokenized_path`:

    ```bash
    $ cp configs/text/ddp.yaml train.yaml        # or fsdp.yaml, hsdp.yaml; QLoRA: model.quantization: qlora
    ```

5. Train:

    ```bash
    $ bhaskera-train --config train.yaml                           # every visible GPU
    $ CUDA_VISIBLE_DEVICES=0,1 bhaskera-train --config train.yaml  # only GPUs 0 and 1
    ```

    Checkpoints go to `checkpoints/<run name>` and the run is recorded in `~/mlflow-runs`. Set
    `training.max_steps: 10` for a first try; it shows within minutes whether everything is in place.

**Several machines, no scheduler**

Do steps 1 to 4 above, with the copy, the model and the data at the same path on every machine (or on a file system
they all see). Then join the machines into one Ray cluster and start training on the first one:

```bash
# machine 1
$ ray start --head --port=6379 --num-gpus=8
# every other machine
$ ray start --address=<machine-1-ip>:6379 --num-gpus=8

# machine 1: --num-workers is the total number of GPUs
$ export RAY_ADDRESS=<machine-1-ip>:6379
$ bhaskera-train --config train.yaml --num-workers 16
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
OK 2.8.0+cu128 12.8
```

---
icon: material/download
---

# Installation

!!! tip "In plain words"
    On PARAM Rudra ExaAI is already installed: one `module load` line switches it on. The rest of this page is for other clusters and for your own copy. Unknown word? See [Words explained](glossary.md).

```mermaid
flowchart TD
    Q1{ExaAI installed<br/>on the cluster?} -->|yes| Q2{module command?}
    Q2 -->|yes| A[Option A: module]
    Q2 -->|no| A2[Option A without modules]
    Q1 -->|no| Q3{Slurm?}
    Q3 -->|yes| B[Option B: own install]
    Q3 -->|no| C[Option C: no Slurm]
```

Administrators installing for all users: [Set up another cluster](new-cluster.md).

All options install the same tested stack: Python 3.11, PyTorch 2.8 (CUDA 12.8), transformers 5.25, flash-attention 2.8.3. Options B and C need Linux x86-64 with internet for the install and NVIDIA GPUs with a CUDA 12 driver.

## Option A: module

Load the module:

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

| Provided | Location |
|---|---|
| All commands and the Python environment | `PATH` |
| Job scripts, recipes, starter configs, cluster profile, vLLM and SGLang install scripts | `$BHASKERA_KIT` |
| Source | `$BHASKERA_DIR` |
| vLLM 0.11, Prometheus, Grafana | found automatically |

Run folder contents:

```text
clusters/  configs/  recipes/  submit.sh  train.sbatch  tokenize.sbatch  eval.sbatch
serve.sbatch  judge.sbatch  tool.sbatch  install-vllm.sh  install-sglang.sh  make-quickstart.py
```

!!! info "Updates"
    `bhaskera/1.0.0` is updated in place. `./submit.sh` and the dashboard refresh the job scripts in your run folder each time; a changed script is kept as `<name>.before-<date>`. Recipes, data and logs are never changed. Manual refresh: `python -m bhaskera.paths refresh <run folder>`.

vLLM and SGLang are both in the shared install, so there is nothing extra to set up. Choose one with `--engine vllm` or `--engine sglang`. On your own install, add them with `install-vllm.sh` and `install-sglang.sh`.

### Option A without modules

Set these instead of `module load`, with `<prefix>` the install folder:

```bash
export BHASKERA_HOME=<prefix>
export BHASKERA_DIR=<prefix>/src BHASKERA_KIT=<prefix>/share/kit
export BHASKERA_CLUSTER_PROFILE=<prefix>/share/kit/clusters/<cluster>.yaml
export MLFLOW_ALLOW_FILE_STORE=true PATH=<prefix>/venv/bin:$PATH
```

## Option B: own install

From a login node with internet (5–15 minutes). Get the code:

```bash
cd /scratch/<project>/<username>
git clone https://github.com/kishoryd/Bhaskera.git
cd Bhaskera
```

Install with CUDA 12.8:

```bash
BHASKERA_CUDA=12.8 bash setup.sh
```

Pin the tested versions:

```bash
source .venv/bin/activate
uv pip install -r slurm/requirements-paramrudra.lock
```

Tell the job scripts where ExaAI is. Add this line to `~/.bashrc` too:

```bash
export BHASKERA_DIR=/scratch/<project>/<username>/Bhaskera
```

Create your run folder:

```bash
cp -r $BHASKERA_DIR/slurm /scratch/<project>/<username>/bhaskera-runs
```

| Step | Reason |
|---|---|
| Run `setup.sh` inside the clone | It writes `bhaskera-activate.sh` there; jobs source it |
| `BHASKERA_CUDA=12.8` | Login nodes have no GPU; without it a CPU-only PyTorch is installed |
| Lock file | Exact tested versions; newer Ray or grpcio break multi-node start-up (`InvalidAuthToken`) |

flash-attention installs from a prebuilt wheel; it is compiled only on non-x86 machines or another PyTorch.

On a cluster other than PARAM Rudra, add a cluster profile in your run folder:

```bash
mkdir -p .bhaskera
cp clusters/example.yaml .bhaskera/cluster.yaml
```

Edit the partitions, GPUs and memory in `.bhaskera/cluster.yaml`, then check it:

```bash
python -m bhaskera.launcher.cluster_profile show
```

Without a profile, `submit.sh` uses `$BHASKERA_PARTITION` and the hours you give.

## Option C: no Slurm

Install as in Option B on the GPU machine.

=== "One machine"

    Activate the environment:

    ```bash
    cd Bhaskera
    source .venv/bin/activate
    ```

    Download a model:

    ```bash
    python -m bhaskera.downloads get --kind model --repo Qwen/Qwen3-14B --target models/Qwen3-14B
    ```

    Copy the tokenise config and set `model.name`, `data.train_path` and `data.format`:

    ```bash
    cp configs/text/tokenize.yaml tok.yaml
    ```

    Tokenise. It prints the train and validation cache folders:

    ```bash
    bhaskera-tokenize --config tok.yaml
    ```

    Copy the training config and set `model.name` and both cache folders:

    ```bash
    cp configs/text/ddp.yaml train.yaml
    ```

    Train on all visible GPUs:

    ```bash
    bhaskera-train --config train.yaml
    ```

    Or on chosen GPUs:

    ```bash
    CUDA_VISIBLE_DEVICES=0,1 bhaskera-train --config train.yaml
    ```

=== "Several machines"

    Same install, model and data path on every machine.

    On machine 1:

    ```bash
    ray start --head --port=6379 --num-gpus=8
    ```

    On each other machine:

    ```bash
    ray start --address=<machine-1-ip>:6379 --num-gpus=8
    ```

    On machine 1, train with `--num-workers` set to the total GPU count:

    ```bash
    export RAY_ADDRESS=<machine-1-ip>:6379
    bhaskera-train --config train.yaml --num-workers 16
    ```

    When done, on every machine:

    ```bash
    ray stop
    ```

    With several networks, set `NCCL_SOCKET_IFNAME` and `GLOO_SOCKET_IFNAME` to the fast interface before `ray start`.

| Works without Slurm | Needs Slurm |
|---|---|
| Training, tokenising, `bhaskera-data` | `submit.sh` and queue checks |
| MLflow in `~/mlflow-runs` | Automatic restart after a node fault |
| Resume (rerun the same config; `checkpoint.resume_step`) | Dashboard Jobs and Cluster pages |
| Export, `bhaskera-infer`, `bhaskera-evaluate` | Sweeps |

## Verify

```bash
python -c "import torch, flash_attn, bitsandbytes, bhaskera; print('OK', torch.__version__, torch.version.cuda)"
```

```text
OK 2.8.0+cu128 12.8
```

Then, from your run folder, tokenise the sample data:

```bash
./submit.sh tokenize recipes/tokenize-chatml.yaml
```

And run a 10-step test on 1 node for 1 hour:

```bash
./submit.sh recipes/qwen3-14b-qlora-ddp.yaml 1 1
```

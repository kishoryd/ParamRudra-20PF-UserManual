---
icon: material/download
---

# Installation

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

```bash
module load bhaskera/1.0.0
mkdir -p /scratch/<project>/<username>/bhaskera-runs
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

SGLang is not in the shared install. To use `--engine sglang`:

```bash
bash install-sglang.sh /scratch/<project>/<username>/sglang     # login node with internet
export BHASKERA_SGLANG_HOME=/scratch/<project>/<username>/sglang
```

### Option A without modules

```bash
export BHASKERA_HOME=<prefix>
export BHASKERA_DIR=<prefix>/src BHASKERA_KIT=<prefix>/share/kit
export BHASKERA_CLUSTER_PROFILE=<prefix>/share/kit/clusters/<cluster>.yaml
export MLFLOW_ALLOW_FILE_STORE=true PATH=<prefix>/venv/bin:$PATH
```

## Option B: own install

From a login node with internet (5–15 minutes):

```bash
cd /scratch/<project>/<username>
git clone https://github.com/kishoryd/Bhaskera.git && cd Bhaskera
BHASKERA_CUDA=12.8 bash setup.sh
source .venv/bin/activate
uv pip install -r slurm/requirements-paramrudra.lock

export BHASKERA_DIR=/scratch/<project>/<username>/Bhaskera      # add to ~/.bashrc
cp -r $BHASKERA_DIR/slurm /scratch/<project>/<username>/bhaskera-runs
```

| Step | Reason |
|---|---|
| Run `setup.sh` inside the clone | It writes `bhaskera-activate.sh` there; jobs source it |
| `BHASKERA_CUDA=12.8` | Login nodes have no GPU; without it a CPU-only PyTorch is installed |
| Lock file | Exact tested versions; newer Ray or grpcio break multi-node start-up (`InvalidAuthToken`) |

flash-attention installs from a prebuilt wheel; it is compiled only on non-x86 machines or another PyTorch.

On a cluster other than PARAM Rudra, add a cluster profile:

```bash
mkdir -p .bhaskera && cp clusters/example.yaml .bhaskera/cluster.yaml   # edit partitions, GPUs, memory
python -m bhaskera.launcher.cluster_profile show
```

Without a profile, `submit.sh` uses `$BHASKERA_PARTITION` and the hours you give.

## Option C: no Slurm

Install as in Option B on the GPU machine.

=== "One machine"

    ```bash
    cd Bhaskera && source .venv/bin/activate
    python -m bhaskera.downloads get --kind model --repo Qwen/Qwen3-14B --target models/Qwen3-14B
    cp configs/text/tokenize.yaml tok.yaml      # model.name, data.train_path, data.format
    bhaskera-tokenize --config tok.yaml         # prints train and val cache folders
    cp configs/text/ddp.yaml train.yaml         # set model.name and both cache folders
    bhaskera-train --config train.yaml          # all visible GPUs
    CUDA_VISIBLE_DEVICES=0,1 bhaskera-train --config train.yaml
    ```

=== "Several machines"

    Same install, model and data path on every machine.

    ```bash
    ray start --head --port=6379 --num-gpus=8                  # machine 1
    ray start --address=<machine-1-ip>:6379 --num-gpus=8       # each other machine
    export RAY_ADDRESS=<machine-1-ip>:6379                     # machine 1
    bhaskera-train --config train.yaml --num-workers 16        # total GPUs
    ray stop                                                   # every machine, when done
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
# OK 2.8.0+cu128 12.8
```

Then run a 10-step test:

```bash
./submit.sh tokenize recipes/tokenize-chatml.yaml
./submit.sh recipes/qwen3-14b-qlora-ddp.yaml 1 1
```

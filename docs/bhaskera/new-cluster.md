---
icon: material/server-network
---

# Set up another cluster

For administrators installing one shared ExaAI for all users. About an hour, mostly downloads. Cluster-specific settings live in a **cluster profile** and a **modulefile**; no code changes.

```mermaid
flowchart LR
    A[1 Install<br/>install-bhaskera.sh] --> B[2 Cluster profile] --> C[3 Modulefile<br/>or exports] --> D[4 Shared models<br/>and data] --> E[5 GPU tuning] --> F[6 Test as a user]
```

!!! warning "Tested platforms"
    End to end: PARAM Rudra (A100 80 GB, 2 GPUs/node, InfiniBand, Slurm, Lmod, offline compute nodes). Tests and short runs: H100. Other GPUs, non-x86 CPUs and non-12.x CUDA are untested; treat the first job anywhere else as a test.

## Requirements

| Need | Check |
|---|---|
| Slurm with `--gres=gpu:N` | `sinfo -o '%P %G %l'` |
| NVIDIA GPUs, CUDA 12 driver | `nvidia-smi` |
| Linux x86-64 | `uname -m` → `x86_64` |
| Shared file system, same path on login and compute nodes | same `ls` on both |
| Login node with internet (compute nodes need none) | `curl -sI https://pypi.org` |
| `git`, about 15 GB free | `df -h <install folder>` |
| Rights to `chmod a+rX` the install | — |

Optional: Lmod or Environment Modules, `sacctmgr` (job limits on the dashboard), a shared models/data folder. No Slurm: [Installation, Option C](installation.md#option-c-no-slurm).

| Decide | Find with |
|---|---|
| Install path (cannot move later) | — |
| GPUs per node | `scontrol show node <node> \| grep Gres` |
| GPU memory | `nvidia-smi --query-gpu=memory.total --format=csv` |
| CPUs and memory per node to request | `scontrol show node <node>` |
| Fast network interface | `ip -4 addr` on a compute node |
| Partitions, smallest first, with limits | `sinfo -o '%P %D %l'` |

## 1. Install

```bash
git clone https://github.com/kishoryd/Bhaskera.git && cd Bhaskera
REF=main PREFIX=/apps/bhaskera/1.0.0 bash slurm/install-bhaskera.sh
```

| Variable | Effect |
|---|---|
| `REF` | Branch, tag or commit (default `main`) |
| `PREFIX` | Install folder |
| `WITH_CHARTS=0` | Skip Prometheus and Grafana |
| `WITH_EVAL=0` | Skip the benchmark package |
| `WITH_ENGINES=1` | Also install vLLM and SGLang |

| Created under `PREFIX` | Contents |
|---|---|
| `src/` | Source at `REF` |
| `python/`, `venv/` | Python 3.11; PyTorch 2.8 (CUDA 12.8), transformers 5.25, flash-attention 2.8.3, pinned Ray and others |
| `observability/` | Prometheus, Grafana |
| `share/kit/` | Job scripts, recipes, starter configs, cluster profiles |

Expected last line (must show a CUDA build, not `cpu`):

```text
OK  torch 2.8.0+cu128 (CUDA 12.8)  flash-attn 2.8.3  bitsandbytes 0.51.0  transformers 5.25.1  ray 2.56.1  peft 0.22.0
```

!!! note
    Keep `slurm/requirements-paramrudra.lock`: newer Ray or grpcio break multi-node start-up. The installer needs `pypi.org`, `download.pytorch.org` and `github.com`; offline installs are untested.

## 2. Cluster profile

```bash
cp $PREFIX/share/kit/clusters/example.yaml $PREFIX/share/kit/clusters/mycluster.yaml
```

```yaml
name: My Cluster
gpus_per_node: 8
gpu_mem_gb: 80              # used by the memory-fit check
cpus_per_node: 64
mem_per_node: 400G
net_interface: ib0          # "" = not set
docs_url: https://example.org/bhaskera
download_hosts: [login01]   # login nodes with internet
cuda_home: /usr/local/cuda  # nvcc for SGLang
partitions:                 # smallest first
  - {max_nodes: 2,  name: debug, max_hours: 1}
  - {max_nodes: 32, name: gpu,   max_hours: 48}
```

A job goes to the first partition whose `max_nodes` fits. Check:

```bash
BHASKERA_CLUSTER_PROFILE=$PREFIX/share/kit/clusters/mycluster.yaml \
  $PREFIX/venv/bin/python -m bhaskera.launcher.cluster_profile plan 2
# debug 1 8 64 ib0 400G
```

## 3. Modulefile or exports

=== "Lmod"

    ```bash
    mkdir -p <MODULEPATH>/bhaskera
    cp slurm/modulefiles/bhaskera/1.0.0.lua <MODULEPATH>/bhaskera/1.0.0.lua
    ```

    Edit `root`, `BHASKERA_CLUSTER_PROFILE`, `BHASKERA_LOGIN_HOST`, `BHASKERA_LOGIN_PORT` (used for the laptop tunnel command) and the `help` link.

=== "No modules"

    ```bash
    export BHASKERA_DIR=$PREFIX/src
    export BHASKERA_KIT=$PREFIX/share/kit
    export BHASKERA_CLUSTER_PROFILE=$PREFIX/share/kit/clusters/mycluster.yaml
    export MLFLOW_ALLOW_FILE_STORE=true
    export PATH=$PREFIX/venv/bin:$PATH
    ```

`$PREFIX/src/bhaskera-activate.sh` loads `cuda/12.8` if present. Rename it if your module differs; a failed load is silent.

## 4. Shared models and data (optional)

```bash
mkdir -p $(dirname $PREFIX)/models $(dirname $PREFIX)/data
chmod -R a+rX $(dirname $PREFIX)/models $(dirname $PREFIX)/data
```

The dashboard lists them under *Shared on this cluster* (or folders in `BHASKERA_MODELS`, `BHASKERA_DATA`). Name tokenised folders `<dataset>_<model>_seq<length>_train` / `_val`.

## 5. GPU tuning

| Setting | Where | Default |
|---|---|---|
| `gpu_mem_gb` | profile | 80 |
| `peak_tflops_per_gpu` | recipe `monitoring.metrics` | 312 (A100 bf16); set your GPU's for correct MFU |
| `net_interface` | profile | — (wrong value makes NCCL slow or hang) |

## 6. Test as an ordinary user

```bash
module load bhaskera/1.0.0
python -c "import torch, flash_attn, bitsandbytes, bhaskera; print('OK', torch.__version__, torch.version.cuda)"
mkdir -p ~/bhaskera-runs && cp -r $BHASKERA_KIT/. ~/bhaskera-runs/ && cd ~/bhaskera-runs
DRY_RUN=1 ./submit.sh recipes/qwen3-14b-qlora-ddp.yaml 1 1     # RESULT: OK, or only placeholder failures
```

- [ ] Tokenise a few hundred examples for a small model
- [ ] Train 10 steps on 1 node; log ends with `training exit code: 0`
- [ ] Dashboard shows the run, loss curve and GPU energy
- [ ] Repeat on 2 nodes (network problems only show here)

Users set nothing: the Slurm account is looked up and `~/bhaskera-runs` is created on first start. Jobs are refused below 1 GB free; the page warns below 20 GB in home. Per-user quotas are not visible, so advise run folders on the large file system.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No CUDA toolkit in jobs | CUDA module name differs | Edit `bhaskera-activate.sh` |
| Multi-node hangs or is slow | Wrong `net_interface` or firewall | Check `ip -4 addr`; `NCCL_DEBUG=INFO` |
| `InvalidAuthToken` | Ray/grpcio too new | Reinstall with the lock file |
| "invalid account" | No Slurm account found | `export SLURM_ACCOUNT=<account>` |
| Rejected for memory | Small default memory | Set `mem_per_node` |
| `--exclusive` not allowed | Site policy | Remove the line from `share/kit/train.sbatch` |
| No job slots shown | No `sacctmgr` | Limit checks are skipped |
| Fit check wrong | GPUs not 80 GB | Set `gpu_mem_gb` |
| Node skipped for days | Node check found a hardware fault | Report to the hardware team |

## Updating

```bash
bash scripts/update_central.sh          # as the install owner
```

Fetches the new code, checks that dependencies are unchanged, keeps a dated backup, updates source, job scripts, recipes and modulefile, and verifies the module loads. Refuses while ExaAI jobs run. If dependencies changed, rebuild with `install-bhaskera.sh` into a new folder and repoint the modulefile's `root`.

Manual update: `git -C $PREFIX/src checkout <ref>`, copy `$PREFIX/src/slurm/` into `$PREFIX/share/kit/`, then `chmod -R a+rX $PREFIX`. Users' run folders pick up the new scripts automatically. Restart dashboards to load new code.

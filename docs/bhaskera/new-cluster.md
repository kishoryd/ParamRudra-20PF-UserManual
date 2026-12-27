---
icon: material/server-network
---

# Set up ExaAI on another cluster

This page is for the person who installs ExaAI once, for everybody on a cluster. Users never do these steps: they only run
`module load bhaskera/1.0.0`.

Everything that is particular to your cluster goes into two small files, a **cluster profile** and a **modulefile**. The code
itself is never changed.

Plan for about an hour. Most of it is downloading.

```mermaid
flowchart LR
    A[1 Check the cluster] --> B[2 Install ExaAI] --> C[3 Install vLLM] --> D[4 Cluster profile] --> E[5 Modulefile] --> F[6 Shared models and data] --> G[7 Test as a user]
```

!!! warning "What has been tested"
    Fully tested on PARAM Rudra: A100 80 GB, 2 GPUs per node, InfiniBand, Slurm, Lmod, compute nodes without internet.
    Tests and short runs on H100. Anything else is untested, so treat your first jobs as tests.

## Step 1. Check the cluster

Run these on a login node. Every line must give the answer shown, or ExaAI will not work as described.

| You need | Run | You should see |
|---|---|---|
| Slurm that hands out GPUs | `sinfo -o '%P %G %l'` | partitions with `gpu:N` |
| NVIDIA GPUs with a CUDA 12 driver | `nvidia-smi` on a GPU node | CUDA Version 12.x or newer |
| Linux on x86-64 | `uname -m` | `x86_64` |
| One file system seen at the same path on login and compute nodes | `ls <folder>` on both | the same files |
| A login node with internet (compute nodes need none) | `curl -sI https://pypi.org` | `HTTP/2 200` |
| About 40 GB free where ExaAI will live | `df -h <folder>` | 40G or more free |

Then write down these facts about your cluster. You need them in step 4.

| Fact | How to find it |
|---|---|
| GPUs per node | `scontrol show node <gpu node> \| grep Gres` |
| Memory of one GPU | `nvidia-smi --query-gpu=memory.total --format=csv` |
| CPUs and memory to ask for on each node | `scontrol show node <gpu node>` (CPUTot, RealMemory) |
| The fast network interface | `ip -4 addr` on a compute node (often `ib0`) |
| The GPU partitions, their node limits and time limits | `sinfo -o '%P %D %l'` and `sacctmgr show qos` |
| Which login nodes have internet | `curl -sI https://pypi.org` on each |
| The address and port users ssh to from their laptops | your cluster's user guide |

Choose the install folder now. It cannot be moved later. This page calls it `PREFIX`, for example `/apps/bhaskera/1.0.0`.

## Step 2. Install ExaAI

On a login node with internet, as the user who will own the install:

```bash
git clone https://github.com/CDACIndia/ExaAI.git
cd ExaAI
PREFIX=/apps/bhaskera/1.0.0 bash slurm/install-bhaskera.sh
```

This takes 20 to 40 minutes. It builds its own Python, so nothing on the system is changed. The last line must name a CUDA
build of PyTorch, like this:

```text
OK  torch 2.8.0+cu128 (CUDA 12.8)  flash-attn 2.8.3  bitsandbytes 0.51.0  transformers 5.25.1  ...
```

If it says `cpu` instead of a CUDA version, stop: the install cannot use the GPUs.

What you now have in `PREFIX`:

| Folder | What it is |
|---|---|
| `src/` | the ExaAI code |
| `python/`, `venv/` | Python 3.11 with PyTorch, transformers, Ray and the rest, at tested versions |
| `observability/` | Prometheus and Grafana, for the charts on the Ray Dashboard |
| `share/kit/` | job scripts, recipes, starter configs and cluster profiles; every user gets a copy |

Options, set in front of the command:

| Option | What it does |
|---|---|
| `REF=<tag or branch>` | install another version, for example `REF=v1.0.0` for the release (default `main`) |
| `WITH_CHARTS=0` | leave out Prometheus and Grafana |
| `WITH_EVAL=0` | leave out the benchmark package |

!!! note
    The installer uses `slurm/requirements-paramrudra.lock`. Keep it: newer Ray or grpcio versions break jobs on more
    than one node. The installer needs `pypi.org`, `download.pytorch.org` and `github.com`.

## Step 3. Install vLLM (for chat servers and sharing)

ExaAI can chat with models without vLLM, using Ray Serve. vLLM is faster and is needed to share a model with other people
through API keys. It lives in its own environment next to the main one:

```bash
cd $PREFIX/src
bash slurm/install-vllm.sh $PREFIX/vllm
```

It installs vLLM with its own PyTorch, the FlashInfer kernels built in advance (compute nodes usually cannot build them),
and the small plugins ExaAI needs. Users notice nothing: `--engine vllm` and the Start inference form find it in
`$PREFIX/vllm`.

## Step 4. Write the cluster profile

The cluster profile tells ExaAI about your hardware and queues. Copy the example and fill in what you wrote down in step 1:

```bash
cp $PREFIX/share/kit/clusters/example.yaml $PREFIX/share/kit/clusters/mycluster.yaml
```

A filled-in profile looks like this:

```yaml
name: My Cluster              # shown on the dashboard
gpus_per_node: 4
gpu_mem_gb: 80                # memory of one GPU
gpu_name: H100 80GB
peak_tflops: 989              # bf16 peak of one GPU (A100 312, H100 989)
nvlink: true                  # false if the GPUs of a node are joined only by PCIe
network: infiniband           # or ethernet
cpus_per_node: 64             # what each job asks for on a node
mem_per_node: 400G
net_interface: ib0            # the fast interface from step 1
download_hosts: [login01, login02]   # login nodes with internet
partitions:                   # smallest jobs first
  - {max_nodes: 2,  name: debug, max_hours: 1}
  - {max_nodes: 32, name: gpu,   max_hours: 48}
docs_url: https://example.org/exaai   # where the dashboard's help links point
```

What the less obvious lines do:

- **partitions:** a job goes to the first partition whose `max_nodes` is large enough, and is refused before it is
  submitted if it asks for more hours than `max_hours`. List them from the smallest to the largest.
- **download_hosts:** when the dashboard runs on a login node without internet, its downloads from Hugging Face run on one
  of these instead. Users then never need to care which login node they land on.
- **net_interface:** a wrong name makes jobs on several nodes slow or hang. Leave it `""` if you are unsure; NCCL then
  picks one itself.
- **runs_folder** (optional): where new users get their run folder, for example `/scratch/{home_tail}/bhaskera-runs` when
  home folders are small. The default is `~/bhaskera-runs`.
- **gpu_types** (optional): for a cluster with more than one kind of GPU. See the commented example in `example.yaml`.

Check it. This prints the partition, GPUs per node, CPUs, interface and memory that a 2-node job would get:

```bash
BHASKERA_CLUSTER_PROFILE=$PREFIX/share/kit/clusters/mycluster.yaml \
  $PREFIX/venv/bin/python -m bhaskera.launcher.cluster_profile plan 2
```

## Step 5. Make the module

The module is how users switch ExaAI on. Copy the modulefile into a folder on your `MODULEPATH`:

```bash
mkdir -p <MODULEPATH folder>/bhaskera
cp $PREFIX/src/slurm/modulefiles/bhaskera/1.0.0.lua <MODULEPATH folder>/bhaskera/1.0.0.lua
```

Open the copy and change these lines to your cluster:

| Line | Set it to |
|---|---|
| `local root = ...` | your `PREFIX` |
| `BHASKERA_CLUSTER_PROFILE` | the profile from step 4 |
| `BHASKERA_LOGIN_HOST`, `BHASKERA_LOGIN_PORT` | the address and port users ssh to from their laptops. The dashboard builds its laptop command from these |
| the `help` text and its link | your cluster's name and user guide |

The jobs load `cuda/12.8` if that module exists. If your CUDA module has another name, change it in
`$PREFIX/src/bhaskera-activate.sh`. A load that fails is silent.

Without Lmod or Environment Modules, users put these lines in their `~/.bashrc` instead:

```bash
export BHASKERA_HOME=$PREFIX BHASKERA_DIR=$PREFIX/src BHASKERA_KIT=$PREFIX/share/kit
export BHASKERA_CLUSTER_PROFILE=$PREFIX/share/kit/clusters/mycluster.yaml
export BHASKERA_LOGIN_HOST=<address> BHASKERA_LOGIN_PORT=<port>
export MLFLOW_ALLOW_FILE_STORE=true PATH=$PREFIX/venv/bin:$PATH
```

Finally let everybody read the install:

```bash
chmod -R a+rX $PREFIX
```

## Step 6. Shared models and data (optional)

Models and data that everybody may use go into two folders next to the install. The dashboard lists them under
*Shared on this cluster*:

```bash
mkdir -p $(dirname $PREFIX)/models/text $(dirname $PREFIX)/models/multimodal $(dirname $PREFIX)/data
chmod -R a+rX $(dirname $PREFIX)/models $(dirname $PREFIX)/data
```

Put each model in its own folder, as downloaded from Hugging Face. To keep them somewhere else, set `BHASKERA_MODELS` and
`BHASKERA_DATA` in the modulefile. Tokenised data that should appear as ready to use is named
`<dataset>_<model>_seq<length>_train` and `..._val`.

## Step 7. Test as an ordinary user

Log in as a normal user, not as the install owner, and check each line before telling people about it.

1. **The module loads and sees the GPUs' software:**
   ```bash
   module load bhaskera/1.0.0
   python -c "import torch, flash_attn, bhaskera; print('OK', torch.__version__, torch.version.cuda)"
   ```
2. **The dashboard starts.** Run `bhaskera-dashboard ray`. It prints a command for the laptop. Run that on a laptop and open
   `http://localhost:8265`. The page should show your cluster's name and partitions.
3. **A job would be accepted:**
   ```bash
   cd ~/bhaskera-runs
   DRY_RUN=1 ./submit.sh recipes/qwen3-14b-qlora-ddp.yaml 1 1
   ```
   It ends with every check passed and nothing submitted.
4. **Training runs.** Train a small model for 10 steps on 1 node, from the dashboard or with `./submit.sh`. The job log
   ends with `training exit code: 0`, and the run appears in MLflow with a loss curve.
5. **Training runs on 2 nodes.** Repeat on 2 nodes. Network problems only show up here.
6. **A chat server starts.** Start inference for a small model. The chat window answers.

Users set nothing themselves. Their Slurm account is looked up, and their run folder is made on first start.

## When something goes wrong

| What you see | Why | What to do |
|---|---|---|
| Jobs find no CUDA toolkit | the CUDA module has another name | change it in `bhaskera-activate.sh` |
| Jobs on several nodes hang or are slow | wrong `net_interface`, or a firewall between nodes | check `ip -4 addr`; run once with `NCCL_DEBUG=INFO` |
| `InvalidAuthToken` when a job starts | Ray or grpcio too new | reinstall; keep the lock file |
| "invalid account" | no Slurm account found for the user | the user sets `export SLURM_ACCOUNT=<account>` |
| Jobs refused for memory | `mem_per_node` larger than the nodes allow | lower `mem_per_node` |
| `--exclusive` not allowed | site policy | remove that line from `share/kit/train.sbatch` |
| The "will it fit" check is wrong | GPUs are not 80 GB | set `gpu_mem_gb` |
| Downloads fail on the dashboard | no `download_hosts`, or none of them can be reached | list login nodes with internet in the profile |
| The laptop command points at the wrong address | `BHASKERA_LOGIN_HOST` or `_PORT` not set | set both in the modulefile |
| Job limits are not shown on the page | `sacctmgr` is not available | nothing to do; the checks are skipped |

## Updating later

As the install owner, on a login node with internet:

```bash
export MODULES=<MODULEPATH folder>/bhaskera      # where you put 1.0.0.lua in step 5
bash $PREFIX/src/scripts/update_central.sh          # the release (v1.0.0)
bash $PREFIX/src/scripts/update_central.sh main     # or main
```

The script finds the install through the modulefile's `root` line, so `MODULES` must point at the folder that holds it.

It installs only versions that passed every check on GitHub, keeps a dated backup and tells you how to go back, updates the
code, job scripts, recipes and modulefile, and checks that the module still loads. It refuses while ExaAI jobs are running.
If the new version needs different packages, it says so; then install that version with `install-bhaskera.sh` into a new
folder and point the modulefile's `root` at it.

Dashboards, gateways and chat servers that are already running keep the old code until they are started again. Users' run
folders pick up the new job scripts by themselves.

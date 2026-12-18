---
icon: material/lifebuoy
---

# Troubleshooting

## Common errors

| Symptom (in the job log) | Cause | What to do |
|---|---|---|
| `InvalidAuthToken: Authentication token is missing or incorrect`, job ends after ~15 s | Ray newer than 2.56 in your own installation | Install the pinned versions from [Installation](installation.md#option-b-your-own-installation) |
| `Timed out while waiting for GCS to become available` | Ray could not start on the job's first node | Resubmit; if it repeats on the same node, exclude it (below) |
| `torch.version.cuda` is `None`, or `CUDA built: None` after `setup.sh` | `setup.sh` ran on a login node without `BHASKERA_CUDA=12.4` | Delete `.venv` and rerun `BHASKERA_CUDA=12.4 bash setup.sh` |
| `preflight reported FAIL` from `submit.sh` | The run does not fit in GPU memory as configured | Use the QLoRA or Pipeline recipe, more stages, or `batch_size: 1` |
| `CUDA out of memory` | Model or batch too large for the strategy | As above; lower `batch_size` and raise `grad_accum` |
| `node running low on memory` (Ray kills workers) | Host RAM (about 187 GB per node) exhausted while loading a very large model | Use the Pipeline recipe for that model |
| `invalid device ordinal` | A GPU on one node failed to start | Resubmit with that node excluded |
| `DistBackendError` or an NCCL timeout | Network fault or a hung process | Resubmit; if it repeats on one node, exclude it |
| `oom_kill` events in a tokenize job | The tokenize job ran with a small default memory | Use the provided `tokenize.sbatch` (`--exclusive --mem=180G`) |
| `Invalid account or account/partition combination specified` from `submit.sh` | The Slurm account ExaAI used is not one of yours | See [Slurm account not found](#slurm-account-not-found) |
| `Address already in use` when starting the dashboard | Another program on the login node uses the port | See [Port already in use](#port-already-in-use) |
| vLLM fails with `limit_mm_per_prompt` or does not know `Qwen3VL...` | vLLM older than 0.11 | Use the shared vLLM (0.11) or reinstall with `install-vllm.sh` |
| Qwen2.5-Omni on vLLM gives empty answers or "the engine cut the answer off" | vLLM installed without its audio extras | Reinstall with `install-vllm.sh`, which adds `vllm[audio]` |
| A DDP image-classifier job stops with "parameters that were not used in producing loss" | An older ExaAI; a classifier part the loss never uses (DINOv2's `mask_token`) | Update: those parameters are now frozen |
| Context parallelism runs out of memory at 64k tokens | An older ExaAI computed the loss over all logits at once | Update: the loss is now made in 4,096-token pieces |
| The node check stops a job: `only N GiB of host memory free (… held in /dev/shm by files that jobs of … left behind)` | Jobs of other users were killed and left shared memory on that node | Resubmit: the node is skipped for 24 hours. Tell the cluster staff the node name so they can clear `/dev/shm`. ExaAI's own jobs now free theirs when they end |
| A job shows *Failed* although you ran it again and it worked | An older ExaAI did not link the two | Update: a failure followed by a completed job of the same name and kind counts as resolved |
| You want to know why a job ended | | `bhaskera-diagnose <log>`: says finished, cancelled, stopped by the node check, or the cause of the failure, with the log line |
| Training between nodes seems slow | Check that NCCL uses InfiniBand | Run `bhaskera-diag` in a job with `NCCL_DEBUG=INFO`: look for `Using network IB`. 8.5 to 9 GB/s bus bandwidth between two PARAM Rudra nodes is normal |

### Excluding a faulty node

Find the node behind a failing worker from the address in the log (`ip=172.41.x.y`):

```bash
$ grep -w 172.41.x.y /etc/hosts
172.41.x.y cbgpuXXXX-ib0 cbgpuXXXX-ib0.cdacb.in
```

Then keep your jobs off it. `submit.sh` passes `BHASKERA_EXCLUDE` to `sbatch --exclude`:

```bash
$ export BHASKERA_EXCLUDE=cbgpuXXXX          # comma-separated for several nodes
$ ./submit.sh recipes/<recipe>.yaml 8 12
```

!!! note
    The `SBATCH_EXCLUDE` environment variable is not applied on PARAM Rudra; use `BHASKERA_EXCLUDE`
    (or `--exclude=` when calling `sbatch` yourself).

## Slurm account not found

Slurm charges every job to an account. On some clusters it is your login name, on others a project name, and you may belong to several. ExaAI looks it up for you: your login name if it is one of your accounts, otherwise your default account. If you see `Invalid account or account/partition combination specified`, the message that follows lists the accounts you have. Pick one and submit again:

```bash
export SLURM_ACCOUNT=<account>
./submit.sh recipes/<recipe>.yaml 8 12
```

To see which account ExaAI would use, run `python -m bhaskera.launcher.account` (it prints the account and says why). If Slurm lists no account for you at all, ask the cluster administrators to add you to a project.

## Connection refused or reset in the tunnel window

- `channel 3: open failed: connect failed: Connection refused` right after a start: the browser asked before the page was listening. It stops by itself within seconds.
- If it goes on, the port in your command and the page's port differ: run `bhaskera-dashboard ray --info` on the login node and use the command it prints.
- `client_loop: send disconnect: Connection reset by peer`: the network dropped the SSH connection. Run the same command again.

## Port already in use

The page listens on the port named by `--hub-port` in your command. An old dashboard of yours on that port is stopped by itself. If another program holds it, the dashboard says so and prints the command that fits the free port.

## Training crashes at the first step with "device-side assert triggered"

The data was prepared with another model's tokenizer, so its token ids do not match the model (for example data made for Param-1-2.9B used with Qwen3-30B-A3B). Recipes are now checked when they are made and before a job is queued, and such data is refused with both model names. For an older recipe, prepare the data again for its model (**Registry, Prepare data**).

## The tunnel command looks different in screen or tmux

The command your laptop needs includes the address you log in with (for example `paramrudra.cdacb.in`) and its SSH port. The module tells ExaAI both. A shell that never loaded the module, which is what you get in a `screen` or `tmux` session that was started in another window, does not know them and used to print the name of the login node instead, which a laptop usually cannot reach.

ExaAI now saves the address the first time it learns it, so the command is the same in every shell afterwards. A shell that still does not know it says so. Load the module in that shell (`module load bhaskera`), or give the address once:

```bash
bhaskera-dashboard --login-node paramrudra.cdacb.in --login-port 4422
```

## Landing on a login node without internet

Some login nodes have no internet (on PARAM Rudra, only login01, login02, login03 and login05 have it). The dashboard needs internet to download models and datasets. The command printed for your laptop therefore goes to one of the login nodes that have it (the ones listed as `download_hosts` in the cluster profile; which one depends on your user id, so people spread out and you always get the same). If you start `bhaskera-dashboard ray` on a node without internet, it moves you to one that has it and tells you. `--stay` keeps you where you are.

## Known Limitations

- **A real hardware fault cannot be produced on demand.** The automatic restart was tested two ways: a GPU error raised inside the job
  (the job named the node, was submitted again without it and resumed), and a training process killed with `kill -9` (Ray restarted
  the processes in the same job and resumed from the last checkpoint). A GPU that really dies has not been seen yet.
- **Image classifiers have no Chat or Register on the dashboard**: they are not chat models. Their accuracy is in the job log and MLflow, and
  the saved model is an ordinary Hugging Face folder in the checkpoint folder.
- **MoE models are slow outside the Pipeline strategy and expert parallelism** (0.2–1.7% MFU), because the standard expert code
  processes experts one at a time. Use the Pipeline recipes for MoE models, or `expert_parallel` with DDP and LoRA
  (see [Parallelism](parallelism.md#expert-parallelism-mixture-of-experts-ddp)).
- **Context parallelism is experimental** and slower per token than plain DDP; it is for sequences that do not fit otherwise.
- **SGLang serves text only.** A model that reads images, video or audio is served with Ray Serve or vLLM (0.11 or newer for Qwen3-VL).

## Quick Reference

| Task | Command |
|---|---|
| Load ExaAI | `module load bhaskera/1.0.0` (own installation: `source $BHASKERA_DIR/.venv/bin/activate`) |
| Get the job scripts and recipes | `mkdir -p /scratch/<project>/<username>/bhaskera-runs && cp -r $BHASKERA_KIT/. /scratch/<project>/<username>/bhaskera-runs/` |
| Download a model (login node) | `python -m bhaskera.downloads get --kind model --repo <org>/<model> --target /scratch/<project>/<username>/models/<model>`, or **Registry**, *Download a model* |
| Tokenise | `./submit.sh tokenize recipes/tokenize-chatml.yaml` |
| Train (recipe, nodes, hours) | `./submit.sh recipes/<recipe>.yaml 8 12` |
| Follow the log | `tail -f logs/<recipe>_<jobid>.out \| grep -E '\[step\|eval\|exit code'` |
| Check a recipe without submitting | `python -m bhaskera.launcher.preflight --config recipes/<recipe>.yaml --num-gpus 16` |
| MLflow dashboard | `bhaskera-dashboard start --port 5055` / `status` / `tunnel` / `stop` |
| ExaAI Dashboard: jobs, start, chat | `bhaskera-dashboard ray` (see [ExaAI Dashboard](homepage.md)) |
| Chat with a trained run | `./submit.sh serve --run <run id>` (`--engine auto` picks Ray Serve, vLLM or SGLang) |
| Benchmark a trained run | `./submit.sh eval --run <run id> --tasks arc_easy,hellaswag --limit 200` |
| Continue a run that stopped | `./submit.sh resume --run <run id>` (add `--step N` to go back) |
| Save a trained model in the registry | `python -m bhaskera.launcher.register add --run <run id> --name <model> --alias champion` (see [Model Registry](registry.md)) |
| Judge a model, or run code tests | `./submit.sh judge --run <run id> --judge-model <folder> --mode pairwise` (see [Export, Recommend and Serve](export-and-serve.md)) |
| Export a merged model | `./submit.sh tool export merge --run <run id> --out <folder>` |
| Hyperparameter sweep | `bhaskera-sweep plan\|submit\|report sweep.yaml` |
| Check and clean a data file | `bhaskera-data inspect\|clean\|convert\|dedupe\|filter\|split` |
| Evaluate on pictures, video or audio | `bhaskera-evaluate media --run <run id> --data val.jsonl` |
| Every option of every command | [Command Reference](cli.md) |

## The MLflow link says the site cannot be reached

The page's links to MLflow and to each job's Ray Dashboard use addresses like `mlflow.localhost:8265`, which go through the same SSH tunnel as the page itself.

- If the page opens but `mlflow.localhost` is refused, the browser may be trying the IPv6 address (`::1`) while your tunnel listens on IPv4 only. Add a second forward to the
  SSH command, `-L [::1]:8265:localhost:<port>` (the same port as the first `-L`), or use Chrome or Firefox, which resolve `*.localhost` themselves.
- If the MLflow entries are greyed out, MLflow is still starting (the page starts it in the background); wait a few seconds. Restart the page if it does not come.
- The ExaAI dashboard's **Models** and **Runs** sections do not need MLflow's page: they read the same files directly.
## Many of your python processes on a login node

Older versions left the dashboard's MLflow running when the page was not closed cleanly (a killed page or a dropped SSH connection), each with four worker processes, so a login node could collect gigabytes of them over a few weeks. ExaAI now stops MLflow with its page and clears these leftovers the next time you open the dashboard on that login node. To clear them without opening the page:

```bash
module load bhaskera
python -c "from bhaskera.launcher import dashboard; print(dashboard.sweep_orphan_mlflow(), 'stopped')"
```

It only stops MLflow servers whose page is gone, on the login node you run it on.

## "module bhaskera is unknown"

On PARAM Rudra the module is found on every login node except login04, whose `MODULEPATH` lacks `/home/apps/AIStack` (a setup difference on that node, not an ExaAI fault). Use another login node, or add the path yourself: `module use /home/apps/AIStack`, then load it. If it is unknown elsewhere, the module cache may be out of date: `module --ignore_cache load bhaskera/1.0.0`. This also happens for a few minutes after a new version is installed, until the system refreshes its module list.

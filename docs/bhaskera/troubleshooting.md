---
icon: material/lifebuoy
---

# Troubleshooting

To find why a job ended: `bhaskera-diagnose <log>` reports finished, cancelled, stopped by the node check, or the cause of the failure with the log line. The dashboard shows the same in the job's side panel.

## Submitting

| Symptom | Cause | Fix |
|---|---|---|
| `preflight reported FAIL` | Does not fit GPU memory as configured | QLoRA or Pipeline recipe, more stages, or `batch_size: 1` |
| `Invalid account or account/partition combination` | Wrong Slurm account | [Slurm account not found](#slurm-account-not-found) |
| "module bhaskera is unknown" | login04 lacks `/home/apps/AIStack`, or stale module cache | Use another login node or `module use /home/apps/AIStack`; `module --ignore_cache load bhaskera/1.0.0` |
| `oom_kill` in a tokenise job | Too little memory requested | Use the shipped `tokenize.sbatch` (`--exclusive --mem=180G`) |

### Slurm account not found

ExaAI uses your login name if it is one of your accounts, otherwise your default account. The error lists your accounts.

```bash
python -m bhaskera.launcher.account          # shows the account ExaAI would use and why
export SLURM_ACCOUNT=<account>
```

No accounts listed: ask the administrators to add you to a project.

## Training

| Symptom | Cause | Fix |
|---|---|---|
| `InvalidAuthToken`, job ends after ~15 s | Ray newer than 2.56 in your own install | Reinstall the pinned versions ([Installation](installation.md#option-b-own-install)) |
| `Timed out while waiting for GCS` | Ray failed to start on the first node | Resubmit; exclude the node if it repeats |
| `torch.version.cuda` is `None` | `setup.sh` ran on a login node without `BHASKERA_CUDA=12.8` | Delete `.venv`, rerun with `BHASKERA_CUDA=12.8` |
| `CUDA out of memory` | Model or batch too large | Lower `batch_size`, raise `grad_accum`, or change strategy |
| `node running low on memory` | Host RAM exhausted loading a very large model | Use the Pipeline recipe |
| `device-side assert triggered` at step 1 | Data tokenised for a different model | Prepare the data again for this model |
| `invalid device ordinal` | A GPU failed to start | Exclude the node |
| `DistBackendError`, NCCL timeout | Network fault or hung process | Resubmit; exclude the node if it repeats |
| Node check: `only N GiB of host memory free (… /dev/shm …)` | Other users' killed jobs left shared memory | Resubmit (node skipped 24 h); report the node to staff |
| Slow between nodes | NCCL not on InfiniBand | `bhaskera-diag` with `NCCL_DEBUG=INFO`; expect `Using network IB` and 8.5–9 GB/s between two nodes |

### Exclude a faulty node

```bash
grep -w 172.41.x.y /etc/hosts               # node behind ip= in the log
export BHASKERA_EXCLUDE=cbgpuXXXX           # comma-separated
./submit.sh recipes/<recipe>.yaml 8 12
```

`SBATCH_EXCLUDE` is not applied on PARAM Rudra; use `BHASKERA_EXCLUDE`. Nodes that fail the node check are skipped automatically for 24 hours.

## Serving

| Symptom | Cause | Fix |
|---|---|---|
| vLLM: `limit_mm_per_prompt` or unknown `Qwen3VL…` | vLLM older than 0.11 | Use the shared vLLM or `install-vllm.sh` |
| Qwen2.5-Omni on vLLM gives empty answers | vLLM without audio extras | Reinstall with `install-vllm.sh` |
| vLLM refuses the GPU count | Attention heads must divide the GPU count | Choose a GPU count that fits |
| vLLM on 2 GPUs stops while starting: `custom_all_reduce.cuh ... invalid argument` | Direct GPU-to-GPU copies fail on that node | Start it again on another node, or set `BHASKERA_VLLM_ARGS=--disable-custom-all-reduce` |

## Dashboard and tunnel

| Symptom | Cause | Fix |
|---|---|---|
| `channel 3: open failed: … Connection refused` right after start | Browser asked before the page listened | Wait a few seconds |
| Same message continues | Tunnel and page ports differ | Use the command from `bhaskera-dashboard ray --info` |
| `Connection reset by peer` | SSH dropped | Run the command again |
| `timed out during banner exchange` | Too many SSH connections at once | Wait a minute |
| `mlflow.localhost` refused | Browser uses IPv6 `::1` | Add `-L [::1]:8265:localhost:<port>`, or use Chrome/Firefox |
| MLflow entries greyed out | MLflow still starting | Wait; restart the page if it persists |
| The page feels slow or stops updating for a while | Something it asks the cluster takes long | In the browser's developer tools, open Network, click `api/state` and look at Timing: each part (`squeue`, `runs`, `partitions` …) and `app` is in milliseconds. For a record over time, start the page with `BHASKERA_TIMING_LOG=~/dash-timing.log bhaskera-dashboard ray --here`; each line is one request or one start-up step |
| Tunnel command shows a node name in screen/tmux | Module not loaded in that shell | `module load bhaskera`, or `bhaskera-dashboard --login-node paramrudra.cdacb.in --login-port 4422` once |
| Many python processes on a login node | Leftover MLflow from pages that did not close cleanly | Opening the page clears them; or run the command below |

```bash
python -c "from bhaskera.launcher import dashboard; print(dashboard.sweep_orphan_mlflow(), 'stopped')"
```

### Port already in use

The page listens on `--hub-port`. An old copy of yours is stopped automatically; if another program holds the port, the dashboard prints a command with a free one.

### Landing on a login node without internet

The printed laptop command targets a node from `download_hosts` in the cluster profile (chosen by user id, so it stays the same for you). Starting `bhaskera-dashboard ray` on a node without internet moves you to one that has it; `--stay` keeps you where you are.

## Known limitations

| Limitation | Detail |
|---|---|
| Real hardware faults | Recovery was tested with injected GPU errors and `kill -9`; a real GPU failure has not been observed |
| Image classifiers | No chat or register; accuracy is in the log and MLflow |
| Context parallelism | Experimental; slower per token than DDP |

---
icon: material/monitor-dashboard
---

# Monitor a run

Follow a run in its log, in MLflow or in the dashboard. In a healthy run `loss` goes down and then levels off.

| Where | Shows | Use for |
|---|---|---|
| Job log | One line per step; node summary every 10 steps | Quick check |
| MLflow | Curves for the job and each node; kept after the job | Comparing runs |
| Ray Dashboard | Live nodes, CPU, memory, GPU, worker logs | A running job |

## Step log

```bash
squeue -u $USER
tail -f logs/<recipe>_<jobid>.out | grep --line-buffered -E '\[step|eval|exit code'
```

```text
[epoch 0][step 10] loss=1.0350 lr=2.01e-05 grad_norm=0.2650 tok/s=27620 MFU=35.7% HFU=53.0% pad=0% step_s=4.81 MFU_step=35.2% mem=16.0/16.3GiB
[epoch 0][step 10] eval_loss=1.5705 eval_acc=0.6557
[step 30] nodes=5 gpus=10 gpu_util=94/98/99% (min/mean/max) gpu_mem_max=17.7GiB temp_max=58C
```

| Field | Meaning |
|---|---|
| `loss` | Training loss (lower is better) |
| `eval_loss`, `eval_acc` | Validation loss and next-token accuracy |
| `lr`, `grad_norm` | Learning rate; update size (sudden jumps are a warning) |
| `tok/s` | Real (non-padding) tokens per second, all GPUs |
| `MFU` / `HFU` | Model / hardware FLOPs utilisation |
| `pad` | Padding share of each batch |
| `step_s` | Step time |
| `mem` | Peak GPU memory on the busiest GPU, allocated / reserved |
| `slowest=rN` | The lagging rank, when one lags |
| `gpu_util` min/mean/max | A low minimum means one GPU is waiting |

Summary interval: `monitoring.metrics.node_stats_every_n_steps` (0 disables).

!!! warning
    Slurm may report `COMPLETED` even when training failed. A good run ends with `=== training exit code: 0 ===`.

## GPU energy

Each run records total GPU power every 10 steps; energy (kWh) is the area under that curve, from the first to the last reading.

| Shown as | Where |
|---|---|
| GPU energy used | Run details |
| GPU energy | Runs table column |
| GPU energy so far | Running job |

GPUs only: CPUs, memory, cooling and network are excluded. Runs from older versions show a dash.

## Dashboard access

```mermaid
flowchart LR
    L[Laptop<br/>localhost:8265] -->|ssh tunnel| N[Login node<br/>bhaskera-dashboard ray]
    N --> M[MLflow]
    N --> R1[Job A<br/>Ray Dashboard + Grafana]
    N --> R2[Job B<br/>Ray Dashboard + Grafana]
```

On a login node:

```bash
bhaskera-dashboard ray --info               # prints the one command for your laptop
```

Run the printed command on your laptop, keep it open, and browse to <http://localhost:8265>. The page lists your running jobs with links to their Ray Dashboard, Grafana charts and MLflow. New jobs appear and finished ones disappear on their own. The same tunnel carries the API for [shared models](sharing.md#from-your-laptop).

| Option | Effect |
|---|---|
| `--job <jobid>` | One job only, including jobs not started with `submit.sh` |
| `--node login03` | Always land on that login node (adds a second hop) |
| `--hub-port <port>`, `--api-port <port>` | Fixed ports (the printed command already sets them) |
| `--stop` | Stops the running dashboard, for everyone on the account |
| `ssh-config` | Prints a `~/.ssh/config` block; then `ssh bhaskera-ray` |

!!! info "Privacy"
    The page answers only you. MLflow, Ray Dashboards and chat servers sit behind socket files in `~/.bhaskera/sockets`, which only you can open. Your port is derived from your user id and remembered.

| Situation | Action |
|---|---|
| Port in use | An older copy of yours is running; stop it ([Troubleshooting](troubleshooting.md#port-already-in-use)) |
| `timed out during banner exchange` | Too many connections at once; wait a minute |
| PuTTY, or laptop port 8265 busy | Forward the port from VS Code **Ports** |
| VS Code Remote-SSH | Run `bhaskera-dashboard ray` in its terminal and forward 8265 |

Links look like `http://job-<id>.localhost:8265`; Chrome, Edge and Firefox resolve these locally.

### Ray Dashboard

| Tab | Use |
|---|---|
| Cluster | Every node with CPU, memory and per-GPU load |
| Overview › Cluster utilization, Metrics | Grafana charts over time (needs Prometheus and Grafana; the log says `charts: Prometheus and Grafana started`) |
| Jobs | Two entries per Slurm job: `ray symmetric-run` (start-up) and the training |
| Logs | Output of each worker |

The Ray Dashboard exists only while the job runs. MLflow keeps the curves. Failed runs are marked **FAILED**; killed jobs (time limit, node fault) are marked **KILLED**.

## MLflow

Runs are stored in `~/mlflow-runs`, experiment **bhaskera**. `bhaskera-dashboard ray` starts MLflow for you. To run it alone:

```bash
bhaskera-dashboard start --port 5055
bhaskera-dashboard status
bhaskera-dashboard tunnel        # prints the two-hop command for your laptop
bhaskera-dashboard stop
```

!!! warning
    - Do not use `ssh -J`; login nodes refuse forwarding. Use the printed two-hop command.
    - MLflow started this way stops when its login session ends, and other users on the node can open its port. On shared login nodes prefer `bhaskera-dashboard ray`.

| Metric | Meaning |
|---|---|
| `loss`, `lr`, `grad_norm`, `eval_loss`, `eval_accuracy` | Model |
| `throughput_tokens_per_sec`, `throughput_mfu_pct` | Job speed |
| `time_step_max_s`, `time_step_median_s`, `time_slowest_rank` | Straggler signal |
| `cluster_gpu_util_pct_min/_mean/_max` | GPU utilisation over all GPUs |
| `cluster_gpu_mem_used_gib_max`, `cluster_gpu_temp_c_max`, `cluster_gpu_power_w_sum` | Memory, temperature, power |
| `node_<host>_gpu<i>_util_pct`, `_mem_used_gib`, `_temp_c`, `_power_w` | Per GPU |
| `node_<host>_cpu_pct`, `_mem_used_pct`, `_loadavg_1m` | Per node |

MLflow shows `/` in names as `_`; filter by `cluster` or a node name. Per-node curves are written up to 16 nodes (`monitoring.metrics.node_stats_per_node_max`); larger jobs keep only `cluster_*`.

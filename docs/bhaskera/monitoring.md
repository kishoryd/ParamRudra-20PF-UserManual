---
icon: material/monitor-dashboard
---

# Monitoring

## Introduction

An ExaAI job can be followed in three places:

| Where | What it shows | Best for |
|---|---|---|
| The job log | One line per step, and a one-line summary of all nodes every 10 steps | A quick look while the job runs |
| MLflow | Training curves, and GPU and host curves for the whole job and for each node | Comparing runs, and looking back at a finished run |
| Ray Dashboard | Every node of the running job with its CPU, memory and GPU load, and the logs of each worker | Looking at the nodes while the job runs, at any number of nodes |

## The Step Log

Every training step prints one line to the job log. Follow it while the job runs:

```bash
$ squeue -u $USER
$ tail -f logs/<recipe>_<jobid>.out | grep --line-buffered -E '\[step|eval|exit code'
```

Two steps and the evaluation from a Qwen3-14B QLoRA run on 8 nodes:

```text
[epoch 0][step 9] loss=1.1703 lr=1.81e-05 grad_norm=0.2473 tok/s=27711 MFU=35.8% HFU=53.2% pad=0% step_s=4.70 MFU_step=36.0% mem=16.0/16.3GiB
[epoch 0][step 10] loss=1.0350 lr=2.01e-05 grad_norm=0.2650 tok/s=27620 MFU=35.7% HFU=53.0% pad=0% step_s=4.81 MFU_step=35.2% mem=16.0/16.3GiB
[epoch 0][step 10] eval_loss=1.5705 eval_acc=0.6557
```

| Field | Meaning |
|---|---|
| `loss` | Training loss (lower is better) |
| `eval_loss`, `eval_acc` | Loss and next-token accuracy on your validation data |
| `lr`, `grad_norm` | Learning rate; size of the update (a sudden jump is a warning sign) |
| `tok/s` | Real (non-padding) tokens processed per second by all GPUs together |
| `MFU` | Share of the GPUs' peak maths speed doing useful model work |
| `pad` | Share of each batch that is padding (about 0% with sequence packing) |
| `step_s` | Seconds for this step |
| `mem` | Peak GPU memory on the busiest GPU of the job, allocated / reserved |
| `slowest=rN` | Shown when one GPU lags: the slowest rank, and its step time against the median |

Every 10 steps a second line summarises all nodes of the job:

```text
[step 30] nodes=5 gpus=10 gpu_util=94/98/99% (min/mean/max) gpu_mem_max=17.7GiB temp_max=58C
```

A low minimum next to a high mean points at one GPU that is waiting for the others. The interval is
`monitoring.metrics.node_stats_every_n_steps` in the recipe (0 turns the summary and the node curves off).

!!! note "Check the log, not only the job state"
    A job can end as `COMPLETED` in SLURM even when training failed. A successful run ends with
    `=== training exit code: 0 ===`.

## GPU energy used

Every run records the power its GPUs draw (summed over all the GPUs of the job, every ten steps). ExaAI works out the energy from that curve: the area under it, in kWh.
It shows on the ExaAI Dashboard as **GPU energy used** (a total), as a **GPU energy** column in the runs table, and as **GPU energy so far** on a job that is running. The figure is the sum, over the readings, of the time between two readings multiplied by the average of the two power values.

- It counts the GPUs only. CPUs, memory, fans, cooling and the network are not included, so the node's real use is higher.
- It covers the time between the first and the last power reading, which is the training itself (not the minutes the model takes to load).
- A run made with an older ExaAI has no figure and shows a dash, because the default metric level used to drop the power reading. Nothing is estimated for it.
- It is a measurement of what a run used. It is not a comparison with another method or another tool.

## MLflow Dashboard

Every run is recorded with MLflow under `~/mlflow-runs`, so runs can be charted and compared in a web page.
The Ray Dashboard command below starts MLflow for you. To run MLflow on its own, start it on a **login node**:

```bash
$ module load bhaskera/1.0.0
$ bhaskera-dashboard start --port 5055      # the port is remembered for next time
$ bhaskera-dashboard status
$ bhaskera-dashboard tunnel                 # prints the SSH command for your laptop
```

`bhaskera-dashboard tunnel` prints the command for the login node you are on. Run it **on your laptop** and leave that terminal open:

```text
  From your laptop (leave it open):
    ssh -p 4422 -t -t -L 5055:localhost:15055 <user>@paramrudra.cdacb.in "ssh -t -t -L 15055:localhost:5055 login01"
    then open http://localhost:5055
```

The command has two hops because `paramrudra.cdacb.in` hands out a different login node each time you connect (login01, login03, login05 and so on), and MLflow runs only on the node where you started it. The first `ssh` logs in, and the second one, inside it, goes on to the node that runs MLflow (`login01` here; the command always names the node you started it on). Then open <http://localhost:5055> and choose the experiment **bhaskera**.

!!! warning "Do not use `ssh -J`"
    `ssh -J <user>@paramrudra.cdacb.in:4422 <user>@login01` does not work: the login nodes refuse to pass a connection on to another machine. Use the two-hop command above.

!!! warning "MLflow stops when you log out"
    The MLflow started by `bhaskera-dashboard start` ends when the login session that started it ends (checked on PARAM Rudra: started over a one-line `ssh`, it was gone afterwards). Keep a session open for as long as you look at the charts: the tunnel command above leaves you in a shell on that node, so the simplest way is to run `bhaskera-dashboard start` in that shell, in a second terminal opened with the same `ssh ... login01` hop, or to use the dashboard (`bhaskera-dashboard ray`), which starts MLflow itself and keeps it while the page runs.

!!! tip "Closing it"
    Press `Ctrl-C` in the laptop terminal, or type `exit`. The tunnel closes. Run `bhaskera-dashboard stop` on the login node if MLflow is still running.

A multi-node job is one run. It has these curves:

| Metric | What it is |
|---|---|
| `loss`, `lr`, `grad_norm`, `eval_loss`, `eval_accuracy` | The model |
| `throughput_tokens_per_sec`, `throughput_mfu_pct` | Speed of the whole job |
| `time_step_max_s`, `time_step_median_s`, `time_slowest_rank` | Spread of the step time over all ranks: the straggler signal |
| `cluster_gpu_util_pct_min`, `_mean`, `_max` | GPU utilisation over every GPU of every node |
| `cluster_gpu_mem_used_gib_max`, `cluster_gpu_temp_c_max`, `cluster_gpu_power_w_sum` | Memory, temperature and power over every GPU |
| `node_<host>_gpu<i>_util_pct`, `_mem_used_gib`, `_temp_c`, `_power_w` | One set of curves per GPU of each node, for example `node_cbgpu0241_gpu0_util_pct` |
| `node_<host>_cpu_pct`, `_mem_used_pct`, `_loadavg_1m` | CPU and memory of each node |

MLflow shows the `/` of a metric name as `_`. Type `cluster` or a node name in the metric filter to find
these curves. The older `gpu_0_...`, `gpu_1_...` and `sys_...` curves describe only the node of rank 0.

The `node_<host>_...` curves are written while the job has at most 16 nodes
(`monitoring.metrics.node_stats_per_node_max`). A larger job would write more than a thousand curves every
time, so it keeps the `cluster_...` curves, and the Ray Dashboard shows the individual nodes.

Stop the MLflow dashboard when you are done:

```bash
$ bhaskera-dashboard stop
```

!!! note
    The MLflow dashboard runs only on the login node where you started it, so the tunnel must end on that
    login node. If the port is in use, choose another with `--port`. `bhaskera-dashboard start` listens on a port that other users of
    the login node can open; on a shared login node use `bhaskera-dashboard ray`, which keeps MLflow on a private socket.

## Ray Dashboard, Charts and MLflow in One Place

Ray starts a dashboard on the first node of every job, and every job has its own. Each lists all nodes of
the job with their CPU, memory and GPU load, with charts over time, and works for any number of nodes. These
dashboards listen on their node only, so they are reached through an SSH tunnel. You do not need to know which
node a job runs on, or wait for it to start: `bhaskera-dashboard ray` finds your running jobs, links each of
them, and puts everything behind one address.

```bash
$ module load bhaskera/1.0.0
$ bhaskera-dashboard ray                  # or: bhaskera-dashboard ray --job <jobid>

From your laptop, this one command logs in and keeps everything open
(the command is always the same; it finds your jobs and their nodes by itself):

    ssh -p 4422 -t -t -L 8265:<home>/.bhaskera/sockets/hop-<port>.sock <user>@paramrudra.cdacb.in "mkdir -p -m 700 ~/.bhaskera/sockets && ssh -t -t -o ExitOnForwardFailure=yes -o StreamLocalBindUnlink=yes -L <home>/.bhaskera/sockets/hop-<port>.sock:localhost:<port> login02 \"bash -lc 'module load bhaskera/1.0.0 && bhaskera-dashboard ray --hub-port <port>'\""

Then open http://localhost:8265 in a browser: your running jobs, with their Ray Dashboards,
charts and MLflow, are linked from that page.
```

`<home>` is your home folder and `<port>` your own port: `bhaskera-dashboard ray --info` prints the command with both filled in. The middle hop is a
socket file in `~/.bhaskera/sockets`, a folder only you can open, so no other user of the login node can reach your page, MLflow, Ray Dashboards
or chat servers through it.

### Land on a login node you choose

The printed command already takes you to a login node that has internet, because downloads from Hugging Face need it and on PARAM Rudra only login01, login02, login03 and login05 have it. Which of them depends on your user id, so people spread over the nodes and you always get the same one. (If you start the page yourself on a node without internet, for example inside `screen`, it moves you to one that has it; `--stay` keeps you where you are.) To choose the node yourself, add `--node`:

```bash
$ bhaskera-dashboard ray --info --node login03
    ssh -p 4422 -t -t -L 8265:<home>/.bhaskera/sockets/hop-<port>.sock <user>@paramrudra.cdacb.in "mkdir -p -m 700 ~/.bhaskera/sockets && ssh -t -t -o ExitOnForwardFailure=yes -o StreamLocalBindUnlink=yes -L <home>/.bhaskera/sockets/hop-<port>.sock:localhost:<port> login03 \"bash -lc 'module load bhaskera/1.0.0 && bhaskera-dashboard ray --hub-port <port>'\""""
```

Run the printed line on your laptop, as it is printed, and open <http://localhost:8265>. Only one copy of the page can run per user on a node: if it says the port is in use, an older copy of yours is still running, so stop it (`Ctrl-C` in its terminal). Ports that someone else is using are skipped automatically; see [Troubleshooting](troubleshooting.md#port-already-in-use).

!!! note "If the connection hangs: \"timed out during banner exchange\""
    The login nodes slow down when many connections arrive in a short time (several `ssh` and `scp` commands in a row, for example). Wait a minute and try again, and open one connection at a time. Nothing is wrong with your account.

!!! tip "The same page starts jobs"
    The page also starts jobs, opens a chat with a trained model and runs benchmarks: see [ExaAI Dashboard](homepage.md).

Run that command on your laptop, leave it open, and open <http://localhost:8265>. That page lists your running
jobs, and for each one a link to its **Ray Dashboard** and its **Grafana charts**, and a link to **MLflow**.
Run the command before or after you submit a job. Jobs that start later appear on the page by themselves, and
a job that ends is removed. The port in it is your own, worked out from your user id (the next free one if that is busy, then remembered), so it differs from user to user and stays the same for you. The command also passes the page's port as `--hub-port`, so the page always listens where the tunnel points; a command you typed earlier keeps working.

To avoid typing the command, run `bhaskera-dashboard ssh-config` on the login node and paste the block it
prints into `~/.ssh/config` on your laptop (once). From then on:

```bash
$ ssh bhaskera-ray
```

!!! note "Laptops"
    The `ssh-config` entry needs OpenSSH 7.6 or newer, which Mac, Linux and Windows 10 or later have. With
    PuTTY, or if port 8265 is already in use on your laptop, forward the port from VS Code (below). The links on
    the page look like `http://job-<id>.localhost:8265`; Chrome, Edge and Firefox send such names to your own
    computer without any setup.

In the Ray Dashboard of a job:

- **Cluster** lists every node with its CPU, memory and, per GPU, utilisation and memory. A node that is idle
  or full stands out here.
- **Cluster utilization** (on the Overview page) and **Metrics** draw GPU, CPU and memory over time for
  every node. They are Grafana charts, also reached from the page under **Grafana charts**. They are there when
  Prometheus and Grafana are installed next to ExaAI (the module sets `BHASKERA_OBSERVABILITY`); the
  job log says `charts: Prometheus and Grafana started` when they run. Without them the node list still
  works, only the charts are missing.
- **Jobs** shows the training job and its workers; **Logs** has the output of each worker, which helps when
  one node fails.

!!! note "Two entries for one job"
    Ray numbers its jobs itself (`01000000`, `02000000`), so these numbers differ from the SLURM job ID. One
    SLURM job shows two entries. The first is `ray symmetric-run`, which starts the cluster on every node
    and has no tasks. The second is the training itself.

!!! note "After the job ends or fails"
    The Ray Dashboard and the charts exist only while the job runs. The command starts MLflow on the login node
    for you and keeps the connection open when a job ends, so the metrics stay under **MLflow** on the page. A
    run that stopped with an error is marked **FAILED** and keeps the curves logged up to that point. A run
    whose job was killed (time limit, failed node) is marked **KILLED** the next time the command runs.

Use `--job <jobid>` to show one job only, or any running job that was not started with `submit.sh`.

!!! tip "VS Code"
    If you work through VS Code Remote-SSH, run `bhaskera-dashboard ray` in its terminal, then forward port
    8265 from the **Ports** tab instead of typing the tunnel command.

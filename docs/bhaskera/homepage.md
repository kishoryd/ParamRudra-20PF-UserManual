---
icon: material/view-dashboard
---

# ExaAI Dashboard: Train, Serve, Evaluate, Monitor

`bhaskera-dashboard ray` serves one web page for everything you run. It lists your jobs and your recent runs, starts new
jobs, and lets you talk to a model you have trained. It listens on the login node, is private to your user, and is opened
from your laptop with the one SSH command described under [Monitoring](monitoring.md#ray-dashboard-charts-and-mlflow-in-one-place).

## Starting the page

Run this on your laptop, in a terminal you leave open. `bhaskera-dashboard ray --info` prints it with your own port filled in (the port appears twice, so the page always listens where the tunnel points):

```bash
$ ssh -p 4422 -t -L 8265:localhost:<port> <user>@paramrudra.cdacb.in "bash -lc 'module load bhaskera/1.0.0 && bhaskera-dashboard ray --hub-port <port>'"
```

Keep using the same command. If an old dashboard of yours still holds the port, it is stopped; if another program holds it, the dashboard says so and prints the command that fits. The page answers within seconds; MLflow starts in the background and its link appears when it is ready. A few `channel … open failed: Connection refused` lines right after a start are the browser asking before the page listens, and stop by themselves.

Then open `http://localhost:8265`. The page starts on whichever login node you land on, and the tunnel ends on that same node, so one `ssh` is enough. If that node has no internet, downloads from the page still work: they run on a login node that has it. To choose the node yourself, see [Land on a login node you choose](monitoring.md#land-on-a-login-node-you-choose). The page finds `submit.sh` in the folder you start it from (your run folder). If you start it from another folder, it uses `~/bhaskera-runs`, which it makes from the shared kit the first time.
Jobs are charged to your Slurm account, which ExaAI looks up for you (your login name if it is one of your accounts, otherwise your default one; see [Troubleshooting](troubleshooting.md#slurm-account-not-found) to choose another). `module load` is needed because a login shell started by `ssh host "command"` does not load it for you.

### Private to you

The page answers only you: another user of the same login node gets "This page is private to the user who started it". The page's MLflow,
the Ray Dashboards of your jobs and your chat servers are reached through socket files in `~/.bhaskera/sockets`, a folder only you can open,
so no other user of a login node can open them. (`bhaskera-dashboard start`, MLflow on its own,
still listens on a port; use `bhaskera-dashboard ray` on shared login nodes.)

The page's MLflow stops when the page stops, however it ends: closed, killed, or cut off when the SSH connection drops. A page that
starts also stops any MLflow that earlier pages of yours on the same login node left running, so nothing of yours keeps using the login node's memory.

## The pages

The menus across the top follow the order of the work. Point at a name to see its menu, or click it to open its page. The ExaAI logo returns to Home (your running jobs and a few numbers).

| Menu | What is in it |
|---|---|
| **Train** | Create a recipe (text, multimodal or custom), train from a recipe, sweep, resume a stopped run |
| **Serve** | Chat with a trained or saved model, and the chat servers that run |
| **Evaluate** | Benchmark one or several models, judge a model with a stronger one, compare models |
| **Registry** | Everything about models and data in one place: saved models and data versions with **Analyse**; download a model or a dataset from Hugging Face (several at once) and the Hugging Face sign-in (see [Downloads and Dataset Versions](downloads.md)); register or merge a model; prepare, register or clean data |
| **Monitor** | Every part of MLflow and of the running job's Ray Dashboard, one entry each; your jobs and runs; cluster limits and node health |
| **Docs** | The guides |

The round button with your initial at the top right opens the account menu: your run folder (a click copies its path, and the row shows a tick), Settings, **Hugging Face access** and **Log out**. Log out asks first, then stops the page; jobs you already started keep running. To open the page again, run your `ssh` command again and reload the tab.

The button next to it shows how many GPUs are free right now, with a small bar for the free share. A click opens every partition's free GPUs and its free, busy, reserved and down nodes. Reserved nodes are held for a reservation, so they are not counted as free.

In every dialog, the help for a field is behind the small **i** beside its name: point at it to read it. Path boxes suggest folders and files: an empty box offers your run folder, home, scratch and the shared data and model folders, and as you type it lists what is inside the folder typed so far.

## What it shows

- **Jobs**: state, partition, nodes and GPUs, the progress (a step bar while training, the stage in words before and after it), the time used of the time limit, and the live numbers from the job log (loss,
  evaluation loss and accuracy, MFU, tokens per second, step time, and the GPU energy used so far). The GPU load of each node is one click away. Buttons
  open the Ray Dashboard, the log, and the run in MLflow. Jobs of yours that ExaAI did not start are shown as such, with their log only.
- **Runs**: your recent MLflow runs that ExaAI made, including finished and failed ones. The table shows the latest 10; **Show 10 more**, **Show all** and **Show fewer** change that.
  Each row's **Actions** menu holds Chat, Benchmark, **Merge model** (offered once the run was evaluated or benchmarked) and Remove. **Remove** takes a finished, failed or stalled run off the list, and **Clear failed and stalled** does that for all of them at once; both ask first. Removing only marks the run deleted in MLflow, so it can be brought back with `mlflow runs restore --run-id <id>`. Only your own ExaAI runs can be removed, and never one that is still running. Runs that other tools wrote into the same MLflow store are not listed. A run that stopped writing is marked *stalled*.
  Runs that were benchmarked show the result, and runs that recorded GPU power show the GPU energy they used (see [Monitoring](monitoring.md#gpu-energy-used)).
- **Cluster limits and node health** (on Monitor): your job slots in each partition, and any node a job found faulty.
  New jobs keep away from those nodes for 24 hours (`BHASKERA_BAD_NODE_HOURS` changes that).

## Working with the page

- **Metrics tab.** A running training job has a Metrics tab in its side panel. It shows GPU use, GPU memory, GPU power and
  network traffic for every node and GPU of the job, over the last 15 minutes up to 6 hours. **Charts** lets you add CPU, host
  memory, GPU temperature, disk and Ray object store charts, or remove any of them; the page remembers your choice. The numbers
  come from the job's own Prometheus, so the charts are there about a minute after the job starts.
- **MLflow from the start.** A training job shows its MLflow link as soon as it runs. Until the run is created (about two minutes,
  once Ray's workers are up) the link opens MLflow filtered to that job; after that it opens the run.
- **Hold to confirm.** Remove, Delete files, Restart, Resume, Cancel job and Stop endpoint act only when you hold the button down
  for a second; the button fills while you hold it. A quick click just tells you to hold it. A Restart, Resume or Cancel shows a
  spinner while it is sent, and a job you start shows a tick when Slurm has taken it.
- **A tick when it worked.** Copy buttons (the log, a command) and Verify on a dataset turn into a green tick for a moment instead of showing a message.
- **Menus open on hover.** The More and New buttons, the filters, help, notifications, your account and the free-GPU count open
  when the mouse rests on them. A click works too, and is the way on a touch screen or from the keyboard. If you prefer clicking,
  turn **Open menus on hover** off in Settings.
- **Filters are remembered.** Each list page keeps its search text and tab in your browser, so they are still set when you come
  back. **Clear filters** forgets them.
- **Home charts.** The **Charts** switch at the top of Home shows or hides the Training activity and Eval loss charts.
- **Desktop alerts.** The first time you click on the page, the browser asks whether ExaAI may show notifications. If you allow it,
  you get one when a job of yours finishes, fails, hits its time limit or is cancelled, even when the tab is in the background.
  **Alert when a job ends** in Settings turns this on or off.
- **The bell.** Failed jobs are listed under the bell until you clear them: **Clear all**, the **×** on one item, or swipe an item
  sideways. Cleared items stay cleared in this browser.
- **Failures you already fixed.** When a later job with the same name and kind completed (or is running or waiting), the failure
  counts as resolved. The red banner and the **Failed, last 24 h** count leave it out, the row says *run again as #…*, and its
  side panel names the job that resolved it. The failed job is still listed, with its log.
- **Why a job failed, with the log lines.** A failed job's panel shows what `bhaskera-diagnose` found: the cause, the node,
  what to do, and the log line it is based on. **log line N** opens the lines around it, with that line marked, so you can
  check the verdict yourself. A cancelled job, or one the node check stopped, says so the same way.
- **Stage.** A training job shows where it is, in the Jobs table and at the top of its panel: Queued, Setting up (with what it is doing, such as loading the model), Training (with the step count) or Finishing.
- **Timeline.** Each job's panel has a Timeline tab. The bar at the top shows where the time went: waiting in the queue,
  setting up (node check, Ray, loading the model), training, and wrapping up. Below it, every stage is listed with its time
  and how long it took until the next one, and the longest stage is marked, so a slow start explains itself. Training
  jobs record their stages in `logs/timeline_<job id>.tsv` next to the log; for older jobs only Slurm's times are shown.
- **How it runs.** A job's panel has a **How it runs** button. It opens a full-width drawing of that job, made from its
  own recipe and the model's `config.json`. For training you see how the data reaches the GPUs, what each GPU holds
  (DDP, FSDP, HSDP, pipeline, QLoRA, expert or context parallel), one training step with its optimizer and learning-rate
  schedule, what gets saved, and the model's layers, dense or mixture of experts. Data preparation, benchmarks and chat
  servers have their own drawings. Press Back or Esc to return to the job.
- **Side menu.** The menu on the left shrinks to icons while a details panel is open. The button at the top left keeps it
  as icons only; click it again for the full menu.
- **The command behind each start.** Check first shows the `./submit.sh` line it ran, and each job started from the page has a
  **Command** row in its Details, with **Copy**: paste it in a terminal to run the same job again, or change it in a script.
- **Settings.** Your account menu (the round button at the top right) has a Settings section: **Dark theme**, **Charts on Home**,
  **Alert when a job ends**, **Open menus on hover**, **Less motion** (turns off animations) and **Forget saved filters**. They are
  kept in this browser only. The sun and moon switch in the top bar also changes the theme.
- **Back.** In the start dialog, going from Train from a saved recipe to New recipe (or from a new recipe on to Train) gives you a
  **Back** button that returns to the form before, as you left it.
- **Ended jobs.** Every ended job that Slurm still keeps is listed, with its log; nothing is dropped after a set time. To list only the last few days,
  set `BHASKERA_JOB_HISTORY_DAYS` before starting the dashboard.

## MLflow and the Ray Dashboard

Both are on the Home page and on Monitor. The ExaAI dashboard is the one address for them; they are reached through the same tunnel (see [Monitoring](monitoring.md#ray-dashboard-charts-and-mlflow-in-one-place)), so you never open a second one.

The **Monitor** menu and the **Monitor** page list each part of them as its own entry, so the page you want is one click away:

| MLflow | Ray Dashboard (of the running training job) |
|---|---|
| **Experiments and runs**: every run with its settings and results | **Overview**: nodes, GPUs and recent work of the job |
| **Model registry**: registered models, versions and aliases | **Jobs**: the training driver and its progress |
| **Compare recent runs**: the last five runs side by side | **Nodes**: GPU, CPU, memory and disk of each node |
| **Loss curves** of the latest run | **Workers**: one per GPU, with its logs and stack |
| **GPU and memory** of the latest run (system metrics) | **Metrics**: GPU, memory and network over time |
| **Run files** of the latest run: recipe, logs and the saved adapter | **Logs**: every log file of every node |
| | **Serve**: chat servers started with Ray Serve; **GPU charts** (Grafana); **Cluster limits and node health** |

The Ray entries name the job they belong to and are greyed out while no training job runs. Job cards keep their three buttons (Ray Dashboard, Logs, MLflow run).

| Tool | Answers | Where on the dashboard | Needs |
|---|---|---|---|
| **MLflow** | How did the run go? Loss and evaluation curves, throughput, GPU energy, every run compared, the model registry | **MLflow** on Home and Monitor, and **MLflow run** on each job. The card has a second link under it, *GPU charts (Grafana)*, for the running job | Nothing extra: every run is recorded in `~/mlflow-runs` and the dashboard starts MLflow itself |
| **Ray Dashboard** | Is every node of the job healthy right now, and how did the GPUs behave over time? CPU, memory and GPU load per node, workers and their logs, and, on its **Metrics** tab, the GPU, CPU and memory charts (these are Grafana, shown inside the Ray Dashboard) | **Ray Dashboard** on Home and Monitor, and on each running job | A running job; one link per job. The charts need Prometheus and Grafana installed next to ExaAI (the install step `WITH_CHARTS`); without them the node list still works and only the charts are missing |

The GPU charts are Grafana, which shows the metrics Ray collects from the running job; MLflow does not contain it. The MLflow card on Home carries the link only so that the charts sit next to the runs (the link is greyed out when no job is running, and it is not offered when the page is used through a web portal). MLflow keeps its runs after a job ends; the Ray Dashboard and the charts exist only while their job runs. Use MLflow to compare finished runs, and the Ray Dashboard to find a slow or failing node in a running one.

## Starting things

Every card and menu entry opens one of these dialogs:

| | You choose | What runs |
|---|---|---|
| Create a recipe | the model, the data, a method, how long | writes `recipes/<name>.yaml` (nothing runs) |
| Train | a recipe, the number of nodes, optionally the hours, and whether to restart automatically if a node fails (on by default) | `./submit.sh <recipe> <nodes> <hours>` |
| Resume | a run that failed or was killed, and the step to continue from | `./submit.sh resume --run <run id>` |
| Chat | a trained run, or a registered model | `./submit.sh serve --run <run id>` |
| Benchmark | one or more trained runs, the tests | `./submit.sh eval --run <run id> --tasks ...` |
| Register | a trained run, a name, an optional alias and hand-off note | `python -m bhaskera.launcher.register add ...` (no Slurm job: it takes a second) |
| Prepare data | your files, the model whose tokenizer to use, the format, the sequence length | a short CPU job (`./submit.sh tokenize ...`) |
| Merge model, Clean, Judge | see below | a CPU job (merge, clean) or a one-node GPU job (judge) |

**Check first** runs the partition limits and the recipe check and submits nothing. **Start** in the dialog submits (training and resuming ask once more before they use GPU hours). The page runs the
same `submit.sh` you would run by hand, so every check still applies, and none can be skipped from the page. A recipe that
still has `<project>/<username>` placeholders is listed but cannot be started. A recipe that uses HSDP or Pipeline is refused, with the reason, when its
shard size or stages do not divide the GPUs of the nodes you chose.

When you press **Start**, the dialog closes at once and `submit.sh` finishes in the background (on a busy login node this can take a minute). A message gives you the job number when it is done. If the job is refused, the reason shows when you open the dialog again.

## Helpers: suggest, merge, clean and judge

- **Suggest a setup for this model** (in Create recipe, under the base model). It fills in the method and settings measured for that model and the chosen GPU, says why, and how many nodes to use. It starts nothing.
- **Merge model** (Registry, or a run's Actions menu). Pick a trained run and a folder name. A small CPU job adds the adapter into the base model and writes `exports/<name>` in your run folder: an ordinary Hugging Face model folder that other tools can load.
- **Clean a data file** (Registry, Data). Type the path of a data file or folder (JSONL, JSON, CSV, TSV, Parquet, Arrow or plain text, also `.gz`), pick its layout, and choose whether to hide personal data (e-mail addresses, phone numbers, card, Aadhaar and social security numbers, IP addresses, passwords and keys). A small CPU job writes `data/clean/<name>.jsonl`.
- **Judge a model** (Evaluate). Pick a trained run, then either compare it with the base model, score each answer from 1 to 10, or run code tests. For the first two, pick a stronger judge model. This is a one-node GPU job; see [Export, Recommend and Serve](export-and-serve.md#evaluate-with-a-judge-model-and-with-code-tests) for what it does and how many questions to ask.

- **Split data** (Datasets, More). Pick a dataset or a path, set the validation and test shares (2% each to start), and name the result. A small CPU job writes `data/split/<name>/train.jsonl`, `validation.jsonl` and `test.jsonl` and registers them as one dataset. Folders of pictures per class are split class by class.

**Check first** works for merge, clean, split and judge as for every other job.

## Adding a dataset

**Datasets › Add dataset** has three ways in.

**Upload from your computer.** First say what you have:

- *One set of files*. Drop the files or a folder, or choose them. Files and folders named train, validation (val, dev) and test are kept apart as they are. Tick **Hold out a validation and a test part** to have the missing parts split off the training rows (2% each by default).
- *Separate train, validation and test*. Three boxes, one per part; only training is needed.

Row files (JSONL, JSON, CSV, Parquet) and pictures in one folder per class both work. Many small files, such as the 27,000 pictures of EuroSAT, go much faster as one `.zip` or `.tar` file: it is unpacked on the cluster after the upload and the archive file is removed. When the archive holds a single folder, its contents become the dataset. A file inside an archive that would land outside the dataset folder stops the unpacking.

**Download from Hugging Face.** See [Downloads and Dataset Versions](downloads.md). The parts are found by their names.

**Register a folder** that is already on the cluster. Give the folder or file, and the validation and test data when they live somewhere else. The same hold-out option makes the missing parts; for row files over 4 GB use Split data instead.

The row's bin deletes a version. It deletes the files only when they are yours and inside your run folder; otherwise it takes the version off the list and leaves the files where they are.

## Adding a model

**Models › Add model** uploads a Hugging Face model folder from your computer. Drop the folder, choose the folder, or choose the files themselves. A folder dialog only shows folders, so if you want to see and pick the `.safetensors` files, use *choose the files* and select them all, together with `config.json` and the tokenizer files.

Before anything is sent, the dialog lists what it found: `config.json`, the weight files with their total size, and the tokenizer files. It will not start when something needed is missing:

- `config.json` or the weight files are not there;
- a weight file of a sharded model is missing (for example `model-00003-of-00004.safetensors`);
- the files are a LoRA adapter (`adapter_config.json`): merge it into its base model first with Save as full model, or upload the base model;
- the files are GGUF, which is for llama.cpp, not for ExaAI.

Missing tokenizer files only bring a warning, but chat and training need them. **Add a folder on the cluster** runs the same checks.

## Create a recipe

A recipe is the saved list of choices for one training run: which model to teach, which examples to teach it with, and for how long. The page asks
for what you know and fills in the rest.

1. **The model.** A name for the recipe, text or multimodal (then also what the data holds: image, video, audio), the method
   (QLoRA + DDP is the usual start for text models; DDP, FSDP2, HSDP, Pipeline or **Custom**), and what to train (a LoRA adapter or the whole model).
   Right after that, **Name of the adapter** (or of the trained model): it names the checkpoint folder and the run in MLflow; empty means the recipe name.
   The base model is a Hugging Face folder already on disk.
   On a cluster with more than one GPU type, a **GPU** list comes first. The method, batch size and nodes depend on it, so changing it
   resets the partition and the node choice. The recipe keeps the GPU it was made for (`resources.gpu`), and opening it later picks that
   GPU again. With one GPU type the list is hidden.
2. **The data.** Prepared data is found by itself and listed with its model, sequence length and rows. Data made for the chosen model's family comes first;
   data made for other models is listed apart. Data made with another tokenizer is refused, here and before any job is queued, because its token ids would be wrong
   (they crash the GPU on the first step). For new files, press **Prepare new data** (also under Registry, Data): name it, choose the model whose tokenizer to use,
   give the files, the format and the sequence length, and press **Prepare data**. A short CPU job prepares them once and the result shows up in the list.
3. **The training.** Steps, learning rate and LoRA rank are one click each, or type your own value. With DDP, **Parallelism extras** offers expert parallelism
   (mixture-of-experts models) and context parallelism (very long sequences, experimental): see [Parallelism](parallelism.md). *More options* has batch size,
   gradient accumulation, how often to save a checkpoint, how often to evaluate and, for HSDP and Pipeline, the shard group size or the stages.

The recipe is checked with the training job's own loader before it is written, so it loads without warnings, and **Check first** shows the YAML without saving it. A recipe never overwrites
an existing file. Training and resuming then work from the **Train** tab.

**What to train.** *A small add-on (LoRA)* is the default: the model stays as it is and a small add-on is trained on top, which needs far less memory and disk (QLoRA does the same on a model squeezed to 4 bits). *The whole model (full fine-tune)* trains every weight: it can learn more, but it needs far more GPU memory (every weight, its gradient and the optimizer state), so use FSDP2 or HSDP over several nodes, or DDP for a model that fits on one GPU.
It uses a smaller learning rate (1e-5, set for you) and is not available with QLoRA or Pipeline. Its result stays in the checkpoints, so checkpoints cannot be switched off for it, and Chat, Benchmark and Register on the page, which need an adapter, are not offered for it yet.

**Checkpoints** (in *The training*): save them or not, how often (every N steps), how many to keep (the newest N; 0 keeps all), and the folder to save them in. A LoRA or QLoRA checkpoint holds only the trained add-on and its optimizer state: about 1 GB for a 14B model (measured: 449 MB and 493 MB). A full fine-tune checkpoint holds every weight and the optimizer state, about five times the size of the model (an estimate: around 140 GB for a 14B model), so keep few of those. Because home folders fill up fast, save checkpoints on a large disk (for example under `/scratch`): the recipe gets its own folder inside the one you give. Without a folder they go to `checkpoints/` in your run folder.
With checkpoints off, a run that stops cannot be resumed; it has to start again.
**Check first** shows how much room the checkpoints have. A recipe whose checkpoints would not fit is refused.

**All settings** lists every option a recipe has (about 160), grouped as in the config file, searchable, each with what it does. Anything you type there wins over the choices above. A name that is not a
recipe option is refused with the closest real name.

**Custom** is for people who already know the settings: paste or write a whole recipe as YAML, or load one of the starters shipped with ExaAI (the files in `configs/`) or one of your recipes and edit it.
A copy is saved under your name with its own run name and checkpoint folder, so it never writes over the original run's checkpoints. The Ray Dashboard host stays on the local machine whatever the YAML says.

## Chat with a trained model

Train with `logging.mlflow_log_adapter: true` so the adapter is stored with the run. Then press **Chat** on a finished run.
A GPU node loads the base model and the adapter, which takes a few minutes. When it is ready, a chat window opens on the page:

- **Tuned** answers with the fine-tuned model, **Base** with the original model, **Compare** shows both side by side. The base
  answer comes from the same weights with the adapter switched off, so nothing is loaded twice.
- *Options* sets the creativity and the longest answer.

If the model reads images, video or audio (a multimodal run), the chat window has an **Attach** button: pick files, check the previews, and ask.
The files stay in the conversation, so you can ask follow-up questions about them.

The **Close server** button in the chat window (or on the job's card) stops the server and frees its GPU node. It asks for a second click, so a stray
click does nothing.

The server runs on the node, stops after two hours (`SERVE_HOURS` changes it) or when you cancel the job, and answers only you.

## Benchmark a trained model

Training loss says little about what the model can still do. **Benchmark** runs standard tests
([lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness): ARC, HellaSwag, MMLU, GSM8K and more) on the
base model and on the tuned model, and shows the change per task. A change counts as *better* or *worse* only when it is
larger than twice the standard error; otherwise it reads "no clear change". The result is stored with the training run and
shown in the **Runs** table.

Compute nodes have no internet, so download the test data once on a login node:

```bash
$ python -m bhaskera.launcher.evaluate prepare --tasks arc_easy,hellaswag
```

From the terminal: `./submit.sh eval --run <run id> --tasks arc_easy,hellaswag --limit 200` (`--limit` uses 200 examples per
task for a quick check; leave it out for the real score).

On the page you can tick **several models** (your runs, or registered names such as `my-assistant:2`): each gets its own job. *More options* sets how many examples are
shown in each question (few-shot) and can skip the base model when you only need the tuned score. Your own tests (below) are ticked next to the standard ones.

### Compare models

Once runs have been benchmarked, **Compare models** appears under the Runs table. Tick the models to put side by side: for each test, every model's score, with the score of
the base model it started from in brackets, and the best in each row in bold. Use the same tests and the same number of examples for every model, and note that models with different
base models are comparable only on the same test.

## The same things from the terminal

Everything the page does is also a plain command, so you can use either, or both, on the same jobs.

| What | On the page | In the terminal |
|---|---|---|
| Train a model | **Train**, Train from a recipe | `./submit.sh recipes/<recipe>.yaml <nodes> <hours>` |
| Check without submitting | **Check first** | `DRY_RUN=1 ./submit.sh recipes/<recipe>.yaml <nodes> <hours>` |
| Chat with a trained model | **Chat** on a run | `./submit.sh serve --run <run id>`, then the steps below |
| Benchmark a trained model | **Benchmark** on a run | `./submit.sh eval --run <run id> --tasks arc_easy,hellaswag --limit 200 --save-samples` |
| Watch a job | the job card and **Logs** | `squeue -u $USER` and `tail -f logs/<name>_<job>.out` |
| Make a recipe | **Train**, Create recipe | write `recipes/<name>.yaml` (see [Recipes](recipes.md)) |
| Save a trained model under a name | **Register** | `python -m bhaskera.launcher.register add --run <run id> --name <model> --alias champion` (see [Model Registry](registry.md)) |
| Suggest a setup for a model | **Suggest a setup** in Create recipe | `./submit.sh recommend <model folder or name>` |
| Merge (export) a model | **Merge model** (Registry, or a run's Actions) | `./submit.sh tool export merge --run <run id> --out <folder>` |
| Prepare data | **Prepare data** (Registry, Data) | `./submit.sh tokenize recipes/tokenize-chatml.yaml` |
| Clean a data file | **Clean a data file** (Registry, Data) | `./submit.sh tool data_tools clean <input> <output.jsonl> --mask-pii` |
| Judge a model, or run code tests | **Judge** (Evaluate) | `./submit.sh judge --run <run id> --judge-model <folder> --mode pairwise` |
| Continue a run that stopped | **Resume** on the run | `./submit.sh resume --run <run id>` (see [Resuming a Job](resume.md)) |
| Stop a job | **Cancel job** on its card (two clicks); **Close server** for a chat server | `scancel <job>` |
| Look at runs and curves | the **Runs** table, **MLflow** | `bhaskera-dashboard start` |

### Chat from the terminal

```bash
./submit.sh serve --run <run id>                 # prints the job number
tail -f logs/bhaskera-serve_<job>.out            # wait for: === serving on <node>:<port> ===
ssh -N -L <port>:localhost:<port> <node> &       # on the login node: a link to the model
curl -s localhost:<port>/v1/chat/completions -H 'Content-Type: application/json' \
     -d '{"messages": [{"role": "user", "content": "What is HPC?"}], "max_tokens": 200}'
```

The answer is in `choices[0].message.content` of the reply. Add `"use_adapter": false` to get the base model's answer from the same
weights. The server answers only you and stops after the hours you gave (`SERVE_HOURS`, default 2) or with `scancel <job>`. On the page
you skip all of this: the chat window opens by itself when the model is loaded.

## Test the model on your own questions, and find what to correct

The standard benchmarks say little about your own use. Test the model on examples from your own work:

1. Put them in a JSONL file on `/scratch`, one per line: `{"question": "...", "answer": "..."}`.
2. Turn the file into a test (it goes into a `tasks` folder next to `submit.sh`, which ExaAI picks up by itself):
   `python -m bhaskera.launcher.evaluate init-task --name my_test --data /scratch/<project>/<username>/my.jsonl`
3. Run it. On the page, open **Benchmark**, then *Add a test of your own* (the file, the names of the question and answer fields): it runs the command above for you and ticks the test. In the terminal:
   `./submit.sh eval --run <run id> --tasks my_test --save-samples`
4. Review the mistakes: `python -m bhaskera.launcher.evaluate review <folder>`. It sorts every example into **fixed by tuning**, **broken by
   tuning** (the base model had it right), **still wrong** and **still right**, prints a few of each, and writes `review_my_test.jsonl` with
   the prompt, the expected answer and both models' responses. The same files are stored with the training run in MLflow, under
   `lm_eval/samples`.
5. Correct the data. *Still wrong* usually means examples are missing or wrong in your training data; *broken* means the tuning was too narrow
   or ran too long. Fix or add examples, tokenise again, train again, and run the same test: the numbers show whether it helped.

The model is asked `Question: ... Answer:`, and the test passes an example when the first line of its reply contains the expected answer, ignoring case and punctuation. For answers
that can be worded many ways, change `metric_list` in the generated file (the
[lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) documents the options), or write the test as multiple choice.
During training, `logging.mlflow_eval_samples: <n>` also stores example predictions on your validation split at every evaluation.

### Test on held-out data

A dataset with a test part (see [Training, validation and test parts](data.md#training-validation-and-test-parts)) can score a model directly. In **Benchmark**, open *Add a test of your own* and choose **Held-out test data**. Each dataset that has a test part is offered; one click fills in the file and a name. Tick the new test and run it like any other.

The model reads every row of the test data and the score is how well it predicts that text: word and byte perplexity and bits per byte, lower is better. Compare the base model with the tuned one, or two runs trained on the same data. From the terminal:

```bash
python -m bhaskera.launcher.evaluate init-task --kind text --name support_test --data /path/to/test.jsonl
./submit.sh eval --run <run id> --tasks support_test
```

`--data` may also be a folder of test files of one type, such as a downloaded dataset's `_splits/test`.

## Models

The **Registry** page lists every registered model version: the model, its version, the run it came from, its aliases and its evaluation loss, with **Chat** and **Benchmark**
buttons. Only versions that ExaAI registered are listed. It is read from the registry directly, so it works with no job running and does not need MLflow's own page. A pencil next to the name means a hand-off note is kept with the
version; hover over the row to read it. See [Saving and Finding Your Models](registry.md).

## What "job slots" means

The page shows, for example, *0 of 4 job slots used in gpu-debug*. This is a cluster rule, not an ExaAI setting: the batch system allows
each user a fixed number of jobs submitted at once in a partition (on PARAM Rudra, `gpu-debug` allows 4 submitted and 2 running, at most
1 hour each). ExaAI reads the limit from Slurm, shows how much of it you use, and checks it before submitting, so a job that would be
refused is stopped with a clear message. On an account that several people share, everyone's jobs count together.

!!! note "Shared accounts"
    The page lists the jobs of the Unix account you are logged in with. On an account that several people share, you see
    everyone's jobs, and anyone on it can start jobs from the page.


## Sweep: try several values and compare

**Train**, **Sweep**: pick a base recipe, name the sweep, and list the options to vary with the values to try (`training.lr`: `5e-5, 1e-4, 2e-4`; `lora.r`: `8, 16`). *Every combination* makes one training job per combination (3 x 2 = 6); *a random sample* draws that many (values can be ranges: `loguniform 1e-5 1e-3`). **Check first** writes the trial recipes into `sweeps/<name>/` and lists them, submitting nothing; a mistyped option is refused. **Queue the trials** submits one job each, as many as the partition's job limit allows (press it again later for the rest). The trials are runs named `<name>-01`, `-02` … that share the tag `group = <name>`, so they sit side by side under Training runs and in MLflow, and `python -m bhaskera.launcher.sweep report <name>` ranks them. The page starts at most 12 jobs an hour; use the terminal for larger sweeps.

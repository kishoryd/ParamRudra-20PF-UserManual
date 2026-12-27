---
icon: material/view-dashboard
---

# Dashboard

`bhaskera-dashboard ray` serves one private web page for everything: jobs, runs, data, models, chat and benchmarks. Every action is also a terminal command ([Command reference](cli.md)). For a guided first run, see [Introduction to fine-tuning](fine-tuning-basics.md).

## Open the page

On a login node:

```bash
bhaskera-dashboard ray --info
```

Run the printed command on your laptop and keep it open:

```bash
ssh -p 4422 -t -L 8265:localhost:<port> -L 8443:localhost:<api port> <user>@paramrudra.cdacb.in "bash -lc 'module load bhaskera/1.0.0 && bhaskera-dashboard ray --hub-port <port> --api-port <api port>'"
```

Then browse to <http://localhost:8265>. The same command lets programs on your laptop use shared models at `http://localhost:8443/v1` ([Sharing a model](sharing.md#from-your-laptop)). More options (fixed login node, `ssh-config`, VS Code): [Monitor a run](monitoring.md#dashboard-access).

| Behaviour | Detail |
|---|---|
| Run folder | The folder you start it from; otherwise `~/bhaskera-runs`, created from the shared kit |
| Several people on one account | Everyone runs the same command and gets the same dashboard |
| Stopping | Stops after 30 minutes without use, or with `bhaskera-dashboard ray --stop`. **Log out** also stops it, for everyone on the account |
| Privacy | Answers only you; MLflow, Ray Dashboards and chat servers sit behind sockets in `~/.bhaskera/sockets` |
| MLflow | Starts the first time you open it (about 5 seconds, longer on a busy login node) and stops after 20 minutes without use |
| No internet on this node | Downloads run on a login node that has it |
| Old copy holding the port | Stopped automatically |
| `channel … open failed` right after start | Harmless; the browser asked before the page was listening |

## Layout

The menu is on the left. Click a row in any table to open its details and actions on the right.

![Home page: GPUs free, training runs, models, datasets, recent runs and recently added data](assets/dashboard-overview-light.png#only-light)
![Home page: GPUs free, training runs, models, datasets, recent runs and recently added data](assets/dashboard-overview-dark.png#only-dark)

![The left menu of the dashboard, with a one-line description of each entry](assets/guide-menu.png){ width="420" }

| Page | What you can start there |
|---|---|
| Datasets | **Add dataset**: upload, Hugging Face, or a folder. **More**: clean, split, tokenise |
| Models | **Add model**: upload, download, or a folder. **More**: register, save as full model |
| Training | **New training job**: language model, multimodal model, saved recipe, sweep. **More**: resume, estimate resources |
| Evaluation | **New evaluation**: benchmark, LLM judge. **More**: add a test of your own |
| Inference | **Start inference**: chat with a trained or base model |
| API access | **Add person**: give someone an API key for a model you share. **Share a model**: start one under a name |
| Monitoring | Speed, load, failures and the last requests of shared models, by model and by person |

| Top-right control | Purpose |
|---|---|
| Search | Find a job, run, model or dataset (press `/`) |
| Free-GPU button | Free GPUs per partition; click for free, busy, reserved and down nodes |
| Bell, question mark, sun | Notifications, help and glossary, dark theme |
| Account (your initial) | Run folder (click to copy), Settings, Hugging Face access, Log out |

**Conventions**

- Row actions live in the **side panel**: click a row to open it. Tables keep only quick icons (chat, benchmark, remove).
- Field help is behind the **i** icon next to each field.
- Path boxes suggest folders and files as you type.
- Destructive actions (Remove, Delete files, Restart, Resume, Cancel job, Stop endpoint) need a press-and-hold of one second.
- Copy and Verify show a green tick when done.

## Common tasks

| Task | On the page | Terminal |
|---|---|---|
| Create a recipe | Training › New training job › Language model or Multimodal model | write `recipes/<name>.yaml` |
| Check without submitting | **Check first** in any dialog | `DRY_RUN=1 ./submit.sh …` |
| Train | Training › New training job › From a saved recipe | `./submit.sh <recipe> <nodes> <hours>` |
| Resume | **Resume** in the run's side panel | `./submit.sh resume --run <id>` |
| Prepare (tokenise) data | Datasets › More › Tokenize data, or **Tokenise** in a raw dataset's row menu | `./submit.sh tokenize <recipe>` |
| Clean data | Datasets › More › Clean and filter data | `./submit.sh tool data_tools clean <in> <out> --mask-pii` |
| Split data | Datasets › More › Split data | `data_tools split …` |
| Chat | **Chat** on a run, then **Open chat** on the Inference page | `./submit.sh serve --run <id>` |
| Share a model | Inference › Start inference › Share with API keys, then API access | `./submit.sh serve … --share <name>` and `bhaskera-gateway` |
| Benchmark | **Benchmark** on a run, or Evaluation › New evaluation › Benchmark | `./submit.sh eval --run <id> --tasks …` |
| Judge | Evaluation › New evaluation › LLM judge | `./submit.sh judge --run <id> …` |
| Register | **Register** in the run's side panel | `register add --run <id> --name …` |
| Save as full model | **Save as full model** in the side panel, or Models › More | `./submit.sh tool export merge --run <id> --out <folder>` |
| Suggest a setup | Create recipe › Suggest a setup for this model | `./submit.sh recommend <model>` |
| Cancel a job | **Cancel job** in the job's panel | `scancel <id>` |

If an administrator has reserved nodes for you, type the reservation name in **Reservation** on the Start form. It applies to training, evaluation and chat servers, and the page remembers it for next time.

Every dialog runs the same `submit.sh`, so all checks apply. **Start** closes the dialog and reports the job id when Slurm accepts it. Each started job keeps its exact command under **Details › Command**.

## Jobs and runs

![Jobs page with the side panel of a running training job: stage, time limit, live loss, tokens per second and MFU](assets/dashboard-jobs-light.png#only-light)
![Jobs page with the side panel of a running training job: stage, time limit, live loss, tokens per second and MFU](assets/dashboard-jobs-dark.png#only-dark)

| View | Shows |
|---|---|
| Jobs | State, partition, nodes, stage (Queued, Setting up, Training, Finishing), progress, live loss, MFU, tok/s, energy |
| Runs | Recent ExaAI runs including failed ones; benchmark results and GPU energy |
| Cluster limits | Your job slots per partition; nodes found faulty (avoided for 24 h, `BHASKERA_BAD_NODE_HOURS`) |

Job side panel tabs:

| Tab / button | Content |
|---|---|
| Metrics | GPU use, memory, power and network per node, 15 min to 6 h; **Charts** adds CPU, host memory, temperature, disk |
| Timeline | Time spent queued, setting up, training, finishing (`logs/timeline_<job id>.tsv`) |
| How it runs | Drawing of the job: data path, what each GPU holds, one step, saved files, model layers |
| Failure | Cause, node, fix, and the log line it is based on (**log line N** opens it) |

- **Remove** hides a run in MLflow (`mlflow runs restore --run-id <id>` brings it back). Running runs and other users' runs cannot be removed.
- A failure counts as resolved when a later job with the same name succeeds or is running.
- `BHASKERA_JOB_HISTORY_DAYS` limits the ended jobs listed.

The Training page lists every run with its dataset version, eval loss, GPU energy and benchmark change:

![Training page: runs with status, dataset version, eval loss, GPU energy and benchmark results](assets/dashboard-training-light.png)

## Create a recipe

![Create recipe dialog: three steps (tokenise data, create recipe, train), with method and model fields](assets/dashboard-create-light.png)

```mermaid
flowchart LR
    A[1 Model<br/>name, text/multimodal, method,<br/>LoRA or full, adapter name] --> B[2 Data<br/>pick prepared data<br/>or Prepare new data]
    B --> C[3 Training<br/>steps, LR, rank,<br/>checkpoints, extras] --> D[Check first<br/>or Save]
```

| Field | Notes |
|---|---|
| GPU | Shown only when the cluster has several GPU types; stored as `resources.gpu` |
| Kind | Language model or **Multimodal model** (then image, video, audio) |
| Method | QLoRA + DDP (usual start), DDP, FSDP2, HSDP, Pipeline or **Custom** |
| What to train | LoRA adapter (default) or whole model (lr 1e-5; no QLoRA or Pipeline) |
| Suggest a setup | Fills method and settings measured for the model and GPU |
| Data | Prepared data for the model's family first; data from another tokenizer is refused. **Add another dataset** trains on several, each with its share |
| Parallelism extras | Expert parallelism (DDP) and context parallelism (every method but Pipeline) |
| Checkpoints | On/off, every N steps, keep N, folder; space is checked |
| All settings | About 160 options, searchable; overrides the form |

A recipe never overwrites an existing file. **Custom** lets you paste or edit YAML, or start from a shipped starter; it is saved as your own copy with its own run name and checkpoint folder.

| Checkpoint type | Size (14B) |
|---|---|
| LoRA / QLoRA | about 0.5 GB |
| Full fine-tuning | about 140 GB (estimate) |

## Data and models

![Datasets page: each dataset with its versions, rows, size and train/validation parts](assets/dashboard-datasets-light.png)

**Add dataset** (Datasets):

| Method | Notes |
|---|---|
| Upload | One set (optionally hold out validation and test) or separate train/val/test; `.zip`/`.tar` is unpacked on the cluster |
| Hugging Face | [Downloads and versions](downloads.md) |
| Register a folder | A folder already on the cluster |

Dataset row menu (**⋮**): **Verify**, **Tokenise** (raw data; opens Prepare data with the version selected), **New version** (latest version).

**Add model** (Models) uploads a Hugging Face folder. Refused when `config.json` or a weight shard is missing, when the files are a LoRA adapter (merge it first) or GGUF.

**Models** lists registered model versions with aliases, eval loss and a hand-off note (hover). See [Model registry](registry.md).

## Chat

![Start inference dialog: model, model to compare, time limit, engine, nodes and partition](assets/dashboard-chat-light.png)

Press **Chat** on a finished run (a LoRA run needs `logging.mlflow_log_adapter: true`). A GPU node loads the model; choose **Open chat** on the Inference page when it is ready.

| Control | Effect |
|---|---|
| Tuned / Base / Both | Your fine-tuned model, the original, or both side by side |
| Options | Creativity (temperature) and longest answer |
| Attach | Images, video, audio (multimodal runs) |
| More options | Engine (Ray Serve, vLLM); uninstalled engines are greyed out |
| Suggested setup | The engine, nodes and GPUs the model needs, filled in when you choose a model. Change them if you like; the form says when they are too small |
| How will you use it? | **Chat on this dashboard**, or **Share with API keys**. To share, type the name people will use for the model |
| Open chat, Close chat | The chat opens when you choose **Open chat**. Closing it leaves the model running |
| Servers | How many jobs serve the model. Requests are divided between them |
| GPUs per node | A copy of the model runs on each GPU, so more GPUs answer more people at once |
| Restart automatically | Starts the server again if it crashes or its node fails |
| Stop endpoint | Stops the server and frees the node |

The server stops after 2 hours (`SERVE_HOURS`).

## API access

Let other people use a model you are serving, each with their own key. The full guide is [Sharing a model](sharing.md).

| Part of the page | What you can do |
|---|---|
| Gateway | The bar at the top starts or stops it. Started here, it answers only programs on the same machine |
| People | Add a person and set limits. Select a person to switch them off, or to create, replace and revoke keys |
| Shared models | See which servers are answering and when their jobs end |
| Use | Tokens per day over the last 30 days |
| Connect | Copy an example for any app, Python or curl |
| Copies | Add or remove a copy of a shared model on another node, or let it scale by itself. The same table is on the Inference page |

A key is shown once, when it is created.

## Benchmark and compare

![Evaluation page: benchmark scores per model, change against the base model, and model comparison](assets/dashboard-evaluation-light.png)

**Benchmark** runs lm-evaluation-harness tasks (ARC, HellaSwag, MMLU, GSM8K, …) on base and tuned models. Changes under twice the standard error read "no clear change". For Indian languages, pick a language under the standard tests and tick Belebele, Global PIQA, Global MMLU or IndicParam. GSM8K shows the score that finds the final number anywhere in the answer. Tick several models to run one job each. **Compare** in the panel of a benchmarked model (Evaluation) puts models side by side.

### Test the model on your own questions and find what to correct

1. Write `{"question": "...", "answer": "..."}` per line.
2. `python -m bhaskera.launcher.evaluate init-task --name my_test --data my.jsonl` (or **Benchmark › Add a test of your own**).
3. `./submit.sh eval --run <id> --tasks my_test --save-samples`
4. `python -m bhaskera.launcher.evaluate review <folder>`

| Review bucket | Meaning | Fix |
|---|---|---|
| Fixed | Tuning made it right | — |
| Broken | Base was right, tuned is wrong | Tuning too narrow or too long |
| Still wrong | Both wrong | Add or correct training examples |
| Still right | Both right | — |

A row passes when the first line of the reply contains the expected answer (case and punctuation ignored). Change `metric_list` in the generated task for other scoring. `logging.mlflow_eval_samples: <n>` stores sample predictions during training.

### Test on held-out data

**Benchmark › Add a test of your own › Held-out test data** offers each dataset with a test part. Scores are perplexity and bits per byte (lower is better).

```bash
python -m bhaskera.launcher.evaluate init-task --kind text --name support_test --data /path/to/test.jsonl
./submit.sh eval --run <run id> --tasks support_test
```

## Sweep

**Training › New training job › Hyperparameter sweep**: pick a base recipe and list values, for example `training.lr: 5e-5, 1e-4, 2e-4` and `lora.r: 8, 16`.

| Option | Effect |
|---|---|
| Every combination | One job per combination (3 × 2 = 6) |
| Random sample | N draws; ranges allowed (`loguniform 1e-5 1e-3`) |
| Check first | Writes trial recipes to `sweeps/<name>/`, submits nothing |
| Queue the trials | Submits up to the partition limit; press again for the rest |

Trials are named `<name>-01`, `-02`, … with tag `group=<name>`. Rank them with `python -m bhaskera.launcher.sweep report <name>`. The page starts at most 12 jobs an hour.

## Settings

Account menu › Settings (stored in this browser):

| Setting | Effect |
|---|---|
| Dark theme | Also the sun/moon switch in the top bar |
| Charts on Home | Training activity and eval-loss charts |
| Alert when a job ends | Desktop notification on finish, failure, timeout or cancel |
| Open menus on hover | Off = click to open |
| Less motion | No animations |
| Forget saved filters | Clears remembered searches and tabs |

!!! note "Job slots and shared accounts"
    "0 of 4 job slots used in gpu-debug" is the cluster's per-user submit limit, read from Slurm. On a shared Unix account, everyone's jobs count together and are all listed.

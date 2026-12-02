---
icon: material/console
---

# Command Reference

ExaAI is used from the terminal first; the [dashboard](homepage.md) runs the same commands. Load it with `module load bhaskera/1.0.0`
(or `source <install>/bhaskera-activate.sh`) and work in your run folder (`~/bhaskera-runs`, a copy of the kit with `submit.sh`).
Every option below is the command's own `--help`, collected from the installed version.

## Common tasks

| To do this | Run |
|---|---|
| Get advice for a model | `./submit.sh recommend <model folder> --tokens 50000000 --hours 6` |
| Prepare (tokenise) data | `./submit.sh tokenize configs/text/tokenize.yaml` |
| Check a recipe without queuing | `DRY_RUN=1 ./submit.sh recipes/my-run.yaml 4` |
| Train | `./submit.sh recipes/my-run.yaml <nodes> [hours]` |
| Continue a stopped run | `./submit.sh resume --run <run id>` |
| Save a trained model under a name | `python -m bhaskera.launcher.register add --run <run id> --name my-model --alias champion` |
| Chat with it | `./submit.sh serve --run my-model@champion [--engine vllm]` |
| Benchmark it (text) | `./submit.sh eval --run <run id> --tasks arc_easy,hellaswag` |
| Benchmark it (pictures, video, audio) | `python -m bhaskera.launcher.evaluate media --run <run id> --data val.jsonl` |
| Merged Hugging Face folder | `./submit.sh tool export merge --run <run id> --out exports/my-model` |
| Clean a data file | `./submit.sh tool data_tools clean in.jsonl out.jsonl --mask-pii` |
| The page, MLflow and the laptop tunnel | `bhaskera-dashboard ray` |

## submit.sh

`submit.sh` (in your run folder) puts every job on the right partition with the right time limit, from the cluster profile.

| Mode | Command | What it does |
|---|---|---|
| train | `./submit.sh <recipe.yaml> <nodes> [hours]` | runs `bhaskera-preflight`, then the training job |
| tokenize | `./submit.sh tokenize <tokenize.yaml>` | prepare data (1 node) |
| resume | `./submit.sh resume --run <id> [--step N] [--nodes N] [--hours H]` | continue a stopped run from its last or an earlier checkpoint |
| serve | `./submit.sh serve --run <id> [--engine ray\|vllm\|sglang\|auto] [--nodes N]` | chat server for a trained model |
| eval | `./submit.sh eval --run <id> --tasks <list> [--limit N]` | benchmark the tuned model next to its base |
| judge | `./submit.sh judge --run <id> --judge-model <folder> --mode pairwise\|rubric\|code` | judge or code-test a model (1 GPU node) |
| tool | `./submit.sh tool export merge ...`, `./submit.sh tool data_tools clean ...` | CPU jobs: export, data cleaning |
| recommend | `./submit.sh recommend <model> [--tokens N --hours H] [--full]` | advice only; submits nothing |

Environment: `SLURM_ACCOUNT` (optional; looked up when unset), `BHASKERA_EXCLUDE=node1,node2` (keep jobs off nodes), `DRY_RUN=1` (every check, no sbatch).

## Commands

### bhaskera-train

Run a training job's Ray program (submit.sh and the dashboard call it inside the Slurm job).

```
train.py [-h] --config CONFIG [--num-workers NUM_WORKERS] [--max-failures MAX_FAILURES] [--storage-path STORAGE_PATH] [--no-dashboard] [--dashboard-port DASHBOARD_PORT]
```

ExaAI training launcher

| Option | Meaning |
|---|---|
| `--config CONFIG` | Path to YAML config |
| `--num-workers NUM_WORKERS` | Number of GPU workers (default: all visible GPUs) |
| `--max-failures MAX_FAILURES` | Ray fault tolerance — worker restart limit |
| `--storage-path STORAGE_PATH` | Ray Train storage path (overrides config) |
| `--no-dashboard` | Disable Ray Dashboard for this run (overrides config) |
| `--dashboard-port DASHBOARD_PORT` | Ray Dashboard port (overrides config) |

### bhaskera-tokenize

Turn raw data into the tokenised cache a recipe trains on.

```
bhaskera-tokenize [-h] --config CONFIG [--dataset DATASET] [--storage-path STORAGE_PATH] [--overwrite] [--num-workers NUM_WORKERS] [--split {train,val,both,none}] [--format FORMAT] [--train-path TRAIN_PATH] [--val-path VAL_PATH]
```

One-shot tokenization CLI. Tokenizes a dataset once and writes to disk. Subsequent runs with the same config return immediately (cache hit).

| Option | Meaning |
|---|---|
| `--config CONFIG` | Path to ExaAI YAML config |
| `--dataset DATASET` | Dataset name to tokenize (overrides config.data.name) |
| `--storage-path STORAGE_PATH` | Root directory for tokenized parquet cache (overrides config.data.cache_dir) |
| `--overwrite` | Force re-tokenization even if a valid cache exists |
| `--num-workers NUM_WORKERS` | Number of Ray CPU workers (overrides config.data.num_workers) |
| `--split {train,val,both,none}` | Which split(s) to tokenize. 'none' disables split handling. Only meaningful for the 'local' dataset. |
| `--format FORMAT` | Format renderer name: chatml \| alpaca \| sharegpt \| prompt_completion \| dolly \| qa \| scored_response \| tool_calling \| reasoning \| <custom>. Overrides config.data.format. |
| `--train-path TRAIN_PATH` | Path/dir/glob for train data (overrides config.data.train_path) |
| `--val-path VAL_PATH` | Path/dir/glob for val data (overrides config.data.val_path) |

#### bhaskera-tokenize train

```
bhaskera-tokenize [-h] --config CONFIG [--dataset DATASET] [--storage-path STORAGE_PATH] [--overwrite] [--num-workers NUM_WORKERS] [--split {train,val,both,none}] [--format FORMAT] [--train-path TRAIN_PATH] [--val-path VAL_PATH]
```

| Option | Meaning |
|---|---|
| `--config CONFIG` | Path to ExaAI YAML config |
| `--dataset DATASET` | Dataset name to tokenize (overrides config.data.name) |
| `--storage-path STORAGE_PATH` | Root directory for tokenized parquet cache (overrides config.data.cache_dir) |
| `--overwrite` | Force re-tokenization even if a valid cache exists |
| `--num-workers NUM_WORKERS` | Number of Ray CPU workers (overrides config.data.num_workers) |
| `--split {train,val,both,none}` | Which split(s) to tokenize. 'none' disables split handling. Only meaningful for the 'local' dataset. |
| `--format FORMAT` | Format renderer name: chatml \| alpaca \| sharegpt \| prompt_completion \| dolly \| qa \| scored_response \| tool_calling \| reasoning \| <custom>. Overrides config.data.format. |
| `--train-path TRAIN_PATH` | Path/dir/glob for train data (overrides config.data.train_path) |
| `--val-path VAL_PATH` | Path/dir/glob for val data (overrides config.data.val_path) |

#### bhaskera-tokenize val

```
bhaskera-tokenize [-h] --config CONFIG [--dataset DATASET] [--storage-path STORAGE_PATH] [--overwrite] [--num-workers NUM_WORKERS] [--split {train,val,both,none}] [--format FORMAT] [--train-path TRAIN_PATH] [--val-path VAL_PATH]
```

| Option | Meaning |
|---|---|
| `--config CONFIG` | Path to ExaAI YAML config |
| `--dataset DATASET` | Dataset name to tokenize (overrides config.data.name) |
| `--storage-path STORAGE_PATH` | Root directory for tokenized parquet cache (overrides config.data.cache_dir) |
| `--overwrite` | Force re-tokenization even if a valid cache exists |
| `--num-workers NUM_WORKERS` | Number of Ray CPU workers (overrides config.data.num_workers) |
| `--split {train,val,both,none}` | Which split(s) to tokenize. 'none' disables split handling. Only meaningful for the 'local' dataset. |
| `--format FORMAT` | Format renderer name: chatml \| alpaca \| sharegpt \| prompt_completion \| dolly \| qa \| scored_response \| tool_calling \| reasoning \| <custom>. Overrides config.data.format. |
| `--train-path TRAIN_PATH` | Path/dir/glob for train data (overrides config.data.train_path) |
| `--val-path VAL_PATH` | Path/dir/glob for val data (overrides config.data.val_path) |

#### bhaskera-tokenize both

```
bhaskera-tokenize [-h] --config CONFIG [--dataset DATASET] [--storage-path STORAGE_PATH] [--overwrite] [--num-workers NUM_WORKERS] [--split {train,val,both,none}] [--format FORMAT] [--train-path TRAIN_PATH] [--val-path VAL_PATH]
```

| Option | Meaning |
|---|---|
| `--config CONFIG` | Path to ExaAI YAML config |
| `--dataset DATASET` | Dataset name to tokenize (overrides config.data.name) |
| `--storage-path STORAGE_PATH` | Root directory for tokenized parquet cache (overrides config.data.cache_dir) |
| `--overwrite` | Force re-tokenization even if a valid cache exists |
| `--num-workers NUM_WORKERS` | Number of Ray CPU workers (overrides config.data.num_workers) |
| `--split {train,val,both,none}` | Which split(s) to tokenize. 'none' disables split handling. Only meaningful for the 'local' dataset. |
| `--format FORMAT` | Format renderer name: chatml \| alpaca \| sharegpt \| prompt_completion \| dolly \| qa \| scored_response \| tool_calling \| reasoning \| <custom>. Overrides config.data.format. |
| `--train-path TRAIN_PATH` | Path/dir/glob for train data (overrides config.data.train_path) |
| `--val-path VAL_PATH` | Path/dir/glob for val data (overrides config.data.val_path) |

#### bhaskera-tokenize none

```
bhaskera-tokenize [-h] --config CONFIG [--dataset DATASET] [--storage-path STORAGE_PATH] [--overwrite] [--num-workers NUM_WORKERS] [--split {train,val,both,none}] [--format FORMAT] [--train-path TRAIN_PATH] [--val-path VAL_PATH]
```

| Option | Meaning |
|---|---|
| `--config CONFIG` | Path to ExaAI YAML config |
| `--dataset DATASET` | Dataset name to tokenize (overrides config.data.name) |
| `--storage-path STORAGE_PATH` | Root directory for tokenized parquet cache (overrides config.data.cache_dir) |
| `--overwrite` | Force re-tokenization even if a valid cache exists |
| `--num-workers NUM_WORKERS` | Number of Ray CPU workers (overrides config.data.num_workers) |
| `--split {train,val,both,none}` | Which split(s) to tokenize. 'none' disables split handling. Only meaningful for the 'local' dataset. |
| `--format FORMAT` | Format renderer name: chatml \| alpaca \| sharegpt \| prompt_completion \| dolly \| qa \| scored_response \| tool_calling \| reasoning \| <custom>. Overrides config.data.format. |
| `--train-path TRAIN_PATH` | Path/dir/glob for train data (overrides config.data.train_path) |
| `--val-path VAL_PATH` | Path/dir/glob for val data (overrides config.data.val_path) |

### bhaskera-data

Check, clean, convert and mask personal data in data files.

```
bhaskera-data [-h] {inspect,clean,convert,dedupe,filter,split} ...
```

Inspect, clean, convert and split a training file of any type (JSONL, JSON, CSV, TSV, Parquet, Arrow, text; .gz too).

#### bhaskera-data inspect

```
bhaskera-data inspect [-h] [--format FORMAT] [--text-split {file,paragraphs,lines}] [--tokenizer TOKENIZER] [--seq-len SEQ_LEN] [--preview PREVIEW] input
```

| Option | Meaning |
|---|---|
| `input` |  |
| `--format FORMAT` | chatml (default), alpaca, sharegpt, prompt_completion, dolly, qa, scored_response, tool_calling, reasoning, or text (plain text) |
| `--text-split {file,paragraphs,lines}` | plain text files: one row per paragraph (default), line or file |
| `--tokenizer TOKENIZER` | model folder: exact token counts |
| `--seq-len SEQ_LEN` |  |
| `--preview PREVIEW` | show this many rendered rows |

#### bhaskera-data clean

```
bhaskera-data clean [-h] [--format FORMAT] [--text-split {file,paragraphs,lines}] [--tokenizer TOKENIZER] [--min-tokens MIN_TOKENS] [--max-tokens MAX_TOKENS] [--mask-pii] [--keep-without-answer] [--keep-duplicates] input output
```

| Option | Meaning |
|---|---|
| `input` |  |
| `output` |  |
| `--format FORMAT` | chatml (default), alpaca, sharegpt, prompt_completion, dolly, qa, scored_response, tool_calling, reasoning, or text (plain text) |
| `--text-split {file,paragraphs,lines}` | plain text files: one row per paragraph (default), line or file |
| `--tokenizer TOKENIZER` | model folder: exact token counts |
| `--min-tokens MIN_TOKENS` |  |
| `--max-tokens MAX_TOKENS` |  |
| `--mask-pii` | replace e-mail addresses, phone numbers, card numbers, IP addresses and secret keys |
| `--keep-without-answer` |  |
| `--keep-duplicates` |  |

#### bhaskera-data convert

```
bhaskera-data convert [-h] [--text-split {file,paragraphs,lines}] input output
```

| Option | Meaning |
|---|---|
| `input` |  |
| `output` |  |
| `--text-split {file,paragraphs,lines}` |  |

#### bhaskera-data dedupe

```
bhaskera-data dedupe [-h] [--format FORMAT] [--text-split {file,paragraphs,lines}] [--tokenizer TOKENIZER] input output
```

| Option | Meaning |
|---|---|
| `input` |  |
| `output` |  |
| `--format FORMAT` | chatml (default), alpaca, sharegpt, prompt_completion, dolly, qa, scored_response, tool_calling, reasoning, or text (plain text) |
| `--text-split {file,paragraphs,lines}` | plain text files: one row per paragraph (default), line or file |
| `--tokenizer TOKENIZER` | model folder: exact token counts |

#### bhaskera-data filter

```
bhaskera-data filter [-h] [--format FORMAT] [--text-split {file,paragraphs,lines}] [--tokenizer TOKENIZER] [--min-tokens MIN_TOKENS] [--max-tokens MAX_TOKENS] [--keep-without-answer] input output
```

| Option | Meaning |
|---|---|
| `input` |  |
| `output` |  |
| `--format FORMAT` | chatml (default), alpaca, sharegpt, prompt_completion, dolly, qa, scored_response, tool_calling, reasoning, or text (plain text) |
| `--text-split {file,paragraphs,lines}` | plain text files: one row per paragraph (default), line or file |
| `--tokenizer TOKENIZER` | model folder: exact token counts |
| `--min-tokens MIN_TOKENS` |  |
| `--max-tokens MAX_TOKENS` |  |
| `--keep-without-answer` |  |

#### bhaskera-data split

```
bhaskera-data split [-h] [--val-fraction VAL_FRACTION] [--seed SEED] [--train-out TRAIN_OUT] [--val-out VAL_OUT] input
```

| Option | Meaning |
|---|---|
| `input` |  |
| `--val-fraction VAL_FRACTION` |  |
| `--seed SEED` |  |
| `--train-out TRAIN_OUT` |  |
| `--val-out VAL_OUT` |  |

### bhaskera-evaluate

Benchmark a tuned model against its base: text benchmarks (run) and pictures, video or audio (media).

```
bhaskera-evaluate [-h] {run,prepare,init-task,review,show,where,media} ...
```

Benchmark a tuned model against its base model.

#### bhaskera-evaluate run

```
bhaskera-evaluate run [-h] [--run RUN] [--model MODEL] [--adapter ADAPTER] [--tasks TASKS] [--limit LIMIT] [--num-fewshot NUM_FEWSHOT] [--batch-size BATCH_SIZE] [--dtype DTYPE] [--4bit] [--device DEVICE] [--skip-base] [--tasks-dir TASKS_DIR] [--save-samples] [--samples-dir SAMPLES_DIR] [--out OUT] [--store STORE] [--mlflow]
```

| Option | Meaning |
|---|---|
| `--run RUN` | MLflow run id of the training run: finds the base model and the adapter, stores the result there |
| `--model MODEL` | base model folder |
| `--adapter ADAPTER` | adapter folder (adapter_config.json, adapter_model.safetensors) |
| `--tasks TASKS` | comma-separated harness tasks (default arc_easy,hellaswag) |
| `--limit LIMIT` | use only this many examples per task (quick check) |
| `--num-fewshot NUM_FEWSHOT` |  |
| `--batch-size BATCH_SIZE` |  |
| `--dtype DTYPE` |  |
| `--4bit` | load the base model in 4 bit (as QLoRA trained it) |
| `--device DEVICE` |  |
| `--skip-base` | evaluate only the tuned model |
| `--tasks-dir TASKS_DIR` | folder with your own task definitions (default: ./tasks or $BHASKERA_TASKS_DIR) |
| `--save-samples` | keep every example's prompt, answer and response, to review mistakes |
| `--samples-dir SAMPLES_DIR` | where --save-samples writes (default: <out>_samples) |
| `--out OUT` |  |
| `--store STORE` | MLflow store (default ~/mlflow-runs) |
| `--mlflow` | store the result in a new MLflow run when --run is not given |

#### bhaskera-evaluate prepare

```
bhaskera-evaluate prepare [-h] [--tasks TASKS] [--tasks-dir TASKS_DIR]
```

| Option | Meaning |
|---|---|
| `--tasks TASKS` |  |
| `--tasks-dir TASKS_DIR` |  |

#### bhaskera-evaluate init-task

```
bhaskera-evaluate init-task [-h] --name NAME --data DATA [--question-field QUESTION_FIELD] [--answer-field ANSWER_FIELD] [--out OUT]
```

| Option | Meaning |
|---|---|
| `--name NAME` |  |
| `--data DATA` | JSONL file, one example per line |
| `--question-field QUESTION_FIELD` |  |
| `--answer-field ANSWER_FIELD` |  |
| `--out OUT` | folder for the task definition (default ./tasks) |

#### bhaskera-evaluate review

```
bhaskera-evaluate review [-h] [--show SHOW] [--threshold THRESHOLD] folder
```

| Option | Meaning |
|---|---|
| `folder` | the folder --save-samples wrote |
| `--show SHOW` | examples to print per group (default 3) |
| `--threshold THRESHOLD` | a score at or above this counts as right |

#### bhaskera-evaluate show

```
bhaskera-evaluate show [-h] file
```

| Option | Meaning |
|---|---|
| `file` |  |

#### bhaskera-evaluate where

```
bhaskera-evaluate where [-h] [--store STORE] run
```

| Option | Meaning |
|---|---|
| `run` | a run id or a registered name (name, name:3, name@alias) |
| `--store STORE` | MLflow store (default: the usual one) |

#### bhaskera-evaluate media

```
bhaskera-evaluate media [-h] [--run RUN] [--model MODEL] [--adapter ADAPTER] --data DATA [--format FORMAT] [--format-options FORMAT_OPTIONS] [--media-root MEDIA_ROOT] [--limit LIMIT] [--max-tokens MAX_TOKENS] [--skip-base] [--out OUT] [--store STORE] [--mlflow]
```

| Option | Meaning |
|---|---|
| `--run RUN` | MLflow run id or registered name of the training run (finds the base model and the adapter) |
| `--model MODEL` | base model folder |
| `--adapter ADAPTER` | adapter folder |
| `--data DATA` | held-out examples (JSONL or JSON), in any layout the trainer reads |
| `--format FORMAT` | chatml (default), llava, caption, vqa, transcription or openai |
| `--format-options FORMAT_OPTIONS` | JSON, as data.format_options in a recipe |
| `--media-root MEDIA_ROOT` | folder for relative file paths (default: the data file's folder) |
| `--limit LIMIT` | use only the first N examples |
| `--max-tokens MAX_TOKENS` |  |
| `--skip-base` | score only the tuned model |
| `--out OUT` |  |
| `--store STORE` |  |
| `--mlflow` | store the result in a new MLflow run when --run is not given |

### bhaskera-sweep

Try several values of a few options, one training job each, and rank the runs.

```
bhaskera-sweep [-h] {plan,submit,report} ...
```

Hyperparameter sweeps.

#### bhaskera-sweep plan

```
bhaskera-sweep plan [-h] spec
```

| Option | Meaning |
|---|---|
| `spec` |  |

#### bhaskera-sweep submit

```
bhaskera-sweep submit [-h] spec
```

| Option | Meaning |
|---|---|
| `spec` |  |

#### bhaskera-sweep report

```
bhaskera-sweep report [-h] [--store STORE] [--top TOP] name
```

| Option | Meaning |
|---|---|
| `name` |  |
| `--store STORE` | MLflow store (default: ~/mlflow-runs) |
| `--top TOP` |  |

### bhaskera-dashboard

The ExaAI page (Train, Serve, Evaluate, Registry, Monitor) and MLflow, with the tunnel command for your laptop.

```
bhaskera-dashboard [-h] [--login-port PORT] [--job ID] [--ray-port RAY_PORT] [--info] [--store URI] [--port PORT] [--login-node HOSTNAME] [--stay] [--node LOGIN_NODE] [--user USER] [--bind ADDRESS] [--hub-port PORT] [--no-save] [-v] [{start,stop,status,tunnel,ray,ssh-config,portal}]
```

Manage the MLflow UI for ExaAI training runs.

| Option | Meaning |
|---|---|
| `--login-port PORT` | SSH port used to log in to the cluster (saved by 'start'; env: BHASKERA_LOGIN_PORT). |
| `--job ID` | Slurm job id for the 'ray' subcommand (default: your newest ExaAI job, running or queued). |
| `--ray-port RAY_PORT` | Port on your laptop for the Ray Dashboard in the printed command (default: 8265). |
| `--info` | With 'ray': only print the laptop command, do not wait for a job. |
| `--store URI` | MLflow file-store path (default: ~/mlflow-runs). Env override: MLFLOW_TRACKING_URI. |
| `--port PORT` | Port for the MLflow UI (default: 5000). Env override: MLFLOW_PORT. |
| `--login-node HOSTNAME` | Login-node hostname to print in the ssh -L command (default: current hostname). |
| `--stay` | With 'ray': do not move to a login node with internet when this one has none. |
| `--node LOGIN_NODE` | With 'ray': the login node to run the page on, for example login01 (the one with internet). The printed command logs in and goes on to that node. |
| `--user USER` | SSH username for the tunnel command (default: omitted). |
| `--bind ADDRESS` | 'portal' only: the address to listen on (the portal's proxy must reach it). Default 127.0.0.1. |
| `--hub-port PORT` | the port the page listens on ('ray': the one the tunnel command forwards to; set by that command). |
| `--no-save` | Do not persist config to ~/.bhaskera/mlflow-ui.json. |
| `-v, --verbose` | Enable debug logging. |

#### bhaskera-dashboard start

```
bhaskera-dashboard [-h] [--login-port PORT] [--job ID] [--ray-port RAY_PORT] [--info] [--store URI] [--port PORT] [--login-node HOSTNAME] [--stay] [--node LOGIN_NODE] [--user USER] [--bind ADDRESS] [--hub-port PORT] [--no-save] [-v] [{start,stop,status,tunnel,ray,ssh-config,portal}]
```

| Option | Meaning |
|---|---|
| `--login-port PORT` | SSH port used to log in to the cluster (saved by 'start'; env: BHASKERA_LOGIN_PORT). |
| `--job ID` | Slurm job id for the 'ray' subcommand (default: your newest ExaAI job, running or queued). |
| `--ray-port RAY_PORT` | Port on your laptop for the Ray Dashboard in the printed command (default: 8265). |
| `--info` | With 'ray': only print the laptop command, do not wait for a job. |
| `--store URI` | MLflow file-store path (default: ~/mlflow-runs). Env override: MLFLOW_TRACKING_URI. |
| `--port PORT` | Port for the MLflow UI (default: 5000). Env override: MLFLOW_PORT. |
| `--login-node HOSTNAME` | Login-node hostname to print in the ssh -L command (default: current hostname). |
| `--stay` | With 'ray': do not move to a login node with internet when this one has none. |
| `--node LOGIN_NODE` | With 'ray': the login node to run the page on, for example login01 (the one with internet). The printed command logs in and goes on to that node. |
| `--user USER` | SSH username for the tunnel command (default: omitted). |
| `--bind ADDRESS` | 'portal' only: the address to listen on (the portal's proxy must reach it). Default 127.0.0.1. |
| `--hub-port PORT` | the port the page listens on ('ray': the one the tunnel command forwards to; set by that command). |
| `--no-save` | Do not persist config to ~/.bhaskera/mlflow-ui.json. |
| `-v, --verbose` | Enable debug logging. |

#### bhaskera-dashboard stop

```
bhaskera-dashboard [-h] [--login-port PORT] [--job ID] [--ray-port RAY_PORT] [--info] [--store URI] [--port PORT] [--login-node HOSTNAME] [--stay] [--node LOGIN_NODE] [--user USER] [--bind ADDRESS] [--hub-port PORT] [--no-save] [-v] [{start,stop,status,tunnel,ray,ssh-config,portal}]
```

| Option | Meaning |
|---|---|
| `--login-port PORT` | SSH port used to log in to the cluster (saved by 'start'; env: BHASKERA_LOGIN_PORT). |
| `--job ID` | Slurm job id for the 'ray' subcommand (default: your newest ExaAI job, running or queued). |
| `--ray-port RAY_PORT` | Port on your laptop for the Ray Dashboard in the printed command (default: 8265). |
| `--info` | With 'ray': only print the laptop command, do not wait for a job. |
| `--store URI` | MLflow file-store path (default: ~/mlflow-runs). Env override: MLFLOW_TRACKING_URI. |
| `--port PORT` | Port for the MLflow UI (default: 5000). Env override: MLFLOW_PORT. |
| `--login-node HOSTNAME` | Login-node hostname to print in the ssh -L command (default: current hostname). |
| `--stay` | With 'ray': do not move to a login node with internet when this one has none. |
| `--node LOGIN_NODE` | With 'ray': the login node to run the page on, for example login01 (the one with internet). The printed command logs in and goes on to that node. |
| `--user USER` | SSH username for the tunnel command (default: omitted). |
| `--bind ADDRESS` | 'portal' only: the address to listen on (the portal's proxy must reach it). Default 127.0.0.1. |
| `--hub-port PORT` | the port the page listens on ('ray': the one the tunnel command forwards to; set by that command). |
| `--no-save` | Do not persist config to ~/.bhaskera/mlflow-ui.json. |
| `-v, --verbose` | Enable debug logging. |

#### bhaskera-dashboard status

```
bhaskera-dashboard [-h] [--login-port PORT] [--job ID] [--ray-port RAY_PORT] [--info] [--store URI] [--port PORT] [--login-node HOSTNAME] [--stay] [--node LOGIN_NODE] [--user USER] [--bind ADDRESS] [--hub-port PORT] [--no-save] [-v] [{start,stop,status,tunnel,ray,ssh-config,portal}]
```

| Option | Meaning |
|---|---|
| `--login-port PORT` | SSH port used to log in to the cluster (saved by 'start'; env: BHASKERA_LOGIN_PORT). |
| `--job ID` | Slurm job id for the 'ray' subcommand (default: your newest ExaAI job, running or queued). |
| `--ray-port RAY_PORT` | Port on your laptop for the Ray Dashboard in the printed command (default: 8265). |
| `--info` | With 'ray': only print the laptop command, do not wait for a job. |
| `--store URI` | MLflow file-store path (default: ~/mlflow-runs). Env override: MLFLOW_TRACKING_URI. |
| `--port PORT` | Port for the MLflow UI (default: 5000). Env override: MLFLOW_PORT. |
| `--login-node HOSTNAME` | Login-node hostname to print in the ssh -L command (default: current hostname). |
| `--stay` | With 'ray': do not move to a login node with internet when this one has none. |
| `--node LOGIN_NODE` | With 'ray': the login node to run the page on, for example login01 (the one with internet). The printed command logs in and goes on to that node. |
| `--user USER` | SSH username for the tunnel command (default: omitted). |
| `--bind ADDRESS` | 'portal' only: the address to listen on (the portal's proxy must reach it). Default 127.0.0.1. |
| `--hub-port PORT` | the port the page listens on ('ray': the one the tunnel command forwards to; set by that command). |
| `--no-save` | Do not persist config to ~/.bhaskera/mlflow-ui.json. |
| `-v, --verbose` | Enable debug logging. |

#### bhaskera-dashboard tunnel

```
bhaskera-dashboard [-h] [--login-port PORT] [--job ID] [--ray-port RAY_PORT] [--info] [--store URI] [--port PORT] [--login-node HOSTNAME] [--stay] [--node LOGIN_NODE] [--user USER] [--bind ADDRESS] [--hub-port PORT] [--no-save] [-v] [{start,stop,status,tunnel,ray,ssh-config,portal}]
```

| Option | Meaning |
|---|---|
| `--login-port PORT` | SSH port used to log in to the cluster (saved by 'start'; env: BHASKERA_LOGIN_PORT). |
| `--job ID` | Slurm job id for the 'ray' subcommand (default: your newest ExaAI job, running or queued). |
| `--ray-port RAY_PORT` | Port on your laptop for the Ray Dashboard in the printed command (default: 8265). |
| `--info` | With 'ray': only print the laptop command, do not wait for a job. |
| `--store URI` | MLflow file-store path (default: ~/mlflow-runs). Env override: MLFLOW_TRACKING_URI. |
| `--port PORT` | Port for the MLflow UI (default: 5000). Env override: MLFLOW_PORT. |
| `--login-node HOSTNAME` | Login-node hostname to print in the ssh -L command (default: current hostname). |
| `--stay` | With 'ray': do not move to a login node with internet when this one has none. |
| `--node LOGIN_NODE` | With 'ray': the login node to run the page on, for example login01 (the one with internet). The printed command logs in and goes on to that node. |
| `--user USER` | SSH username for the tunnel command (default: omitted). |
| `--bind ADDRESS` | 'portal' only: the address to listen on (the portal's proxy must reach it). Default 127.0.0.1. |
| `--hub-port PORT` | the port the page listens on ('ray': the one the tunnel command forwards to; set by that command). |
| `--no-save` | Do not persist config to ~/.bhaskera/mlflow-ui.json. |
| `-v, --verbose` | Enable debug logging. |

#### bhaskera-dashboard ray

```
bhaskera-dashboard [-h] [--login-port PORT] [--job ID] [--ray-port RAY_PORT] [--info] [--store URI] [--port PORT] [--login-node HOSTNAME] [--stay] [--node LOGIN_NODE] [--user USER] [--bind ADDRESS] [--hub-port PORT] [--no-save] [-v] [{start,stop,status,tunnel,ray,ssh-config,portal}]
```

| Option | Meaning |
|---|---|
| `--login-port PORT` | SSH port used to log in to the cluster (saved by 'start'; env: BHASKERA_LOGIN_PORT). |
| `--job ID` | Slurm job id for the 'ray' subcommand (default: your newest ExaAI job, running or queued). |
| `--ray-port RAY_PORT` | Port on your laptop for the Ray Dashboard in the printed command (default: 8265). |
| `--info` | With 'ray': only print the laptop command, do not wait for a job. |
| `--store URI` | MLflow file-store path (default: ~/mlflow-runs). Env override: MLFLOW_TRACKING_URI. |
| `--port PORT` | Port for the MLflow UI (default: 5000). Env override: MLFLOW_PORT. |
| `--login-node HOSTNAME` | Login-node hostname to print in the ssh -L command (default: current hostname). |
| `--stay` | With 'ray': do not move to a login node with internet when this one has none. |
| `--node LOGIN_NODE` | With 'ray': the login node to run the page on, for example login01 (the one with internet). The printed command logs in and goes on to that node. |
| `--user USER` | SSH username for the tunnel command (default: omitted). |
| `--bind ADDRESS` | 'portal' only: the address to listen on (the portal's proxy must reach it). Default 127.0.0.1. |
| `--hub-port PORT` | the port the page listens on ('ray': the one the tunnel command forwards to; set by that command). |
| `--no-save` | Do not persist config to ~/.bhaskera/mlflow-ui.json. |
| `-v, --verbose` | Enable debug logging. |

#### bhaskera-dashboard ssh-config

```
bhaskera-dashboard [-h] [--login-port PORT] [--job ID] [--ray-port RAY_PORT] [--info] [--store URI] [--port PORT] [--login-node HOSTNAME] [--stay] [--node LOGIN_NODE] [--user USER] [--bind ADDRESS] [--hub-port PORT] [--no-save] [-v] [{start,stop,status,tunnel,ray,ssh-config,portal}]
```

| Option | Meaning |
|---|---|
| `--login-port PORT` | SSH port used to log in to the cluster (saved by 'start'; env: BHASKERA_LOGIN_PORT). |
| `--job ID` | Slurm job id for the 'ray' subcommand (default: your newest ExaAI job, running or queued). |
| `--ray-port RAY_PORT` | Port on your laptop for the Ray Dashboard in the printed command (default: 8265). |
| `--info` | With 'ray': only print the laptop command, do not wait for a job. |
| `--store URI` | MLflow file-store path (default: ~/mlflow-runs). Env override: MLFLOW_TRACKING_URI. |
| `--port PORT` | Port for the MLflow UI (default: 5000). Env override: MLFLOW_PORT. |
| `--login-node HOSTNAME` | Login-node hostname to print in the ssh -L command (default: current hostname). |
| `--stay` | With 'ray': do not move to a login node with internet when this one has none. |
| `--node LOGIN_NODE` | With 'ray': the login node to run the page on, for example login01 (the one with internet). The printed command logs in and goes on to that node. |
| `--user USER` | SSH username for the tunnel command (default: omitted). |
| `--bind ADDRESS` | 'portal' only: the address to listen on (the portal's proxy must reach it). Default 127.0.0.1. |
| `--hub-port PORT` | the port the page listens on ('ray': the one the tunnel command forwards to; set by that command). |
| `--no-save` | Do not persist config to ~/.bhaskera/mlflow-ui.json. |
| `-v, --verbose` | Enable debug logging. |

#### bhaskera-dashboard portal

```
bhaskera-dashboard [-h] [--login-port PORT] [--job ID] [--ray-port RAY_PORT] [--info] [--store URI] [--port PORT] [--login-node HOSTNAME] [--stay] [--node LOGIN_NODE] [--user USER] [--bind ADDRESS] [--hub-port PORT] [--no-save] [-v] [{start,stop,status,tunnel,ray,ssh-config,portal}]
```

| Option | Meaning |
|---|---|
| `--login-port PORT` | SSH port used to log in to the cluster (saved by 'start'; env: BHASKERA_LOGIN_PORT). |
| `--job ID` | Slurm job id for the 'ray' subcommand (default: your newest ExaAI job, running or queued). |
| `--ray-port RAY_PORT` | Port on your laptop for the Ray Dashboard in the printed command (default: 8265). |
| `--info` | With 'ray': only print the laptop command, do not wait for a job. |
| `--store URI` | MLflow file-store path (default: ~/mlflow-runs). Env override: MLFLOW_TRACKING_URI. |
| `--port PORT` | Port for the MLflow UI (default: 5000). Env override: MLFLOW_PORT. |
| `--login-node HOSTNAME` | Login-node hostname to print in the ssh -L command (default: current hostname). |
| `--stay` | With 'ray': do not move to a login node with internet when this one has none. |
| `--node LOGIN_NODE` | With 'ray': the login node to run the page on, for example login01 (the one with internet). The printed command logs in and goes on to that node. |
| `--user USER` | SSH username for the tunnel command (default: omitted). |
| `--bind ADDRESS` | 'portal' only: the address to listen on (the portal's proxy must reach it). Default 127.0.0.1. |
| `--hub-port PORT` | the port the page listens on ('ray': the one the tunnel command forwards to; set by that command). |
| `--no-save` | Do not persist config to ~/.bhaskera/mlflow-ui.json. |
| `-v, --verbose` | Enable debug logging. |

### bhaskera-preflight

Check a recipe before it is queued: model, data, memory, GPUs.

```
preflight.py [-h] --config CONFIG [--num-gpus NUM_GPUS] [--gpu-mem-gb GPU_MEM_GB]
```

Preflight checks for an ExaAI training config

| Option | Meaning |
|---|---|
| `--config CONFIG` |  |
| `--num-gpus NUM_GPUS` | planned GPU count (default: show a table) |
| `--gpu-mem-gb GPU_MEM_GB` | per-GPU memory in GB (default: gpu_mem_gb of the cluster profile, else 80) |

### bhaskera-nodes

Nodes that earlier jobs found faulty; future jobs stay off them.

```
bhaskera-nodes [-h] [--extra EXTRA] [{list,exclude,forget}] [host]
```

Nodes that ExaAI jobs found faulty.

| Option | Meaning |
|---|---|
| `host` |  |
| `--extra EXTRA` | exclude: nodes to add to the output |

#### bhaskera-nodes list

```
bhaskera-nodes [-h] [--extra EXTRA] [{list,exclude,forget}] [host]
```

| Option | Meaning |
|---|---|
| `host` |  |
| `--extra EXTRA` | exclude: nodes to add to the output |

#### bhaskera-nodes exclude

```
bhaskera-nodes [-h] [--extra EXTRA] [{list,exclude,forget}] [host]
```

| Option | Meaning |
|---|---|
| `host` |  |
| `--extra EXTRA` | exclude: nodes to add to the output |

#### bhaskera-nodes forget

```
bhaskera-nodes [-h] [--extra EXTRA] [{list,exclude,forget}] [host]
```

| Option | Meaning |
|---|---|
| `host` |  |
| `--extra EXTRA` | exclude: nodes to add to the output |

### bhaskera-diag

Print what a running or failed job left behind, for a quick diagnosis.

```
diagnostics.py [-h] [--num-workers NUM_WORKERS]
```

| Option | Meaning |
|---|---|
| `--num-workers NUM_WORKERS` |  |

### bhaskera-diagnose

Explain a failed job in plain words, from its log.

```
bhaskera-diagnose [-h] [--map MAP] [--no-remember] log
```

Explain why an ExaAI job failed.

| Option | Meaning |
|---|---|
| `log` | the job log file |
| `--map MAP` | JSON file {infiniband address: node}, written by the node check |
| `--no-remember` | do not put faulty nodes on the list |

### bhaskera-infer

Generate text with a model and an adapter on one GPU (quick check).

```
bhaskera-infer [-h] [--config CONFIG] [--model MODEL] [--device DEVICE] (--prompt PROMPT | --prompt-file FILE) [--max-new-tokens MAX_NEW_TOKENS] [--temperature TEMPERATURE] [--top-p TOP_P] [--top-k TOP_K] [--no-sample] [--kv-cache {static,turboquant,none}] [--key-bits KEY_BITS] [--value-bits VALUE_BITS] [--residual-window RESIDUAL_WINDOW] [--speculative] [--draft-model DRAFT_MODEL] [--num-draft-tokens NUM_DRAFT_TOKENS] [--show-thinking] [--system-prompt SYSTEM_PROMPT] [--output-file FILE] [--return-full] [--torch-compile] [--verbose]
```

ExaAI LLM inference engine CLI

| Option | Meaning |
|---|---|
| `--config CONFIG` | Path to ExaAI YAML config (default: None) |
| `--model MODEL` | HuggingFace model id (overrides config) (default: None) |
| `--device DEVICE` | Device: auto \| cuda \| cpu \| mps (default: auto) |
| `--prompt PROMPT` | Single prompt string (default: None) |
| `--prompt-file FILE` | File with one prompt per line (default: None) |
| `--max-new-tokens MAX_NEW_TOKENS` |  |
| `--temperature TEMPERATURE` |  |
| `--top-p TOP_P` |  |
| `--top-k TOP_K` |  |
| `--no-sample` | Greedy decoding (overrides do_sample=true in config) (default: False) |
| `--kv-cache {static,turboquant,none}` |  |
| `--key-bits KEY_BITS` |  |
| `--value-bits VALUE_BITS` |  |
| `--residual-window RESIDUAL_WINDOW` |  |
| `--speculative` |  |
| `--draft-model DRAFT_MODEL` |  |
| `--num-draft-tokens NUM_DRAFT_TOKENS` |  |
| `--show-thinking` | Print <think> reasoning block (Param2 / thinking models) (default: False) |
| `--system-prompt SYSTEM_PROMPT` | System prompt injected for chat-template models (default: You are a helpful assistant.) |
| `--output-file FILE` | Write full raw output to file (one response per line) (default: None) |
| `--return-full` | Include the prompt in the output (default: False) |
| `--torch-compile` |  |
| `--verbose, -v` |  |

#### bhaskera-infer static

```
bhaskera-infer [-h] [--config CONFIG] [--model MODEL] [--device DEVICE] (--prompt PROMPT | --prompt-file FILE) [--max-new-tokens MAX_NEW_TOKENS] [--temperature TEMPERATURE] [--top-p TOP_P] [--top-k TOP_K] [--no-sample] [--kv-cache {static,turboquant,none}] [--key-bits KEY_BITS] [--value-bits VALUE_BITS] [--residual-window RESIDUAL_WINDOW] [--speculative] [--draft-model DRAFT_MODEL] [--num-draft-tokens NUM_DRAFT_TOKENS] [--show-thinking] [--system-prompt SYSTEM_PROMPT] [--output-file FILE] [--return-full] [--torch-compile] [--verbose]
```

| Option | Meaning |
|---|---|
| `--config CONFIG` | Path to ExaAI YAML config (default: None) |
| `--model MODEL` | HuggingFace model id (overrides config) (default: None) |
| `--device DEVICE` | Device: auto \| cuda \| cpu \| mps (default: auto) |
| `--prompt PROMPT` | Single prompt string (default: None) |
| `--prompt-file FILE` | File with one prompt per line (default: None) |
| `--max-new-tokens MAX_NEW_TOKENS` |  |
| `--temperature TEMPERATURE` |  |
| `--top-p TOP_P` |  |
| `--top-k TOP_K` |  |
| `--no-sample` | Greedy decoding (overrides do_sample=true in config) (default: False) |
| `--kv-cache {static,turboquant,none}` |  |
| `--key-bits KEY_BITS` |  |
| `--value-bits VALUE_BITS` |  |
| `--residual-window RESIDUAL_WINDOW` |  |
| `--speculative` |  |
| `--draft-model DRAFT_MODEL` |  |
| `--num-draft-tokens NUM_DRAFT_TOKENS` |  |
| `--show-thinking` | Print <think> reasoning block (Param2 / thinking models) (default: False) |
| `--system-prompt SYSTEM_PROMPT` | System prompt injected for chat-template models (default: You are a helpful assistant.) |
| `--output-file FILE` | Write full raw output to file (one response per line) (default: None) |
| `--return-full` | Include the prompt in the output (default: False) |
| `--torch-compile` |  |
| `--verbose, -v` |  |

#### bhaskera-infer turboquant

```
bhaskera-infer [-h] [--config CONFIG] [--model MODEL] [--device DEVICE] (--prompt PROMPT | --prompt-file FILE) [--max-new-tokens MAX_NEW_TOKENS] [--temperature TEMPERATURE] [--top-p TOP_P] [--top-k TOP_K] [--no-sample] [--kv-cache {static,turboquant,none}] [--key-bits KEY_BITS] [--value-bits VALUE_BITS] [--residual-window RESIDUAL_WINDOW] [--speculative] [--draft-model DRAFT_MODEL] [--num-draft-tokens NUM_DRAFT_TOKENS] [--show-thinking] [--system-prompt SYSTEM_PROMPT] [--output-file FILE] [--return-full] [--torch-compile] [--verbose]
```

| Option | Meaning |
|---|---|
| `--config CONFIG` | Path to ExaAI YAML config (default: None) |
| `--model MODEL` | HuggingFace model id (overrides config) (default: None) |
| `--device DEVICE` | Device: auto \| cuda \| cpu \| mps (default: auto) |
| `--prompt PROMPT` | Single prompt string (default: None) |
| `--prompt-file FILE` | File with one prompt per line (default: None) |
| `--max-new-tokens MAX_NEW_TOKENS` |  |
| `--temperature TEMPERATURE` |  |
| `--top-p TOP_P` |  |
| `--top-k TOP_K` |  |
| `--no-sample` | Greedy decoding (overrides do_sample=true in config) (default: False) |
| `--kv-cache {static,turboquant,none}` |  |
| `--key-bits KEY_BITS` |  |
| `--value-bits VALUE_BITS` |  |
| `--residual-window RESIDUAL_WINDOW` |  |
| `--speculative` |  |
| `--draft-model DRAFT_MODEL` |  |
| `--num-draft-tokens NUM_DRAFT_TOKENS` |  |
| `--show-thinking` | Print <think> reasoning block (Param2 / thinking models) (default: False) |
| `--system-prompt SYSTEM_PROMPT` | System prompt injected for chat-template models (default: You are a helpful assistant.) |
| `--output-file FILE` | Write full raw output to file (one response per line) (default: None) |
| `--return-full` | Include the prompt in the output (default: False) |
| `--torch-compile` |  |
| `--verbose, -v` |  |

#### bhaskera-infer none

```
bhaskera-infer [-h] [--config CONFIG] [--model MODEL] [--device DEVICE] (--prompt PROMPT | --prompt-file FILE) [--max-new-tokens MAX_NEW_TOKENS] [--temperature TEMPERATURE] [--top-p TOP_P] [--top-k TOP_K] [--no-sample] [--kv-cache {static,turboquant,none}] [--key-bits KEY_BITS] [--value-bits VALUE_BITS] [--residual-window RESIDUAL_WINDOW] [--speculative] [--draft-model DRAFT_MODEL] [--num-draft-tokens NUM_DRAFT_TOKENS] [--show-thinking] [--system-prompt SYSTEM_PROMPT] [--output-file FILE] [--return-full] [--torch-compile] [--verbose]
```

| Option | Meaning |
|---|---|
| `--config CONFIG` | Path to ExaAI YAML config (default: None) |
| `--model MODEL` | HuggingFace model id (overrides config) (default: None) |
| `--device DEVICE` | Device: auto \| cuda \| cpu \| mps (default: auto) |
| `--prompt PROMPT` | Single prompt string (default: None) |
| `--prompt-file FILE` | File with one prompt per line (default: None) |
| `--max-new-tokens MAX_NEW_TOKENS` |  |
| `--temperature TEMPERATURE` |  |
| `--top-p TOP_P` |  |
| `--top-k TOP_K` |  |
| `--no-sample` | Greedy decoding (overrides do_sample=true in config) (default: False) |
| `--kv-cache {static,turboquant,none}` |  |
| `--key-bits KEY_BITS` |  |
| `--value-bits VALUE_BITS` |  |
| `--residual-window RESIDUAL_WINDOW` |  |
| `--speculative` |  |
| `--draft-model DRAFT_MODEL` |  |
| `--num-draft-tokens NUM_DRAFT_TOKENS` |  |
| `--show-thinking` | Print <think> reasoning block (Param2 / thinking models) (default: False) |
| `--system-prompt SYSTEM_PROMPT` | System prompt injected for chat-template models (default: You are a helpful assistant.) |
| `--output-file FILE` | Write full raw output to file (one response per line) (default: None) |
| `--return-full` | Include the prompt in the output (default: False) |
| `--torch-compile` |  |
| `--verbose, -v` |  |

### python -m bhaskera.launcher.register

Keep a trained model under a name, with versions, aliases and notes (MLflow registry).

```
bhaskera-register [-h] {add,list,resolve,show} ...
```

Save trained models in the MLflow model registry.

#### python -m bhaskera.launcher.register add

```
bhaskera-register add [-h] [--store STORE] --run RUN --name NAME [--alias ALIAS] [--note NOTE]
```

| Option | Meaning |
|---|---|
| `--store STORE` | MLflow store (default ~/mlflow-runs) |
| `--run RUN` |  |
| `--name NAME` |  |
| `--alias ALIAS` | point this alias (for example champion) at the new version |
| `--note NOTE` | a hand-off note kept with the version: what it is for, the data, known limits |

#### python -m bhaskera.launcher.register list

```
bhaskera-register list [-h] [--store STORE]
```

| Option | Meaning |
|---|---|
| `--store STORE` | MLflow store (default ~/mlflow-runs) |

#### python -m bhaskera.launcher.register resolve

```
bhaskera-register resolve [-h] [--store STORE] ref
```

| Option | Meaning |
|---|---|
| `ref` | name, name:version or name@alias |
| `--store STORE` | MLflow store (default ~/mlflow-runs) |

#### python -m bhaskera.launcher.register show

```
bhaskera-register show [-h] [--store STORE] ref
```

| Option | Meaning |
|---|---|
| `ref` | name, name:version or name@alias |
| `--store STORE` |  |

### python -m bhaskera.launcher.export

Write a merged Hugging Face folder (adapter added in) or a full fine-tune's folder.

```
export.py [-h] {merge,adapter,full} ...
```

Export a trained model as a Hugging Face model folder.

#### python -m bhaskera.launcher.export merge

```
export.py merge [-h] [--run RUN] [--model MODEL] [--adapter ADAPTER] --out OUT [--store STORE] [--check]
```

| Option | Meaning |
|---|---|
| `--run RUN` | an MLflow run id or a registry name (name, name:3, name@champion) |
| `--model MODEL` | base model folder (with --adapter) |
| `--adapter ADAPTER` | adapter folder (with --model) |
| `--out OUT` |  |
| `--store STORE` | MLflow store (default: the usual one) |
| `--check` | afterwards compare answers of base + adapter and the merged folder (loads both: small models only) |

#### python -m bhaskera.launcher.export adapter

```
export.py adapter [-h] --checkpoint CHECKPOINT --config CONFIG --out OUT
```

| Option | Meaning |
|---|---|
| `--checkpoint CHECKPOINT` |  |
| `--config CONFIG` |  |
| `--out OUT` |  |

#### python -m bhaskera.launcher.export full

```
export.py full [-h] --checkpoint CHECKPOINT [--config CONFIG] [--model MODEL] --out OUT
```

| Option | Meaning |
|---|---|
| `--checkpoint CHECKPOINT` |  |
| `--config CONFIG` | the training yaml (names the base model) |
| `--model MODEL` | base model folder (instead of --config) |
| `--out OUT` |  |

### python -m bhaskera.launcher.recommend

Advice: method, parallelism, nodes and the recipe to start from.

```
recommend.py [-h] [--params PARAMS] [--active ACTIVE] [--moe] [--full] [--tokens TOKENS] [--hours HOURS] [--nodes NODES] [--gpu-mem GPU_MEM] [--gpus-per-node GPUS_PER_NODE] [--peak-tflops PEAK_TFLOPS] [--json] [--serve] [--context CONTEXT] [--users USERS] [--shared-prefix] [model]
```

Recommend a way to fine-tune a model on this cluster.

| Option | Meaning |
|---|---|
| `model` | a downloaded model folder, or a name such as Qwen/Qwen3-14B |
| `--params PARAMS` | parameters in billions (when the folder or name does not say) |
| `--active ACTIVE` | active parameters in billions for a mixture of experts |
| `--moe` | the model is a mixture of experts |
| `--full` | full fine-tuning instead of LoRA |
| `--tokens TOKENS` | training tokens (for a time estimate), e.g. 1.2e9 |
| `--hours HOURS` | the time you can wait: a node count is suggested |
| `--nodes NODES` | the node count you plan: a time is estimated |
| `--gpu-mem GPU_MEM` | memory of one GPU in GB (default: the cluster profile, else 80) |
| `--gpus-per-node GPUS_PER_NODE` |  |
| `--peak-tflops PEAK_TFLOPS` | bf16 peak of one GPU (default: the cluster profile) |
| `--json` |  |
| `--serve` | recommend how to serve the model (Ray Serve, vLLM or SGLang, GPUs and nodes) instead of how to train it |
| `--context CONTEXT` | --serve: the longest conversation in tokens |
| `--users USERS` | --serve: questions at the same time |
| `--shared-prefix` | --serve: many requests start with the same long text |

### python -m bhaskera.launcher.serve

A chat server for a trained model (Ray Serve, vLLM, SGLang or plain transformers).

```
bhaskera-serve [-h] [--run RUN] [--model MODEL] [--adapter ADAPTER] [--store STORE] [--port PORT] [--dtype DTYPE] [--4bit] [--max-new-tokens-cap CAP] [--trust-remote-code] [--engine {ray,vllm,sglang,auto,transformers}] [--replicas REPLICAS] [--tensor-parallel TP] [--nodes NODES] [--max-model-len MAX_LEN] [--context-len CONTEXT_LEN] [--users USERS] [--shared-prefix]
```

Chat with a fine-tuned model.

| Option | Meaning |
|---|---|
| `--run RUN` | MLflow run id of the training run (finds the base model and the adapter) |
| `--model MODEL` | base model folder |
| `--adapter ADAPTER` | adapter folder |
| `--store STORE` |  |
| `--port PORT` | default: 8000 + (Slurm job id mod 1000) |
| `--dtype DTYPE` |  |
| `--4bit` |  |
| `--max-new-tokens-cap CAP` |  |
| `--trust-remote-code` |  |
| `--engine {ray,vllm,sglang,auto,transformers}` | ray (default): Ray Serve, one copy of the model per GPU, several answers at once, every feature; vllm or sglang: batching and paged attention, text only, and the way to serve a model that needs several nodes; auto: pick one from the model and --context-len (see serve_pick.py); transformers: one plain copy, one answer at a time |
| `--replicas REPLICAS` | ray: copies of the model (default: one per GPU of the Ray cluster) |
| `--tensor-parallel TP` | vllm, sglang: GPUs a copy of the model is split over (default: all GPUs of a node for sglang, 1 for vllm) |
| `--nodes NODES` | nodes of the job (the model is split over them with vllm or sglang; ray spreads copies over them) |
| `--max-model-len MAX_LEN` | vllm, sglang: longest conversation in tokens (default: the model's) |
| `--context-len CONTEXT_LEN` | auto: the longest conversation you need, in tokens |
| `--users USERS` | auto: questions at the same time |
| `--shared-prefix` | auto: many requests start with the same long text |

#### python -m bhaskera.launcher.serve ray

```
bhaskera-serve [-h] [--run RUN] [--model MODEL] [--adapter ADAPTER] [--store STORE] [--port PORT] [--dtype DTYPE] [--4bit] [--max-new-tokens-cap CAP] [--trust-remote-code] [--engine {ray,vllm,sglang,auto,transformers}] [--replicas REPLICAS] [--tensor-parallel TP] [--nodes NODES] [--max-model-len MAX_LEN] [--context-len CONTEXT_LEN] [--users USERS] [--shared-prefix]
```

| Option | Meaning |
|---|---|
| `--run RUN` | MLflow run id of the training run (finds the base model and the adapter) |
| `--model MODEL` | base model folder |
| `--adapter ADAPTER` | adapter folder |
| `--store STORE` |  |
| `--port PORT` | default: 8000 + (Slurm job id mod 1000) |
| `--dtype DTYPE` |  |
| `--4bit` |  |
| `--max-new-tokens-cap CAP` |  |
| `--trust-remote-code` |  |
| `--engine {ray,vllm,sglang,auto,transformers}` | ray (default): Ray Serve, one copy of the model per GPU, several answers at once, every feature; vllm or sglang: batching and paged attention, text only, and the way to serve a model that needs several nodes; auto: pick one from the model and --context-len (see serve_pick.py); transformers: one plain copy, one answer at a time |
| `--replicas REPLICAS` | ray: copies of the model (default: one per GPU of the Ray cluster) |
| `--tensor-parallel TP` | vllm, sglang: GPUs a copy of the model is split over (default: all GPUs of a node for sglang, 1 for vllm) |
| `--nodes NODES` | nodes of the job (the model is split over them with vllm or sglang; ray spreads copies over them) |
| `--max-model-len MAX_LEN` | vllm, sglang: longest conversation in tokens (default: the model's) |
| `--context-len CONTEXT_LEN` | auto: the longest conversation you need, in tokens |
| `--users USERS` | auto: questions at the same time |
| `--shared-prefix` | auto: many requests start with the same long text |

#### python -m bhaskera.launcher.serve vllm

```
bhaskera-serve [-h] [--run RUN] [--model MODEL] [--adapter ADAPTER] [--store STORE] [--port PORT] [--dtype DTYPE] [--4bit] [--max-new-tokens-cap CAP] [--trust-remote-code] [--engine {ray,vllm,sglang,auto,transformers}] [--replicas REPLICAS] [--tensor-parallel TP] [--nodes NODES] [--max-model-len MAX_LEN] [--context-len CONTEXT_LEN] [--users USERS] [--shared-prefix]
```

| Option | Meaning |
|---|---|
| `--run RUN` | MLflow run id of the training run (finds the base model and the adapter) |
| `--model MODEL` | base model folder |
| `--adapter ADAPTER` | adapter folder |
| `--store STORE` |  |
| `--port PORT` | default: 8000 + (Slurm job id mod 1000) |
| `--dtype DTYPE` |  |
| `--4bit` |  |
| `--max-new-tokens-cap CAP` |  |
| `--trust-remote-code` |  |
| `--engine {ray,vllm,sglang,auto,transformers}` | ray (default): Ray Serve, one copy of the model per GPU, several answers at once, every feature; vllm or sglang: batching and paged attention, text only, and the way to serve a model that needs several nodes; auto: pick one from the model and --context-len (see serve_pick.py); transformers: one plain copy, one answer at a time |
| `--replicas REPLICAS` | ray: copies of the model (default: one per GPU of the Ray cluster) |
| `--tensor-parallel TP` | vllm, sglang: GPUs a copy of the model is split over (default: all GPUs of a node for sglang, 1 for vllm) |
| `--nodes NODES` | nodes of the job (the model is split over them with vllm or sglang; ray spreads copies over them) |
| `--max-model-len MAX_LEN` | vllm, sglang: longest conversation in tokens (default: the model's) |
| `--context-len CONTEXT_LEN` | auto: the longest conversation you need, in tokens |
| `--users USERS` | auto: questions at the same time |
| `--shared-prefix` | auto: many requests start with the same long text |

#### python -m bhaskera.launcher.serve sglang

```
bhaskera-serve [-h] [--run RUN] [--model MODEL] [--adapter ADAPTER] [--store STORE] [--port PORT] [--dtype DTYPE] [--4bit] [--max-new-tokens-cap CAP] [--trust-remote-code] [--engine {ray,vllm,sglang,auto,transformers}] [--replicas REPLICAS] [--tensor-parallel TP] [--nodes NODES] [--max-model-len MAX_LEN] [--context-len CONTEXT_LEN] [--users USERS] [--shared-prefix]
```

| Option | Meaning |
|---|---|
| `--run RUN` | MLflow run id of the training run (finds the base model and the adapter) |
| `--model MODEL` | base model folder |
| `--adapter ADAPTER` | adapter folder |
| `--store STORE` |  |
| `--port PORT` | default: 8000 + (Slurm job id mod 1000) |
| `--dtype DTYPE` |  |
| `--4bit` |  |
| `--max-new-tokens-cap CAP` |  |
| `--trust-remote-code` |  |
| `--engine {ray,vllm,sglang,auto,transformers}` | ray (default): Ray Serve, one copy of the model per GPU, several answers at once, every feature; vllm or sglang: batching and paged attention, text only, and the way to serve a model that needs several nodes; auto: pick one from the model and --context-len (see serve_pick.py); transformers: one plain copy, one answer at a time |
| `--replicas REPLICAS` | ray: copies of the model (default: one per GPU of the Ray cluster) |
| `--tensor-parallel TP` | vllm, sglang: GPUs a copy of the model is split over (default: all GPUs of a node for sglang, 1 for vllm) |
| `--nodes NODES` | nodes of the job (the model is split over them with vllm or sglang; ray spreads copies over them) |
| `--max-model-len MAX_LEN` | vllm, sglang: longest conversation in tokens (default: the model's) |
| `--context-len CONTEXT_LEN` | auto: the longest conversation you need, in tokens |
| `--users USERS` | auto: questions at the same time |
| `--shared-prefix` | auto: many requests start with the same long text |

#### python -m bhaskera.launcher.serve auto

```
bhaskera-serve [-h] [--run RUN] [--model MODEL] [--adapter ADAPTER] [--store STORE] [--port PORT] [--dtype DTYPE] [--4bit] [--max-new-tokens-cap CAP] [--trust-remote-code] [--engine {ray,vllm,sglang,auto,transformers}] [--replicas REPLICAS] [--tensor-parallel TP] [--nodes NODES] [--max-model-len MAX_LEN] [--context-len CONTEXT_LEN] [--users USERS] [--shared-prefix]
```

| Option | Meaning |
|---|---|
| `--run RUN` | MLflow run id of the training run (finds the base model and the adapter) |
| `--model MODEL` | base model folder |
| `--adapter ADAPTER` | adapter folder |
| `--store STORE` |  |
| `--port PORT` | default: 8000 + (Slurm job id mod 1000) |
| `--dtype DTYPE` |  |
| `--4bit` |  |
| `--max-new-tokens-cap CAP` |  |
| `--trust-remote-code` |  |
| `--engine {ray,vllm,sglang,auto,transformers}` | ray (default): Ray Serve, one copy of the model per GPU, several answers at once, every feature; vllm or sglang: batching and paged attention, text only, and the way to serve a model that needs several nodes; auto: pick one from the model and --context-len (see serve_pick.py); transformers: one plain copy, one answer at a time |
| `--replicas REPLICAS` | ray: copies of the model (default: one per GPU of the Ray cluster) |
| `--tensor-parallel TP` | vllm, sglang: GPUs a copy of the model is split over (default: all GPUs of a node for sglang, 1 for vllm) |
| `--nodes NODES` | nodes of the job (the model is split over them with vllm or sglang; ray spreads copies over them) |
| `--max-model-len MAX_LEN` | vllm, sglang: longest conversation in tokens (default: the model's) |
| `--context-len CONTEXT_LEN` | auto: the longest conversation you need, in tokens |
| `--users USERS` | auto: questions at the same time |
| `--shared-prefix` | auto: many requests start with the same long text |

#### python -m bhaskera.launcher.serve transformers

```
bhaskera-serve [-h] [--run RUN] [--model MODEL] [--adapter ADAPTER] [--store STORE] [--port PORT] [--dtype DTYPE] [--4bit] [--max-new-tokens-cap CAP] [--trust-remote-code] [--engine {ray,vllm,sglang,auto,transformers}] [--replicas REPLICAS] [--tensor-parallel TP] [--nodes NODES] [--max-model-len MAX_LEN] [--context-len CONTEXT_LEN] [--users USERS] [--shared-prefix]
```

| Option | Meaning |
|---|---|
| `--run RUN` | MLflow run id of the training run (finds the base model and the adapter) |
| `--model MODEL` | base model folder |
| `--adapter ADAPTER` | adapter folder |
| `--store STORE` |  |
| `--port PORT` | default: 8000 + (Slurm job id mod 1000) |
| `--dtype DTYPE` |  |
| `--4bit` |  |
| `--max-new-tokens-cap CAP` |  |
| `--trust-remote-code` |  |
| `--engine {ray,vllm,sglang,auto,transformers}` | ray (default): Ray Serve, one copy of the model per GPU, several answers at once, every feature; vllm or sglang: batching and paged attention, text only, and the way to serve a model that needs several nodes; auto: pick one from the model and --context-len (see serve_pick.py); transformers: one plain copy, one answer at a time |
| `--replicas REPLICAS` | ray: copies of the model (default: one per GPU of the Ray cluster) |
| `--tensor-parallel TP` | vllm, sglang: GPUs a copy of the model is split over (default: all GPUs of a node for sglang, 1 for vllm) |
| `--nodes NODES` | nodes of the job (the model is split over them with vllm or sglang; ray spreads copies over them) |
| `--max-model-len MAX_LEN` | vllm, sglang: longest conversation in tokens (default: the model's) |
| `--context-len CONTEXT_LEN` | auto: the longest conversation you need, in tokens |
| `--users USERS` | auto: questions at the same time |
| `--shared-prefix` | auto: many requests start with the same long text |

### python -m bhaskera.launcher.serve_pick

Which serving engine and layout fit a model, a context length and a number of users.

```
serve_pick.py [-h] [--params PARAMS] [--moe] [--multimodal] [--context CONTEXT] [--users USERS] [--shared-prefix] [--gpus-per-node GPUS_PER_NODE] [--gpu-mem GPU_MEM] [--json] [model]
```

Recommend a serving engine (Ray Serve, vLLM, SGLang) for a model and a conversation length.

| Option | Meaning |
|---|---|
| `model` | a model folder or name |
| `--params PARAMS` |  |
| `--moe` |  |
| `--multimodal` |  |
| `--context CONTEXT` | the longest conversation in tokens (default 4096) |
| `--users USERS` | questions at the same time |
| `--shared-prefix` | many requests start with the same long text |
| `--gpus-per-node GPUS_PER_NODE` |  |
| `--gpu-mem GPU_MEM` |  |
| `--json` |  |

### python -m bhaskera.launcher.judge

A stronger model judges the tuned model's answers (pairwise or rubric).

```
judge.py [-h] {run} ...
```

Model-as-judge evaluation.

#### python -m bhaskera.launcher.judge run

```
judge.py run [-h] --prompts PROMPTS [--url URL] [--tuned-url TUNED_URL] [--base-url BASE_URL] [--answers ANSWERS] --judge-url JUDGE_URL [--judge-model JUDGE_MODEL] [--judge-key JUDGE_KEY] [--rubric] [--limit LIMIT] [--max-tokens MAX_TOKENS] [--out OUT] [--mlflow-run MLFLOW_RUN]
```

| Option | Meaning |
|---|---|
| `--prompts PROMPTS` |  |
| `--url URL` | ExaAI chat server of the tuned model (the base answer is the same server, adapter off) |
| `--tuned-url TUNED_URL` |  |
| `--base-url BASE_URL` |  |
| `--answers ANSWERS` | a file with prompt, base and tuned fields instead of servers |
| `--judge-url JUDGE_URL` |  |
| `--judge-model JUDGE_MODEL` |  |
| `--judge-key JUDGE_KEY` | API key for the judge endpoint, if it needs one |
| `--rubric` | score each answer 1-10 instead of comparing |
| `--limit LIMIT` | judge only the first N questions |
| `--max-tokens MAX_TOKENS` | length of the answers asked for |
| `--out OUT` |  |
| `--mlflow-run MLFLOW_RUN` | log the result with this training run |

### python -m bhaskera.launcher.codetests

Code tasks run in a sandbox to score a code model.

```
codetests.py [-h] {run} ...
```

Code tests: base against tuned model.

#### python -m bhaskera.launcher.codetests run

```
codetests.py run [-h] --tasks TASKS [--url URL] [--tuned-url TUNED_URL] [--base-url BASE_URL] [--answers ANSWERS] [--allow-run-code] [--timeout TIMEOUT] [--memory-mb MEMORY_MB] [--limit LIMIT] [--max-tokens MAX_TOKENS] [--out OUT] [--mlflow-run MLFLOW_RUN]
```

| Option | Meaning |
|---|---|
| `--tasks TASKS` |  |
| `--url URL` |  |
| `--tuned-url TUNED_URL` |  |
| `--base-url BASE_URL` |  |
| `--answers ANSWERS` | a file with id, base and tuned fields instead of servers |
| `--allow-run-code` | confirm that code written by a model may be run here |
| `--timeout TIMEOUT` | seconds per program |
| `--memory-mb MEMORY_MB` |  |
| `--limit LIMIT` |  |
| `--max-tokens MAX_TOKENS` |  |
| `--out OUT` |  |
| `--mlflow-run MLFLOW_RUN` |  |

### python -m bhaskera.launcher.resume

Continue a stopped run from its last (or an earlier) checkpoint.

```
bhaskera-resume [-h] {show,plan} ...
```

Continue a run that stopped half way.

#### python -m bhaskera.launcher.resume show

```
bhaskera-resume show [-h] --run RUN [--store STORE]
```

| Option | Meaning |
|---|---|
| `--run RUN` | MLflow run id |
| `--store STORE` |  |

#### python -m bhaskera.launcher.resume plan

```
bhaskera-resume plan [-h] --run RUN [--store STORE] [--step STEP] [--nodes NODES] [--hours HOURS] [--submit-dir SUBMIT_DIR]
```

| Option | Meaning |
|---|---|
| `--run RUN` | MLflow run id |
| `--store STORE` |  |
| `--step STEP` | resume from this checkpoint instead of the latest |
| `--nodes NODES` |  |
| `--hours HOURS` |  |
| `--submit-dir SUBMIT_DIR` | the folder the job will be submitted from (submit.sh passes its own) |

### python -m bhaskera.launcher.autorestart

Automatic restart after a node fault (used inside the job).

```
autorestart.py [-h] {decide,resubmit} ...
```

Decide whether a failed job is restarted by itself.

#### python -m bhaskera.launcher.autorestart decide

```
autorestart.py decide [-h] --log LOG [--config CONFIG] [--job JOB] [--restarts RESTARTS] [--max-restarts MAX_RESTARTS] [--map MAP] [--submit-dir SUBMIT_DIR]
```

| Option | Meaning |
|---|---|
| `--log LOG` |  |
| `--config CONFIG` |  |
| `--job JOB` |  |
| `--restarts RESTARTS` |  |
| `--max-restarts MAX_RESTARTS` |  |
| `--map MAP` | JSON file {infiniband address: node}, written by the node check |
| `--submit-dir SUBMIT_DIR` |  |

#### python -m bhaskera.launcher.autorestart resubmit

```
autorestart.py resubmit [-h] --job JOB [--exclude EXCLUDE] [--restarts RESTARTS]
```

| Option | Meaning |
|---|---|
| `--job JOB` |  |
| `--exclude EXCLUDE` |  |
| `--restarts RESTARTS` |  |

### python -m bhaskera.launcher.nodecheck

Test every node of a job before training starts.

```
bhaskera-nodecheck [-h] [--gpus GPUS] [--nodes NODES] [--save-map SAVE_MAP] [{check,summarize}]
```

| Option | Meaning |
|---|---|
| `--gpus GPUS` |  |
| `--nodes NODES` | summarize: number of nodes that should have answered |
| `--save-map SAVE_MAP` | summarize: write {infiniband address: host} to this file |

#### python -m bhaskera.launcher.nodecheck check

```
bhaskera-nodecheck [-h] [--gpus GPUS] [--nodes NODES] [--save-map SAVE_MAP] [{check,summarize}]
```

| Option | Meaning |
|---|---|
| `--gpus GPUS` |  |
| `--nodes NODES` | summarize: number of nodes that should have answered |
| `--save-map SAVE_MAP` | summarize: write {infiniband address: host} to this file |

#### python -m bhaskera.launcher.nodecheck summarize

```
bhaskera-nodecheck [-h] [--gpus GPUS] [--nodes NODES] [--save-map SAVE_MAP] [{check,summarize}]
```

| Option | Meaning |
|---|---|
| `--gpus GPUS` |  |
| `--nodes NODES` | summarize: number of nodes that should have answered |
| `--save-map SAVE_MAP` | summarize: write {infiniband address: host} to this file |

### python -m bhaskera.launcher.fetch

Download Hugging Face models and datasets named in a recipe (login node).

### python -m bhaskera.downloads

Download models and datasets, and keep dataset versions.

```
python -m bhaskera.downloads [-h] {run,online,preview,get} ...
```

Download a model or dataset from Hugging Face (also used by the dashboard).

#### python -m bhaskera.downloads run

```
python -m bhaskera.downloads run [-h] --kind {model,dataset} --repo REPO [--revision REVISION] --target TARGET
```

| Option | Meaning |
|---|---|
| `--kind {model,dataset}` |  |
| `--repo REPO` |  |
| `--revision REVISION` |  |
| `--target TARGET` |  |

#### python -m bhaskera.downloads online

```
python -m bhaskera.downloads online [-h]
```

#### python -m bhaskera.downloads preview

```
python -m bhaskera.downloads preview [-h] --kind {model,dataset} --repo REPO [--revision REVISION]
```

| Option | Meaning |
|---|---|
| `--kind {model,dataset}` |  |
| `--repo REPO` |  |
| `--revision REVISION` |  |

#### python -m bhaskera.downloads get

```
python -m bhaskera.downloads get [-h] --kind {model,dataset} --repo REPO [--revision REVISION] --target TARGET
```

| Option | Meaning |
|---|---|
| `--kind {model,dataset}` |  |
| `--repo REPO` |  |
| `--revision REVISION` |  |
| `--target TARGET` |  |


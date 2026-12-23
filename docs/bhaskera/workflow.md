---
icon: material/play-circle
---

# Tutorial: Qwen3-14B end to end

!!! tip "In plain words"
    The whole job, from raw data to a model you can chat with, typed as commands. To do the same by clicking, see [New to AI? Start here](beginner.md). Unknown word? See [Words explained](glossary.md).

This tutorial takes Qwen3-14B from raw data to a registered, served LoRA adapter with the `qwen3-14b-qlora-ddp.yaml` recipe. Other recipes work the same way ([Recipes](recipes.md)).

```mermaid
flowchart LR
    A[1 Model] --> B[2 Data] --> C[3 Tokenise] --> D[4 Recipe] --> E[5 Test run]
    E --> F[6 Full run] --> G[7 Watch]
    F --> H[8 Chat] & I[9 Own questions] & J[10 Benchmark]
    J --> K[11 Register] --> L[12 Export / serve]
```

| Placeholder | Meaning |
|---|---|
| `<project>/<username>` | Your `/scratch` folder |
| `<id>` | Slurm job id printed by `submit.sh` |
| `<run id>` | MLflow run id printed in the training log |

Each step below has its own command block. Use the copy button at the top right of a block, and run the blocks in order in the same terminal.

## 0. Set up

On a login node with internet:

```bash
module load bhaskera/1.0.0
export W=/scratch/<project>/<username>
mkdir -p $W/bhaskera-runs $W/models $W/data
cp -r $BHASKERA_KIT/. $W/bhaskera-runs/
cd $W/bhaskera-runs
```

If you open a new terminal later, run `module load bhaskera/1.0.0`, `export W=...` and `cd $W/bhaskera-runs` again.

## 1. Model

```bash
python -m bhaskera.downloads get --kind model --repo Qwen/Qwen3-14B --target $W/models/Qwen3-14B
```

Compute nodes have no internet, so download on a login node. Gated models (Llama, Mistral): accept the licence on Hugging Face and sign in first ([Downloads and versions](downloads.md)).

## 2. Data

Put your data in `$W/data/raw.jsonl`, one ChatML conversation per line:

```json
{"messages": [{"role": "user", "content": "What is HPC?"}, {"role": "assistant", "content": "High-performance computing is ..."}]}
```

Check it:

```bash
bhaskera-data inspect $W/data/raw.jsonl --format chatml --seq-len 4096
```

Clean it (masks personal data, drops over-long examples):

```bash
bhaskera-data clean $W/data/raw.jsonl $W/data/clean.jsonl --format chatml --mask-pii --max-tokens 4096 --tokenizer $W/models/Qwen3-14B
```

Split off a validation set:

```bash
bhaskera-data split $W/data/clean.jsonl --val-fraction 0.02 --train-out $W/data/train.jsonl --val-out $W/data/val.jsonl
```

Other formats: [Prepare data](data.md).

## 3. Tokenise

```bash
sed -i "s#/scratch/<project>/<username>#$W#g" recipes/tokenize-chatml.yaml
./submit.sh tokenize recipes/tokenize-chatml.yaml
```

The job runs on one CPU node (`debug` partition, 48 CPUs, 1 hour). When it ends, get the two cache paths. Replace `<id>` with the job id:

```bash
grep -a tokenized_path logs/bhaskera-tokenize_<id>.out
```

```text
║   tokenized_path: "/scratch/<project>/<username>/cache/local_train_d9cc22aaa7a4fdb4"
║   val_tokenized_path: "/scratch/<project>/<username>/cache/local_val_eb6d6d3703815f3c"
```

## 4. Recipe

Copy the shipped recipe and point it at your folders:

```bash
cp recipes/qwen3-14b-qlora-ddp.yaml recipes/my-run.yaml
sed -i "s#/scratch/<project>/<username>#$W#g; s#run_name: qwen3-14b-qlora-ddp#run_name: my-run#; s#checkpoints/qwen3-14b-qlora-ddp#checkpoints/my-run#" recipes/my-run.yaml
```

Open it and paste the two cache paths from step 3:

```bash
nano recipes/my-run.yaml
```

```yaml
model:
  name: /scratch/<project>/<username>/models/Qwen3-14B
data:
  tokenized_path: /scratch/<project>/<username>/cache/local_train_d9cc22aaa7a4fdb4
  val_tokenized_path: /scratch/<project>/<username>/cache/local_val_eb6d6d3703815f3c
```

## 5. Test run

Check the recipe without submitting:

```bash
DRY_RUN=1 ./submit.sh recipes/my-run.yaml 8 1
```

```text
[PASS] model weights              8 safetensors file(s) in .../Qwen3-14B
[PASS] tokenizer                  Qwen2TokenizerFast, vocab 151669
[PASS] flash-attn                 2.8.3 imports against this torch
[PASS] tokenized_path             1 parquet file(s), seq_len/model match
[INFO] weights                    9.9 GB in 4-bit NF4 (QLoRA)
[PASS] est. per-GPU @ 16 GPUs     17.6 GiB of 80.0 GiB
RESULT: OK
```

Submit 10 steps on 8 nodes for 1 hour:

```bash
./submit.sh recipes/my-run.yaml 8 1
```

What the job does:

```mermaid
flowchart LR
    A[Start Ray<br/>over ib0] --> B[Node check] -->|ok| C[One worker<br/>per GPU] --> D[Checkpoint<br/>every 500 steps]
    B -->|faulty node| X[Stop, remember node]
    C -->|node fault| R[Requeue away<br/>from node, max 2]
```

| Variable | Effect |
|---|---|
| `BHASKERA_NODECHECK=0` | Skip the node check |
| `BHASKERA_AUTO_RESTART=0` | No automatic requeue |

The first step appears after about 5 minutes for 14B (10–20 minutes for 70B–235B). Expected end of `logs/my-run_<id>.out`:

```text
[epoch 0][step 10] loss=1.0350 lr=2.01e-05 grad_norm=0.2650 tok/s=27620 MFU=35.7% HFU=53.0% pad=0% step_s=4.81 MFU_step=35.2% mem=16.0/16.3GiB
[epoch 0][step 10] eval_loss=1.5705 eval_acc=0.6557
=== training exit code: 0 ===
```

Get the run id, used by every later step:

```bash
grep -a "MLflow run id" logs/my-run_<id>.out
```

Fields: [Monitor a run](monitoring.md).

## 6. Full run

Set `training.max_steps` in the recipe:

```text
max_steps = training tokens / (tok/s × step_s)
example: 1,240,000,000 / (27,620 × 4.81) ≈ 9,300
```

```bash
nano recipes/my-run.yaml
```

Submit on 8 nodes for 20 hours. Pick hours with [Choosing nodes and hours](recipes.md#choosing-nodes-and-hours).

```bash
./submit.sh recipes/my-run.yaml 8 20
```

Only if the job stopped before the end:

```bash
./submit.sh resume --run <run id>
```

!!! note
    Chat, benchmark-by-run and register need the stored adapter (`logging.mlflow_log_adapter: true`, set in all shipped recipes). Full fine-tuning stores no adapter.

## 7. Watch

```bash
bhaskera-dashboard ray --info
```

Run the printed `ssh` command on your laptop, then open <http://localhost:8265>.

| Tool | Shows | Needs |
|---|---|---|
| MLflow | Loss and eval curves, throughput, energy, registry | nothing |
| Ray Dashboard | Live nodes, workers, logs | a running job |
| GPU charts (Grafana) | GPU, CPU, memory per node over time | Prometheus and Grafana installed |

MLflow only: `bhaskera-dashboard start`, then `bhaskera-dashboard tunnel`.

## 8. Chat

Start a server for the run:

```bash
./submit.sh serve --run <run id>
```

Loading takes 5–8 minutes for 14B. Find the node and port:

```bash
grep -a "serving on" logs/bhaskera-serve_<id>.out
```

Open a tunnel with the printed node and port:

```bash
ssh -N -L <port>:localhost:<port> <node> &
```

Ask a question:

```bash
curl -s localhost:<port>/v1/chat/completions -H 'Content-Type: application/json' \
     -d '{"messages": [{"role": "user", "content": "What is HPC?"}], "max_tokens": 200}'
```

Add `"use_adapter": false` to the request for the base model's answer. The server stops after 2 hours (`SERVE_HOURS`) or when you cancel it:

```bash
scancel <id>
```

## 9. Own questions

Put one `{"question": "...", "answer": "..."}` per line in `$W/data/my_questions.jsonl`, then:

```bash
python -m bhaskera.launcher.evaluate init-task --name my_test --data $W/data/my_questions.jsonl
./submit.sh eval --run <run id> --tasks my_test --save-samples --out my_test.json
```

When the job ends:

```bash
python -m bhaskera.launcher.evaluate review my_test_samples
```

`review` sorts every example into **fixed**, **broken**, **still wrong** and **still right**.

## 10. Benchmark

Fetch the tasks on the login node, then run them against the base model and your run:

```bash
python -m bhaskera.launcher.evaluate prepare --tasks arc_easy,hellaswag
./submit.sh eval --run <run id> --tasks arc_easy,hellaswag --limit 200 --out bench.json
```

When the job ends:

```bash
python -m bhaskera.launcher.evaluate show bench.json
```

A change counts as better or worse only when it exceeds twice the standard error. Use the same tasks and `--limit` for every model you compare.

## 11. Register

```bash
python -m bhaskera.launcher.register add --run <run id> --name my-assistant --alias champion --note "first full run"
```

Registered names replace run ids everywhere: `my-assistant`, `my-assistant:2`, `my-assistant@champion` ([Model registry](registry.md)).

## 12. Export and serve

Merge the adapter into a standard Hugging Face folder:

```bash
./submit.sh tool export merge --run my-assistant@champion --out exports/my-assistant
```

Serve it with vLLM for many users at once:

```bash
./submit.sh serve --run my-assistant@champion --engine vllm
```

More: [Evaluate, export and serve](export-and-serve.md).

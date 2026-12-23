---
icon: material/rocket-launch
---

# Quickstart

!!! tip "In plain words"
    The short route for people who are comfortable with a terminal. If this is your first time with AI, follow [New to AI? Start here](beginner.md) instead. Unknown word? See [Words explained](glossary.md).

Pick the case that matches you:

| Case | You have | Go to |
|---|---|---|
| 1 | No model, no data | [Use shared or public files](#case-1-no-model-and-no-data) |
| 2 | Your own model and data | [Bring your own](#case-2-your-own-model-and-data) |
| 3 | A model to measure, no training | [Benchmark only](#case-3-benchmark-a-model) |

## Terms

| Term | Meaning |
|---|---|
| Model | A Hugging Face folder: `config.json`, tokenizer, `.safetensors` weights |
| LoRA / adapter | Train a small add-on; the base model stays frozen. **QLoRA** does this on a 4-bit model |
| Full fine-tuning | Train every weight; needs much more memory |
| Tokenise | Convert text to token ids once per dataset and model; the result is a *cache* |
| Recipe | YAML file naming the model, data and settings |
| Step / epoch | One batch / one pass over all data |
| Checkpoint | Saved state used by `resume` |
| Node | One machine (2 GPUs on PARAM Rudra) |

## Set up

Log in:

```bash
ssh -p 4422 <user>@paramrudra.cdacb.in
```

Load ExaAI:

```bash
module load bhaskera/1.0.0
```

Create your run folder:

```bash
mkdir -p /scratch/<project>/<username>/bhaskera-runs
```

Copy the job scripts and recipes into it:

```bash
cp -r $BHASKERA_KIT/. /scratch/<project>/<username>/bhaskera-runs/
```

Go to it:

```bash
cd /scratch/<project>/<username>/bhaskera-runs
```

Run every command below from this **run folder**. Jobs are charged to your Slurm account (your login name if it is an account, otherwise your default). Set `SLURM_ACCOUNT=<account>` to choose another.

!!! tip "Shared models and data on PARAM Rudra"
    | Path | Contents |
    |---|---|
    | `/home/apps/bhaskera/models/text` | Qwen3-14B, Qwen3-30B-A3B, Qwen2.5-72B-Instruct, Param2-17B-A2.4B-Thinking, sarvam-30b, sarvam-105b |
    | `/home/apps/bhaskera/models/multimodal` | Qwen3-VL-2B, Qwen3-VL-8B, Qwen2.5-Omni-3B |
    | `/home/apps/bhaskera/data/text` | `nemotron-chat_<model>_seq4096_{train,val}` (Qwen3-14B, Param-1-2.9B, Param2-17B); `aya-indic_<model>_seq<len>_{train,val}` (Sarvam, nine Indian languages) |
    | `/home/apps/bhaskera/data/multimodal` | Multimodal data and picture, video and audio samples |

## Case 1: no model and no data

=== "A: shared files (no download)"

    ```bash
    cp recipes/qwen3-14b-qlora-ddp.yaml recipes/my-first-run.yaml
    ```

    Edit these lines:

    ```yaml
    model:
      name: /home/apps/bhaskera/models/text/Qwen3-14B
    data:
      tokenized_path: /home/apps/bhaskera/data/text/nemotron-chat_qwen3-14b_seq4096_train
      val_tokenized_path: /home/apps/bhaskera/data/text/nemotron-chat_qwen3-14b_seq4096_val
    checkpoint:
      save_dir: /scratch/<project>/<username>/bhaskera-runs/checkpoints/my-first-run
    logging:
      run_name: my-first-run
    ```

    Check the recipe without submitting:

    ```bash
    DRY_RUN=1 ./submit.sh recipes/my-first-run.yaml 1 1
    ```

    Submit (recipe, nodes, hours):

    ```bash
    ./submit.sh recipes/my-first-run.yaml 1 1
    ```

    Follow the log. Replace `<id>` with the job id:

    ```bash
    tail -f logs/my-first-run_<id>.out | grep --line-buffered -E '\[step|eval|exit code'
    ```

=== "B: public model and dataset by name"

    1. Tokenise. The recipe names `Qwen/Qwen3-0.6B` and `hf://tatsu-lab/alpaca`; both are downloaded for you.

        ```bash
        cp recipes/tokenize-hf-dataset.yaml recipes/alpaca-tokenize.yaml
        ```

        Set `cache_dir`:

        ```bash
        nano recipes/alpaca-tokenize.yaml
        ```

        Submit:

        ```bash
        ./submit.sh tokenize recipes/alpaca-tokenize.yaml
        ```

        When it ends, get the cache path:

        ```bash
        grep -a tokenized_path logs/bhaskera-tokenize_<id>.out
        ```

    2. Make the training recipe:

        ```bash
        cp recipes/qwen3-14b-qlora-ddp.yaml recipes/alpaca-small.yaml
        ```

        ```yaml
        model:
          name: Qwen/Qwen3-0.6B
        data:
          seq_len: 512
          tokenized_path: /scratch/<project>/<username>/cache/local_train_<hash>
          # remove val_tokenized_path: Alpaca has no validation split
        training:
          eval_steps: 0
        checkpoint:
          save_dir: /scratch/<project>/<username>/bhaskera-runs/checkpoints/alpaca-small
        logging:
          run_name: alpaca-small
        ```

    3. Check the recipe:

        ```bash
        DRY_RUN=1 ./submit.sh recipes/alpaca-small.yaml 1 1
        ```

        Submit:

        ```bash
        ./submit.sh recipes/alpaca-small.yaml 1 1
        ```

    !!! note
        Downloads need a login node with internet. From any other login node, ExaAI runs the download on one that has it.

A successful run prints one `[step N] loss=...` line per step and ends with `=== training exit code: 0 ===`. See [Monitor a run](monitoring.md).

## Case 2: your own model and data

### Model

Put the Hugging Face folder on `/scratch` and set `model.name` to it. Models that ship their own code (for example BharatGen Param) need `trust_remote_code: true`. Compute nodes have no internet, so the folder must be complete.

### Raw data

| `data.format` | Each row |
|---|---|
| `chatml` | `{"messages": [{"role": "user", "content": "..."}, {"role": "assistant", "content": "..."}]}` |
| `alpaca` | `{"instruction": "...", "input": "", "output": "..."}` |
| `sharegpt` | `{"conversations": [{"from": "human", "value": "..."}, {"from": "gpt", "value": "..."}]}` |
| `prompt_completion` | `{"prompt": "...", "completion": "..."}` |

All formats and file types: [Prepare data](data.md).

Check the file (optional):

```bash
python -m bhaskera.launcher.data_tools inspect my.jsonl --format chatml --seq-len 4096
```

Copy the tokenise recipe:

```bash
cp recipes/tokenize-chatml.yaml recipes/my-tokenize.yaml
```

Set `model.name`, `format`, `train_path`, `val_path`, `seq_len` and `cache_dir`:

```bash
nano recipes/my-tokenize.yaml
```

Submit:

```bash
./submit.sh tokenize recipes/my-tokenize.yaml
```

!!! warning
    A cache matches one tokenizer and one `seq_len`. Tokenise again for a different model family.

### Already-tokenised data

Point `data.tokenized_path` at a folder of Parquet files with `input_ids`, `labels` (-100 = ignore) and `attention_mask`. Rename other columns with `data.column_map`. Add `metadata.json` (`{"model_name": "...", "seq_len": 4096}`) so the checks and the dashboard can use it.

### Train

Copy a recipe:

```bash
cp recipes/qwen3-14b-qlora-ddp.yaml recipes/my-run.yaml
```

Set the model, data paths, `save_dir`, `run_name` and `max_steps`:

```bash
nano recipes/my-run.yaml
```

Check the recipe:

```bash
DRY_RUN=1 ./submit.sh recipes/my-run.yaml 8 12
```

Submit on 8 nodes for 12 hours:

```bash
./submit.sh recipes/my-run.yaml 8 12
```

Shipped recipes use `max_steps: 10`. Set it from your data size for a real run ([Recipes](recipes.md)).

## Case 3: benchmark a model

Fetch the tasks on a login node with internet:

```bash
python -m bhaskera.launcher.evaluate prepare --tasks arc_easy,hellaswag
```

Run them:

```bash
./submit.sh eval --model /home/apps/bhaskera/models/text/Qwen3-14B \
    --tasks arc_easy,hellaswag --limit 200 --out qwen3-14b.json
```

When the job ends, show the scores:

```bash
python -m bhaskera.launcher.evaluate show qwen3-14b.json
```

| Option | Effect |
|---|---|
| `--limit N` | N questions per test (quick look) |
| `--run <id>` or a registered name | Compare a trained model with its base |
| `--save-samples` | Keep answers for `evaluate review` |
| `--mlflow` | Also log to MLflow |

Your own questions: `python -m bhaskera.launcher.evaluate init-task --name my_test --data my.jsonl`, then `--tasks my_test`.

## If something fails

| Symptom | Action |
|---|---|
| `RESULT: FAIL` in the dry run | Fix what the `[FAIL]` line names |
| Job stays queued | `squeue -u $USER`; the partition is busy or at its limit |
| `not enough space` | Use a larger disk or keep fewer checkpoints |
| Download cannot reach the internet | [Troubleshooting](troubleshooting.md#landing-on-a-login-node-without-internet) |
| Run stopped | `./submit.sh resume --run <id>` |

---
icon: material/package-variant
---

# Evaluate, export and serve

After training, you can evaluate the model, export it as one complete model folder, or serve it to people and programs.

```mermaid
flowchart LR
    R[Trained run] --> B[Benchmark<br/>eval]
    R --> J[Judge<br/>judge]
    R --> X[Export<br/>merged folder]
    R --> S[Serve<br/>Ray · vLLM]
    X --> S
```

## Recommend a setup

```bash
./submit.sh recommend /scratch/<project>/<username>/models/Qwen3-14B
./submit.sh recommend Qwen/Qwen3-235B-A22B-Instruct-2507 --tokens 1.2e9 --hours 12
./submit.sh recommend <model folder> --full
./submit.sh recommend <model folder> --serve --context 100000
```

Reads the model size (or `--params`, `--moe`, `--active`) and GPU memory from the cluster profile, and suggests method, parallelism, nodes and a shipped recipe. Submits nothing.

| Model | Suggestion |
|---|---|
| Dense, 4-bit weights fit one GPU | QLoRA + DDP |
| MoE, fits one GPU in bf16 | LoRA + DDP |
| MoE, fits one GPU in 4-bit | QLoRA + DDP |
| Larger | Pipeline |
| `--full` | FSDP |

With `--tokens` and `--nodes` or `--hours` it also estimates time (needs `peak_tflops` in the cluster profile). Confirm with `DRY_RUN=1`.

## Benchmark

```bash
python -m bhaskera.launcher.evaluate prepare --tasks arc_easy,hellaswag        # once, login node with internet
./submit.sh eval --run <run id or name> --tasks arc_easy,hellaswag --limit 200 --out bench.json
./submit.sh eval --model <model folder> --tasks arc_easy --out base.json       # a model without training
python -m bhaskera.launcher.evaluate show bench.json
```

| Option | Effect |
|---|---|
| `--run` | Tuned vs base in one job; result stored with the run |
| `--model` | Base model only |
| `--limit N` | N questions per task |
| `--save-samples` | Keep answers for `evaluate review` |
| `--mlflow` | Log to MLflow |

A change counts as better or worse only above twice its standard error. Own questions (`init-task`, `review`): [Dashboard](homepage.md#test-the-model-on-your-own-questions-and-find-what-to-correct). Media: [Multimodal](multimodal.md#evaluate).

## Judge

```bash
./submit.sh judge --run <run id> --judge-model /scratch/<project>/<username>/models/Qwen3-14B --mode pairwise
./submit.sh judge --run <run id> --judge-model <folder> --mode rubric --file my_questions.jsonl --limit 50
./submit.sh judge --run <run id> --mode code
```

One node, two GPUs: your model on one, the judge on the other. A judge too big for one GPU waits until your model has answered, then runs on all GPUs of the node; one too big for the node (a 72B model on two 80 GB GPUs) is refused at the start: use a 32B judge or a quantised copy. Report in `results/judge_<job id>/`; scores also go to MLflow. Without `--file`, a bundled sample is used.

| Mode | Output |
|---|---|
| `pairwise` | Wins, ties, losses vs base; each pair judged in both orders; self-agreement and position bias |
| `rubric` | Score 1–10 per answer |
| `code` | pass@1 tuned vs base, programs run against tests |

!!! warning "Judge noise"
    A model compared with itself on 30 questions scored 48% with 75% self-agreement. Treat differences under about 10 points as noise; use a clearly stronger judge.

**Code sandbox**: no network, own process tree, empty home, `/scratch` and `/tmp`, read-only Python, 10 MB output cap, plus time, memory and process limits. Where unavailable, a weaker in-Python guard is used and reported; `BHASKERA_CODETEST_ISOLATION=required` refuses instead. Manual `codetests run` requires `--allow-run-code`; the judge job passes it for you.

Manual use against any OpenAI-style server: `python -m bhaskera.launcher.judge run --help`, `python -m bhaskera.launcher.codetests run --help`.

## Export

```bash
./submit.sh tool export merge --run <run id or name@alias> --out /scratch/<project>/<username>/models/my-model-merged
python -m bhaskera.launcher.export merge   --model <base> --adapter <adapter> --out <folder> --check
python -m bhaskera.launcher.export full    --run <run id> --out <folder>
python -m bhaskera.launcher.export adapter --checkpoint <save_dir> --config <recipe> --out <adapter folder>
```

| Command | Result |
|---|---|
| `merge` | Base + LoRA as a standard Hugging Face folder; one weight file at a time, low memory. A full fine-tuning run is written as it is |
| `full` | Full fine-tuning run → Hugging Face folder. For a checkpoint without a run: `--checkpoint <save_dir> --config <recipe>` |
| `adapter` | LoRA checkpoint → PEFT adapter, also for the pipeline method |
| `--check` | Compares base + adapter with the merged folder on a prompt (small models) |

A QLoRA adapter is merged into the bf16 original, so it differs slightly from training. A 72B merge took 7.5 minutes using about 2 GB of memory. Dashboard: **Models › More › Save as full model**, or **Save as full model** in a run's side panel. It runs as a CPU job of at most an hour. A merge that stopped half way does not block its name: starting it again moves the unfinished folder to `<name>.unfinished-<time>`.

## Serve

```bash
./submit.sh serve --run <run id>                                        # Ray Serve
./submit.sh serve --run <run id> --engine vllm [--tensor-parallel 2]
./submit.sh serve --run <run id> --engine auto --context-len 32000 --users 20
./submit.sh serve --model <merged folder> --engine vllm --nodes 4
./submit.sh serve --run <run id> --engine vllm --gpus 2 --auto-restart
./submit.sh serve --model <merged folder> --engine vllm --fp8
./submit.sh serve --run <run id> --engine vllm --speculative ngram       # or: --speculative mtp
```

`--gpus 2` runs a copy of the model on each of 2 GPUs. With vLLM on one node and no `--gpus`, a copy runs on every GPU of the node. `--auto-restart` starts the server again, for the time it had left, if it crashes or its node fails.

`--fp8` loads the weights in 8 bits: half the memory, so a model often needs half the GPUs, with almost no change in the
answers. `--speculative ngram` guesses the next words from the question; it is much faster when answers repeat the
question, as in editing, and slower for free writing with many people. `--speculative mtp` uses the draft layer some
models are trained with, such as Qwen3.8-27B, and is offered only for them. Both need vLLM, and speculative decoding
works for a model on one node. Under **Start inference** they are **Quantization** and **Speculative decoding**. The
numbers are in [Benchmarks](benchmarks.md#options-that-change-the-speed).

| Engine | Best for | Notes |
|---|---|---|
| `ray` (default on the command line) | Few users, short chats, images/video/audio, tuned/base/compare | One question per copy at a time |
| `vllm` | Many users, long chats, media, multi-node models | vLLM ≥ 0.11 for Qwen3-VL |
| `transformers` | Debugging | One answer at a time |

Ray Serve and Transformers refuse OpenAI options they cannot carry out, such as `stop`, `seed`, `logprobs` and the penalties, and name them. vLLM supports them. vLLM 0.35 also fits the context length to the GPU memory when you do not set one.

`--engine auto` chooses:

```mermaid
flowchart TD
    A{Reads media?} -->|yes| RAY[Ray Serve]
    A -->|no| B{Fits one node?}
    B -->|no| V[vLLM multi-node]
    B -->|yes| V2[vLLM, one copy per GPU]
```

The dashboard shows the same choice as **Suggested setup** when you pick a model under **Start inference**, and fills it in. On the command line, `./submit.sh recommend <model folder> --serve` prints it.

A model type that Transformers does not know is served with vLLM when vLLM knows it. If the chosen engine is not installed or cannot run the model, the next best is used; if none fits, nothing is submitted. An adapter trained on a different base model is refused before start.

Qwen3-14B, 2 GPUs, vLLM vs two Ray Serve copies:

| Load | vLLM | Ray Serve |
|---|---|---|
| 16 users, short question | 2.4 s | 47 s |
| 1 user, 17k-token chat | 5.2 s | 9.0 s |
| 16 users, 17k-token chats | 54 s | 73 s |

### Calling the server

```bash
grep -a "serving on" logs/bhaskera-serve_<id>.out           # === serving on <node>:<port> ===
ssh -N -L <port>:localhost:<port> <node> &
curl -s localhost:<port>/v1/chat/completions -H 'Content-Type: application/json' \
     -d '{"messages": [{"role": "user", "content": "What is HPC?"}], "max_tokens": 200}'
```

Add `"use_adapter": false` for the base model. The server stops after 2 hours (`SERVE_HOURS`) or on `scancel`. With `--nodes N`, the ExaAI chat server stays in front, so the API is the same for every engine.

To let other people use the model with their own API keys, see [Sharing a model](sharing.md).

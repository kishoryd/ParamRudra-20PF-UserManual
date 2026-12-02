---
icon: material/package-variant
---

# Export, Recommend and Serve

## Recommend a setup for a model

```bash
./submit.sh recommend /scratch/<project>/<username>/models/Qwen3-14B
./submit.sh recommend Qwen/Qwen3-235B-A22B-Instruct-2507 --tokens 1.2e9 --hours 12
./submit.sh recommend <model folder> --full            # full fine-tuning instead of LoRA
```

It reads the model's size (from `config.json` and the weight files, or `--params <billions>`, `--moe`, `--active <billions>`) and the GPU memory from the cluster profile, and answers with the method, the parallelism, the nodes and the recipe to start from. The rules are the ones the benchmarks showed: QLoRA with DDP when the 4-bit model fits one GPU, Pipeline for larger models and for every mixture-of-experts model, FSDP only for full fine-tuning. With `--tokens` and `--nodes` or `--hours` it also estimates the time (needs `peak_tflops` in the cluster profile). It submits nothing, and the numbers are a place to start: `DRY_RUN=1 ./submit.sh <recipe> <nodes> <hours>` still checks the real thing.

## Export to a Hugging Face model folder

```bash
python -m bhaskera.launcher.export merge --run <run id or name@alias> --out /scratch/<project>/<username>/models/my-model-merged
python -m bhaskera.launcher.export merge --model <base folder> --adapter <adapter folder> --out <folder> --check
python -m bhaskera.launcher.export full  --checkpoint <save_dir> --config <recipe> --out <folder>      # full fine-tuning
python -m bhaskera.launcher.export adapter --checkpoint <save_dir> --config <recipe> --out <adapter folder>
```

A big model takes a while, so you can run the merge as a small CPU job instead of on the login node. The dashboard does this for you under **Registry**, *Export a merged model* (or **Merge model** in a run's Actions menu); from the terminal:

```bash
./submit.sh tool export merge --run <run id or name@alias> --out /scratch/<project>/<username>/models/my-model-merged
```

A 72B model (320 weights, 37 files) was merged in 7.5 minutes using about 2 GB of memory, and the result matched "base weight + scale × B × A" exactly.

- **`merge`** adds the LoRA change to the base weights, one weight file at a time, so it needs memory for one file, not for the model. The folder has the base model's files, names and `config.json` plus its tokenizer, and loads with `AutoModelForCausalLM.from_pretrained(<folder>)`; vLLM and other tools read it directly. A QLoRA run trained against 4-bit weights and is merged into the 16-bit original: it differs from what you trained by the small quantisation error. `--check` compares the answers of base + adapter and the merged folder on a prompt (small models only: it loads both).
- **`full`** turns the sharded checkpoint of a full fine-tuning run into the same kind of folder, in groups so that memory stays bounded.
- **`adapter`** writes the LoRA tensors of a sharded checkpoint as a standard PEFT adapter.

## Serving: Ray Serve, vLLM or SGLang, on one node or several

Models that read pictures, video or audio are served by Ray Serve (the default) and by vLLM (0.11 or newer for Qwen3-VL); SGLang serves text only here. See [Multimodal](multimodal.md#chat-with-images-video-and-audio).

```bash
./submit.sh serve --run <run id>                                     # Ray Serve (the default)
./submit.sh serve --run <run id> --engine vllm [--tensor-parallel 2]
./submit.sh serve --run <run id> --engine sglang
./submit.sh serve --run <run id> --engine auto --context-len 32000 --users 20     # chosen for you
./submit.sh serve --model <merged folder> --engine vllm --nodes 4                # a model too big for one node
./submit.sh recommend <model folder> --serve --context 100000                     # only advise, start nothing
```

| Engine | What it is | Choose it for | Cost |
|---|---|---|---|
| **ray** (default) | Ray Serve: one copy of the model per GPU, each question to a free copy | A model that fits one node, short conversations, a few users, and everything the chat window offers (images, video, audio, tuned / base / both). Spreads its copies over all GPUs of all nodes | Each copy answers one question at a time |
| **vllm** | Continuous batching, paged attention | Many users, long conversations, pictures, video and audio (Qwen3-VL needs vLLM 0.11 or newer, Qwen2.5-Omni needs the audio extras that `install-vllm.sh` adds), and the only way here (with SGLang) to serve a model that does not fit one node: tensor parallel inside a node, pipeline parallel across nodes | Own install (`install-vllm.sh`) |
| **sglang** | Like vLLM, plus a prefix cache | Many requests that start with the same long text (a system prompt, a document, multi-turn chats), and multi-node serving | Text only. Own install (`install-sglang.sh`), which also needs a CUDA toolkit with `nvcc` (`cuda_home` in the cluster profile) |
| **transformers** | One plain copy | Debugging | One answer at a time |

**`--engine auto`** (or `recommend --serve`) picks from the model and the longest conversation you need: a model with images, video or audio gets Ray Serve (choose `--engine vllm` yourself for many users); a model whose weights do not fit the GPUs of one node gets vLLM over as many nodes as needed (SGLang if requests share a long beginning); a long conversation (32,000 tokens or more, or a key/value cache over 8 % of a GPU) or eight or more users at once gets vLLM (SGLang for a shared beginning); anything else gets Ray Serve. It prints why, and if the engine it wants is not installed it says so and uses the next best. If the engine it needs is not installed and no other can do the job, it stops before submitting instead of failing later. The memory figures are estimates (weights 2 bytes per parameter, key/value cache from the model's own layers and heads).

What was measured on PARAM Rudra, Qwen3-14B, two GPUs on one node, vLLM against two Ray Serve copies:

| | vLLM | Ray Serve |
|---|---|---|
| 16 users ask a short question at once (time until all are answered) | 2.4 s | 47 s |
| one user, a 17,000-token conversation | 5.2 s | 9.0 s |
| 16 users, 17,000-token conversations | 54 s | 73 s |

So the rule "eight or more users go to vLLM" is well supported, while a long conversation on its own matters much less for a single user. Qwen2.5-72B ran on vLLM split over 2 nodes (tensor parallel 2, pipeline parallel 2), and on SGLang over 2 nodes it answered a single question in 4.4 s and 16 at once in 2.1 s, all 16 correct; SGLang also ran on 1 and on 4 nodes. Qwen3-VL-8B on vLLM 0.11 answered questions about pictures and video, and Qwen2.5-Omni about audio. SGLang needs the number of attention heads of the model to divide the number of GPUs: the job refuses a combination that does not fit (a 16-head model cannot use 10 GPUs) before it starts.

A LoRA adapter that was trained for a different base model is refused before any engine starts, with both sizes in the message. Without that check vLLM answers with nonsense and SGLang crashes on the first question.

**Several nodes:** `--nodes N` submits an N-node job. For Ray Serve and vLLM the job starts a Ray cluster over the nodes (vLLM with its own Ray); for SGLang each node runs its part of the model. The chat window, tuned / base / both and the access checks are the same whichever engine answers: the ExaAI chat server stays in front.

vLLM and SGLang are installed once, on a login node with internet, each in its own Python environment (they bring their own PyTorch), together with a copy of the login node's C headers, because the compute nodes have none and both compile small kernels with gcc. On a PARAM Rudra A100 with a 0.6B model, 8 questions at once took 0.24 s with vLLM and 4.9 s with Ray Serve, so for text with many users vLLM is the choice. The dashboard's Chat dialog has the same choices under More options (an engine that is not installed is greyed out).

## Evaluate with a judge model, and with code tests

The easy way is the dashboard (**Evaluate**, *Judge a model*), or one command:

```bash
./submit.sh judge --run <run id or name@alias> --judge-model /scratch/<project>/<username>/models/Qwen3-14B --mode pairwise
./submit.sh judge --run <run id> --judge-model <folder> --mode rubric --file my_questions.jsonl --limit 50
./submit.sh judge --run <run id> --mode code
```

The job needs one node with two GPUs. It starts your model (base plus adapter) on one GPU and the judge on the other, asks the questions, and writes a report to `results/judge_<job id>/`. The scores are also saved with your training run in MLflow. If you give no question file, a small sample that comes with ExaAI is used.

- **Pairwise** (the default): the judge reads your tuned answer and the base model's answer and says which is better. Each pair is judged in both orders, because judges tend to favour the first answer. The report gives wins, ties and losses, how often the judge agreed with itself, and warns about a position bias.
- **Rubric:** the judge scores each answer from 1 to 10 instead.
- **Code:** no judge is needed. The model writes programs (or completes functions, HumanEval style) and they are run against tests; pass@1 of the tuned and the base model are compared.

Use a judge that is clearly stronger than the model it judges, and ask enough questions. With 30 questions, comparing a model with itself still gave 3 wins, 22 ties and 5 losses (a score of 48 %, not 50 %), and the judge agreed with itself on about 75 % of the pairs, so a difference of less than about 10 points is noise.

**Code tests run model-written code, so they run in a sandbox.** Where the node allows Linux user namespaces (the compute nodes of PARAM Rudra do), each program runs with no network, in its own process tree, with an empty home folder, an empty `/scratch` and `/tmp`, the Python install read-only, and its output limited to 10 MB. Time, memory and process limits apply on top. Where a node does not allow this, ExaAI falls back to a weaker guard inside Python that stops mistakes but not a determined program, and it says so in the report; set `BHASKERA_CODETEST_ISOLATION=required` to refuse to run in that case. It still refuses to start without `--allow-run-code`.

You can also run the two tools by hand against any OpenAI-style server (`python -m bhaskera.launcher.judge run --help`, `python -m bhaskera.launcher.codetests run --help`). The chat server listens on its node only, so reach it with an ssh tunnel (`ssh -L 8000:localhost:8000 <node>`) or run the command inside the job.

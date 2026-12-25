---
icon: material/speedometer
---

# Benchmarks

Measured on PARAM Rudra (2 × A100 80 GB per node): five language models with five strategies on 8–128 nodes, Indian models on 1, 8 and 128 nodes, multimodal models with three strategies on 5–128 nodes, and the speed of shared models. MFU is the share of the GPUs' peak speed that is used.

![MFU and throughput, 8 vs 128 nodes](assets/chart-mfu-light.svg#only-light)
![MFU and throughput, 8 vs 128 nodes](assets/chart-mfu-dark.svg#only-dark)

!!! info "How these numbers were measured"
    - Each run trains for 10 steps with LoRA (rank 16), then evaluates once on about 256 held-out conversations.
      Language models use sequence length 4096 and 1 row per GPU with 8 accumulation steps.
    - **MFU** is the share of the GPUs' peak bf16 maths speed spent on model work, taken as the median of steps 4 to 10.
      For mixture-of-experts (MoE) models it counts only the active parameters.
    - **Memory** is the peak GPU memory per GPU.
    - The training data was a 528,450-conversation ChatML instruction dataset (1.24 B real tokens); evaluation used a
      separate 3,000-conversation set.
    - Nodes with a faulty GPU were left out, and runs hit by a cluster fault were run again.

## Language models

Each cell is MFU. A dash means not measured; "out of memory" means the strategy does not fit on 80 GB GPUs.

| Model | Strategy | 8 nodes | 16 nodes | 32 nodes | 128 nodes | Memory |
|---|---|---|---|---|---|---|
| Qwen3-14B | DDP | 34.1% | 34.0% | 34.0% | 33.8% | 32 GiB |
| Qwen3-14B | QLoRA + DDP | 36.0% | 35.8% | 35.7% | 35.6% | 14 GiB |
| Qwen3-14B | Pipeline | 28.6% | 28.1% | 28.2% | – | 18 GiB |
| Qwen3-14B | HSDP | 16.5% | 16.5% | 9.1% | – | 24 GiB |
| Qwen3-14B | FSDP | 14.3% | 14.0% | 5.9% | – | 12 GiB |
| Qwen3-30B-A3B (MoE) | DDP | 16.5% | 16.3% | 16.2% | 15.9% | 61 GiB |
| Qwen3-30B-A3B (MoE) | QLoRA + DDP | 16.6% | – | – | 16.1% | 59 GiB |
| Qwen3-30B-A3B (MoE) | Pipeline | 6.8% | – | 6.7% | 6.6% | 17 GiB |
| Qwen3-30B-A3B (MoE) | HSDP | 2.0% | – | 1.1% | 1.1% | 37 GiB |
| Qwen3-30B-A3B (MoE) | FSDP | 1.7% | – | 0.7% | 0.3% | 13 GiB |
| Llama-3.3-70B | DDP | out of memory | out of memory | out of memory | out of memory | – |
| Llama-3.3-70B | QLoRA + DDP | 38.4% | 37.7% | 37.7% | 36.0% | 49 GiB |
| Llama-3.3-70B | Pipeline | 31.0% | 30.7% | 30.8% | – | 43 GiB |
| Llama-3.3-70B | HSDP | 14.1% | 14.2% | – | – | 27 GiB |
| Llama-3.3-70B | FSDP | 13.8% | 13.9% | 7.5% | – | 27 GiB |
| Mistral-Large-123B | DDP | out of memory | out of memory | out of memory | out of memory | – |
| Mistral-Large-123B | QLoRA + DDP | 39.3% | 38.9% | 39.0% | 39.0% | 78 GiB |
| Mistral-Large-123B | Pipeline | – | 31.1% | 31.1% | – | 48 GiB |
| Mistral-Large-123B | HSDP | – | 14.1% | 13.6%† | – | 37 GiB |
| Mistral-Large-123B | FSDP | – | 13.6% | – | – | 29 GiB |
| Qwen3-235B-A22B (MoE) | DDP, QLoRA + DDP | out of memory | out of memory | out of memory | out of memory | – |
| Qwen3-235B-A22B (MoE) | Pipeline | – | – | 9.3% | 10.1% | 38 GiB |
| Qwen3-235B-A22B (MoE) | HSDP | – | – | 1.4%† | – | 56 GiB |
| Qwen3-235B-A22B (MoE) | FSDP | – | – | 0.9%† | – | 35 GiB |

† These runs take 7 to 20 minutes a step and stopped at our one-hour limit before step 10 (Mistral HSDP after 8 steps,
Qwen3-235B HSDP after 3, FSDP after 2). The figure is the average of the steps that ran.

What the results show:

- **QLoRA, DDP and Pipeline keep the same MFU from 8 to 128 nodes**, so doubling the nodes nearly halves the
  training time. Only the small adapter's gradients cross the network.
- **For dense models, QLoRA + DDP is the fastest** (36–39% MFU), followed by Pipeline (28–31%).
- **For Qwen3-30B-A3B, DDP and QLoRA + DDP are the fastest** (about 16% MFU). The experts of each MoE layer are kept
  together and run in one go. QLoRA does not save memory on this model: bitsandbytes leaves the stacked experts in
  16 bits, and Bhaskera warns about it when the model loads. Use DDP, or expert parallelism to save memory.
- **Qwen3-235B-A22B fits only Pipeline, HSDP and FSDP**, and Pipeline is about seven times faster than the other two.
  The model is 470 GB in bf16, more than a node's memory, so under FSDP and HSDP every GPU reads its own part of the
  checkpoint from disk.
- **FSDP and HSDP are two to three times slower than DDP** because they move model weights over the network every step,
  and they lose more speed as nodes are added (Qwen3-14B FSDP: 14% on 16 nodes, 6% on 32).
- **Accuracy agrees across strategies.** Within each model, eval accuracy differs by about one point or less between
  strategies and node counts, so the choice of strategy is about speed and memory, not quality.

## Indian models

### Indian models on 8 nodes

All five models on 8 nodes (16 GPUs), with LoRA rank 16, 1 row per GPU and 8 accumulation steps. Sequence length
4096, except Sarvam-105B at 2048. Each value is the median of steps 4 to 10; memory is the peak per GPU.

| Model | Strategy | Tokens/s (job) | Step time | MFU | Memory |
|---|---|---:|---:|---:|---:|
| Sarvam-1 2B | DDP | 101,000 | 5.1 s | 23.6% | 7 GiB |
| Sarvam-M 24B | FSDP | 3,850 | 136 s | 7.7% | 13 GiB |
| Param2-17B-A2.4B (MoE) | FSDP | 5,050 | 105 s | 1.1% | 17 GiB |
| Sarvam-30B (MoE) | FSDP | 4,870 | 109 s | 2.0% | 34 GiB |
| Sarvam-105B (MoE) | QLoRA + DDP | 4,310 | 45 s | 5.9% | 68 GiB |

### Indian models on 128 nodes

![Indian models on 8 and 128 nodes](assets/chart-indic-scale-light.svg#only-light)
![Indian models on 8 and 128 nodes](assets/chart-indic-scale-dark.svg#only-dark)

The same settings on 128 nodes (256 GPUs). The last column compares the whole job with 8 nodes; 16 would be perfect.

| Model | Strategy | Tokens/s (job) | MFU | Memory | Faster than 8 nodes |
|---|---|---:|---:|---:|---:|
| Sarvam-1 2B | DDP | 1,562,000 | 22.3% | 7 GiB | 15.5× |
| Sarvam-M 24B | FSDP | 49,800 | 6.2% | 11 GiB | 12.9× |
| Param2-17B-A2.4B (MoE) | FSDP | 13,400 | 0.2% | 24 GiB | 2.6× |
| Sarvam-30B (MoE) | FSDP | 15,100 | 0.4% | 42 GiB | 3.1× |
| Sarvam-105B (MoE) | QLoRA + DDP | 58,600 | 5.6% | 68 GiB | 13.6× |

- **Sarvam-1 and Sarvam-105B keep almost all of their speed.** DDP sends only the small LoRA gradients between nodes.
- **Use 8 nodes or fewer for Param2 and Sarvam-30B.** FSDP moves the model's weights over the network in every step, so
  sixteen times the GPUs train only about three times faster.
- Values are medians from step 4 on: seven steps for Sarvam-1, Sarvam-M and Sarvam-105B, three for Param2 and two for Sarvam-30B.

## Serving

How fast shared models answer when 1 to 256 people ask at the same moment: tokens per second for everybody together. The
last column is the usual wait for the first word. Each model runs on one node (2 × A100 80 GB) unless the table says otherwise.

| Model | GPUs | 1 person | 32 people | 128 people | 256 people | First word, 256 people |
|---|---|---:|---:|---:|---:|---:|
| Qwen3-VL-2B | 1 | 258 | 6,230 | 14,400 | 14,300 | 1.9 s |
| Qwen2.5-Omni-3B | 1 | 149 | 3,080 | 7,140 | 8,260 | 0.9 s |
| Qwen3-14B | 2, one copy on each | 52 | 1,400 | 4,320 | 6,490 | 0.2 s |
| Qwen3-VL-8B | 1 | 89 | 2,400 | 6,350 | 6,110 | 4.0 s |
| Param2-17B-A2.4B (MoE) | 2, split over both | 167 | 1,580 | 5,240 | 5,170 | 5.2 s |
| Sarvam-30B (MoE) | 2, one copy on each | 21 | 607 | 2,350 | 4,580 | 0.3 s |
| Qwen3-30B-A3B (MoE) | 2, split over both | 151 | 1,720 | 3,740 | 3,800 | 5.0 s |
| Nemotron-Cascade-3-30B-A3B (MoE) | 2, split over both | 214 | 1,830 | 3,720 | 3,740 | 6.2 s |
| Muse-Glimmer-1.5-30B | 2, split over both | 45 | 992 | 1,870 | 1,870 | 15.5 s |
| Gemma-4-31B | 2, split over both | 41 | 860 | 1,760 | 1,740 | 13.9 s |
| Qwen3.8-27B | 2, split over both | 47 | 908 | 1,630 | 1,610 | 15.8 s |
| Qwen2.5-72B | 4 on 2 nodes, split | 20 | 418 | 1,100 | 1,110 | 21.8 s |

- **How it was measured:** vLLM 0.35, through the gateway with API keys. The questions are short writing tasks with answers up to
  200 tokens, and the context length is 16,384. Every question was answered.
- **Each copy of a model works on 128 answers at a time.** More people wait in line, so the wait for the first word grows
  from 128 to 256 people. Qwen3-14B and Sarvam-30B run two copies, and 256 people fit.
- **MoE models are fast for their size**, because each token uses only a few of the experts.
- **Long questions are slower.** When 32 people each send a text of about 6,000 tokens, the models give 76 to 702 tokens/s
  together, because reading the texts takes most of the time.
- **More nodes serve more people.** Qwen3.8-27B gives 1,610 tokens/s on one node, 3,190 on two and 6,190 on four, and
  Qwen3-14B reaches 10,400 on four. Start the model again under the same name to add a node: see [Sharing a model](sharing.md).
- Qwen2.5-Omni gave short answers, about 50 tokens. Sarvam-30B runs without compiling (its own model code cannot be
  compiled); ExaAI does this by itself.

### Options that change the speed

Measured on one node straight against the server, with short writing tasks and with editing tasks whose answers repeat
much of the question.

- **Two copies or one split copy.** Two copies serve more people (Qwen3-14B: 4,470 tokens/s for 128 people, 3,550
  split); one copy split over both GPUs answers one person faster (85 tokens/s, against 52).
- **8-bit weights** (`--fp8`) halve the GPUs a model needs at about the same speed. Qwen3-30B-A3B on one GPU gives 4,700
  tokens/s for 128 people (3,910 split over two), and Qwen2.5-72B fits on the two GPUs of one node (950, against 1,100
  on four GPUs over two nodes).
- **Speculative decoding from the prompt** (`--speculative ngram`) is 3 to 4 times faster for one person when the answer
  repeats the question, as in editing (Qwen3-14B: 188 tokens/s, against 51), and about 3 times slower for free writing
  with many people (1,190 against 3,780 for 128). Use it for editing and summarising with few people.
- **MTP** (`--speculative mtp`), for models trained with a draft layer such as Qwen3.8-27B, about doubles the speed for
  one person (86 tokens/s, against 47) and costs a little with 128 people (1,460 against 1,630).

## Multimodal models: pictures, video, audio and image classes

!!! info "How these numbers were measured"
    - **Qwen3-VL and Qwen2.5-Omni** train a LoRA adapter (rank 16) on the language model with the encoders frozen, the
      starter configs in `configs/multimodal/`, sequence length 2,048 and 2 rows per GPU. Pictures are capped at
      1 megapixel; video at 2 frames per second and 16 frames.
    - **Image classifiers** (ViT, DINOv2) are full fine-tunes on Food-101 pictures at 224 × 224, with a fixed number
      of pictures per GPU for each model.
    - Step time is the median of steps 4 to 10 on 5 nodes (10 A100 80 GB); startup is excluded. MFU counts the
      language model and the encoder.

Each cell is **step time · MFU · memory per GPU**.

| Input | Model | DDP | FSDP2 | HSDP | Best |
|---|---|---|---|---|---|
| Image | Qwen3-VL-2B | 0.70 s · 13% · 8 GiB | 1.30 s · 7% · 5 GiB | 0.95 s · 9% · 7 GiB | DDP |
| Image | Qwen3-VL-8B | 1.77 s · 25% · 21 GiB | 5.35 s · 8% · 12 GiB | 2.97 s · 15% · 18 GiB | DDP |
| Image | Qwen3-VL-32B | 5.87 s · 29% · 70 GiB | 22.11 s · 8% · 20 GiB | 11.12 s · 16% · 45 GiB | DDP |
| Image | Qwen3-VL-30B-A3B (MoE) | 2.43 s · 7% · 62 GiB | 17.81 s · 1% · 14 GiB | 10.24 s · 2% · 37 GiB | DDP |
| Video | Qwen3-VL-2B | 0.77 s · 11% · 9 GiB | 1.35 s · 7% · 6 GiB | 1.02 s · 9% · 8 GiB | DDP |
| Video | Qwen3-VL-8B | 1.90 s · 22% · 22 GiB | 5.48 s · 8% · 12 GiB | 3.06 s · 14% · 19 GiB | DDP |
| Audio | Qwen2.5-Omni-3B | 0.79 s · 10% · 13 GiB | 2.43 s · 4% · 7 GiB | 1.45 s · 6% · 11 GiB | DDP |
| Audio | Qwen2.5-Omni-7B | 0.82 s · 22% · 21 GiB | 5.28 s · 4% · 10 GiB | 2.76 s · 7% · 17 GiB | DDP |
| Image classes | ViT-Base (86M) | 0.60 s · 7% · 11 GiB | 0.64 s · 7% · 8 GiB | 0.63 s · 7% · 8 GiB | DDP |
| Image classes | ViT-Large (304M) | 0.34 s · 22% · 17 GiB | 0.44 s · 17% · 10 GiB | 0.43 s · 17% · 12 GiB | DDP |
| Image classes | ViT-Huge (632M) | 0.71 s · 14% · 13 GiB | 0.57 s · 17% · 3 GiB | 0.72 s · 14% · 6 GiB | FSDP2 |
| Image classes | DINOv2-giant (1.1B) | 1.12 s · 86%\* · 23 GiB | 1.38 s · 69%\* · 5 GiB | 1.29 s · 74%\* · 11 GiB | DDP |

\* Higher than an A100 can reach: the FLOP count used for DINOv2-giant is probably too high. Compare its step times.

- **DDP is the fastest for every multimodal model that fits on one GPU**, as for text: two to four times FSDP2,
  because only the small adapter's gradients cross the network. FSDP2 and HSDP use less memory per GPU
  (Qwen3-VL-32B: 20 GiB instead of 70 GiB) and are the choice when DDP runs out of memory.
- **The step time stays flat as nodes are added**, so the work done grows with the nodes. Qwen3-VL-8B takes
  1.77–1.88 s a step on 5, 8, 16 and 128 nodes and reaches about 208,000 tokens per second on 128 nodes;
  Qwen3-VL-32B, the video models and both Qwen2.5-Omni models behave the same way on 8 and 16 nodes.
- **The mixture-of-experts model Qwen3-VL-30B-A3B is best under DDP** (2.4 s a step). Under HSDP it takes about
  19 s a step on 32 and 128 nodes, so for HSDP fewer nodes give more for each GPU hour.

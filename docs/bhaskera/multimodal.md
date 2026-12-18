---
icon: material/image-multiple
---

# Multimodal Fine-tuning

ExaAI also fine-tunes models that read **images, video and audio** next to text, with the same strategies, recipes
and cluster setup as text models. The output is text.

| Input | Model family | Tested with |
|---|---|---|
| Image | Qwen3-VL (2B to 32B, and the 30B-A3B mixture of experts) | Qwen3-VL-2B, 8B, 32B and 30B-A3B |
| Video | Qwen3-VL (same model) | Qwen3-VL-2B and 8B |
| Audio | Qwen2.5-Omni (thinker) | Qwen2.5-Omni-3B and 7B |
| Image classes | Image classifiers: ViT, DeiT, BEiT, DINOv2 (see [Image classifiers](#image-classifiers-vit)) | ViT-Base, ViT-Large, ViT-Huge, DINOv2-giant |

Speed, memory and scaling for every model above, each strategy on 5 nodes and up to 128 nodes, are in
[Benchmarks](benchmarks.md#multimodal-models-pictures-video-audio-and-image-classes).

Supported strategies: DDP, FSDP2 and HSDP. The Pipeline strategy, QLoRA and sequence packing are not available for these
models; the run is refused before it starts, with the reason.

## Data

One JSON object per line. `content` is a list of parts, also for plain text:

```json
{"messages": [
  {"role": "user", "content": [
    {"type": "image", "image": "/scratch/<project>/<username>/data/pokemon/00001.png"},
    {"type": "text",  "text": "Describe this Pokemon in one short sentence."}]},
  {"role": "assistant", "content": [{"type": "text", "text": "a green dragon with wings"}]}]}
```

`{"type": "video", "video": path}` and `{"type": "audio", "audio": path}` work the same way. Images, video and audio stay
on disk; only their paths and token counts are cached, and they are decoded while training.


### Other data layouts

Datasets rarely come as chat messages. Set `data.format` to the layout you have; each row is turned into the form above before tokenising:

| `data.format` | A row looks like |
|---|---|
| `chatml` (default) | `{"messages": [{"role": "user", "content": [{"type": "image", "image": path}, {"type": "text", ...}]}, ...]}` |
| `llava` | `{"image": path, "conversations": [{"from": "human", "value": "<image>\nWhat is this?"}, {"from": "gpt", "value": "A cat."}]}` (LLaVA / ShareGPT style) |
| `caption` | `{"image": path, "caption": "a green dragon"}` (works for `video` and `audio` too) |
| `vqa` | `{"image": path, "question": "How many?", "answer": "Two"}` (optional `context`) |
| `transcription` | `{"audio": path, "text": "what was said"}` (speech to text) |
| `openai` | `{"messages": [{"role": "user", "content": [{"type": "image_url", "image_url": {"url": path}}, {"type": "text", ...}]}, ...]}` |

- A media column is `image`, `video` or `audio` (one path) or `images`, `videos`, `audios` (a list; in a CSV or TSV cell, JSON text). Relative paths are resolved against `data.media_root`.
- In `llava`, a `<image>`, `<video>` or `<audio>` marker in the first human turn says where the file goes; without a marker the files come first.
- `data.format_options` renames columns (`image_field`, `video_field`, `audio_field`, `question_field`, `answer_field`, `caption_field`, `text_field`, `conversations_field`, `messages_field`) and sets the question for captioning and transcription (`prompt`, default "Describe this image." / "Transcribe the audio.") and a `system` message.
- Every layout can be stored as JSONL, JSON, CSV, TSV, Parquet or Arrow. Embedded base64 media (`data:` URLs) are not supported: keep the files on disk. **Prepare data** on the dashboard offers these layouts when the model reads images, video or audio.

## Chat with images, video and audio

Once a multimodal run has finished with its adapter stored, **Chat** on the dashboard starts a server that reads files too, and the chat window
gets an **Attach** button. Over the API, a message's `content` can be a list of parts (`text`, `image`, `video`, `audio`, with the files as base64).
Files are checked by their own content and size before the model sees them.

Both Ray Serve (the default) and vLLM serve these models: `./submit.sh serve --run <run id> --engine vllm` passes the files to vLLM as
`image_url`, `video_url` and `audio_url` parts. Qwen3-VL needs vLLM 0.11 or newer; audio needs vLLM's audio extras (`slurm/install-vllm.sh`
installs them). Measured on one node (2 x A100): Qwen3-VL-8B answered 8 picture questions at once in 0.6 s on vLLM and 6.8 s on Ray Serve;
Qwen2.5-Omni-3B and 7B transcribed speech correctly on both. SGLang serves text only here.

## Evaluate on held-out examples

The text benchmarks do not cover pictures, video or sound. `evaluate media` answers held-out rows (in any layout the trainer reads) with the
base model and the tuned model, and scores them next to each other:

```bash
$ python -m bhaskera.launcher.evaluate media --run <run id or registered name> --data val.jsonl [--format vqa] [--limit 200]
```

| Score | Meaning | Good for |
|---|---|---|
| `exact_match` | the same answer after lower-casing and removing punctuation and articles | short answers |
| `relaxed` | as exact match, but numbers within 5 % count as right | chart questions |
| `anls` | 1 - edit distance / length, 0 below 0.5 | document questions |
| `token_f1` | overlap of the words | captions, longer answers |
| `wer` | word error rate (lower is better), for transcription rows | speech |

The table says whether each change is larger than its noise, as for the text benchmarks. The result and every answer are saved, and with
`--run` stored with the training run in MLflow (`mmeval_*` metrics). Measured: base Qwen3-VL-8B on 200 held-out chart, document and picture
questions (ChartQA, DocVQA, TextVQA, AI2D, VQAv2, InfographicVQA) scored 0.64 exact match, 0.69 relaxed, 0.71 ANLS.

## Image classifiers (ViT)

`model.kind: image_classifier` (or `vit`) fine-tunes a Hugging Face image classifier on labelled pictures: ViT, DeiT, BEiT, DINOv2 and others
that load with `AutoModelForImageClassification`. The head is replaced to fit your classes.

```yaml
model: {name: /path/to/vit-base-patch16-224, kind: image_classifier}
data:
  train_path: /path/to/train.jsonl     # {"image": "pics/001.jpg", "label": "cat"} per line, or a folder with one sub-folder per class
  val_path: /path/to/val.jsonl         # optional: accuracy on held-out pictures
training: {batch_size: 64, lr: 1.0e-4, max_steps: 600, warmup_steps: 30, eval_steps: 200, distributed: {strategy: ddp}}
lora: {enabled: false}                 # true: LoRA on the attention, the new head trained in full
checkpoint: {enabled: true, save_dir: ./checkpoints/vit-food}
```

A folder of pictures per class can be uploaded from the page as one `.zip` file (Datasets, Add dataset). Folders named `train`, `val` and `test` with class folders inside are kept as the parts. Otherwise tick *Hold out a validation and a test part*, or use Split data: each class is split on its own, and the parts are lists of the pictures with their labels, which `train_path` and `val_path` read as they are.

DDP, FSDP2 and HSDP (`fsdp.sharding_strategy: HYBRID_SHARD`) work as for language models. The pictures are shuffled once with the run's seed
(class-per-folder data lists one class after another), each GPU opens its own pictures in the background, and the step line shows images per
second, patch tokens per second, MFU and memory. The trained model is saved as a Hugging Face folder in `<save_dir>/final` with its classes.

Measured on Food-101 (101 classes, 75,750 training pictures), 2 nodes (4 x A100):

| Model, method | Steps | Held-out accuracy | Pictures/s |
|---|---|---|---|
| ViT-Base, full fine-tune, DDP | 600 | 89.6 % (91.0 % when the saved model is reloaded and asked again) | 933 |
| ViT-Base, LoRA, DDP | 300 | 87.4 % | 886 |
| ViT-Large, full fine-tune, FSDP2 | 200 | 88.4 % | 729 |

## Run

Start from the multimodal starters in `configs/multimodal/` of your run folder (a run folder made before this was added needs `cp -r $BHASKERA_KIT/configs .`): one for DDP, FSDP2 and HSDP, and a
tokenizer config for vision (`tokenize_vision.yaml`, image and video) and one for audio (`tokenize_audio.yaml`).

```bash
$ python -m bhaskera.launcher.tokenize --config configs/multimodal/tokenize_vision.yaml --split both
$ ./submit.sh configs/multimodal/fsdp.yaml <nodes> <hours>
```

Put the two printed cache paths into the training config first. Important settings: `data.modalities` (any of `text`,
`image`, `video`, `audio`), `data.image_max_pixels` (about 1 million pixels is at most 1024 visual tokens per image) and
`model.freeze_encoders` (the vision and audio towers are frozen by default). Every setting, and how the encoders are split
across GPUs, is in the guide in the repository: `docs/multimodal/README.md`.

## Full Configs

The multimodal starters are shown in full under [Recipes](recipes.md#multimodal-models).

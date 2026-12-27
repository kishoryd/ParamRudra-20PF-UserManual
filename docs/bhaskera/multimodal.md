---
icon: material/image-multiple
---

# Multimodal

Fine-tune models that read images, video and audio with text, and image classifiers. Output is text (or a class).

| Input | Model family | Tested |
|---|---|---|
| Image | Qwen3-VL | 2B, 8B, 32B, 30B-A3B |
| Video | Qwen3-VL | 2B, 8B |
| Audio | Qwen2.5-Omni (thinker) | 3B, 7B |
| Image classes | ViT, DeiT, BEiT, DINOv2 | ViT Base, Large, Huge; DINOv2-giant |

| Supported | Not supported (refused before start) |
|---|---|
| DDP, FSDP2, HSDP, LoRA, full fine-tuning | Pipeline, QLoRA, sequence packing |

Performance: [Benchmarks](benchmarks.md#multimodal-models-pictures-video-audio-and-image-classes).

## Workflow

```mermaid
flowchart LR
    D[JSONL with<br/>media paths] --> T[tokenize_vision /<br/>tokenize_audio] --> C[(Cache: paths +<br/>token counts)]
    C --> R[Train<br/>ddp / fsdp / hsdp] --> E[evaluate media] --> S[Chat with Attach]
```

```bash
python -m bhaskera.launcher.tokenize --config configs/multimodal/tokenize_vision.yaml --split both
./submit.sh configs/multimodal/fsdp.yaml <nodes> <hours>      # after pasting the two cache paths
```

Media stay on disk; only paths and token counts are cached. Older run folders need `cp -r $BHASKERA_KIT/configs .`. All starters: [Recipes](recipes.md#multimodal-models).

| Setting | Meaning |
|---|---|
| `data.modalities` | Any of `text`, `image`, `video`, `audio` |
| `data.image_max_pixels` | About 1 M pixels = up to 1024 visual tokens per image |
| `data.media_root` | Base folder for relative media paths |
| `model.freeze_encoders` | Vision and audio towers frozen (default) |

## Data

Default layout (`chatml`); `content` is always a list of parts:

```json
{"messages": [
  {"role": "user", "content": [
    {"type": "image", "image": "/scratch/<project>/<username>/data/pokemon/00001.png"},
    {"type": "text",  "text": "Describe this Pokemon in one short sentence."}]},
  {"role": "assistant", "content": [{"type": "text", "text": "a green dragon with wings"}]}]}
```

Use `{"type": "video", "video": path}` or `{"type": "audio", "audio": path}` the same way.

| `data.format` | Row |
|---|---|
| `chatml` | as above |
| `llava` | `{"image": path, "conversations": [{"from": "human", "value": "<image>\nWhat is this?"}, {"from": "gpt", "value": "A cat."}]}` |
| `caption` | `{"image": path, "caption": "a green dragon"}` (also video, audio) |
| `vqa` | `{"image": path, "question": "How many?", "answer": "Two"}` |
| `transcription` | `{"audio": path, "text": "what was said"}` |
| `openai` | `{"messages": [{"role": "user", "content": [{"type": "image_url", "image_url": {"url": path}}, ...]}]}` |

- Media columns: `image`, `video`, `audio` (one path) or `images`, `videos`, `audios` (list; JSON text in CSV).
- In `llava`, a `<image>`, `<video>` or `<audio>` marker places the file; otherwise files come first.
- `data.format_options` renames columns (`image_field`, `question_field`, `caption_field`, …) and sets `prompt` and `system`.
- Any file type works (JSONL, JSON, CSV, TSV, Parquet, Arrow). Base64 `data:` URLs are not supported.
- A moved or copied data folder still works: a path that is gone is looked for again in `data.media_root` and next to the data, also one folder deeper (`images/vqav2/0001.jpg`).
- Rows in another layout without `data.format` are refused with the format they look like, for example `set data.format: llava`.

## Evaluate

```bash
python -m bhaskera.launcher.evaluate media --run <run id or name> --data val.jsonl [--format vqa] [--limit 200]
```

Scores base and tuned models side by side and marks changes larger than the noise. With `--run`, results are stored in MLflow (`mmeval_*`).

| Score | Meaning | For |
|---|---|---|
| `exact_match` | Same answer after normalising case, punctuation, articles | Short answers |
| `relaxed` | Exact match; numbers within 5% count | Charts |
| `anls` | 1 − edit distance / length (0 below 0.5) | Documents |
| `token_f1` | Word overlap | Captions |
| `wer` | Word error rate (lower is better) | Speech |

Reference: base Qwen3-VL-8B on 200 mixed questions (ChartQA, DocVQA, TextVQA, AI2D, VQAv2, InfographicVQA): 0.64 exact match, 0.69 relaxed, 0.71 ANLS.

## Chat and serve

On the dashboard, **Chat** on a finished run adds an **Attach** button. Over the API, `content` is a list of `text`, `image`, `video`, `audio` parts (files as base64); files are checked by content and size.

| Engine | Media | Note |
|---|---|---|
| Ray Serve (default) | image, video, audio | |
| vLLM (`--engine vllm`) | image, video, audio | vLLM ≥ 0.11; audio extras via `install-vllm.sh` |

Qwen3-VL-8B, 8 picture questions at once on one node: 0.6 s on vLLM, 6.8 s on Ray Serve.

## Image classifiers (ViT)

```yaml
model: {name: /path/to/vit-base-patch16-224, kind: image_classifier}
data:
  train_path: /path/to/train.jsonl     # {"image": "pics/001.jpg", "label": "cat"}, or one folder per class
  val_path: /path/to/val.jsonl
training: {batch_size: 64, lr: 1.0e-4, max_steps: 600, warmup_steps: 30, eval_steps: 200, distributed: {strategy: ddp}}
lora: {enabled: false}                 # true: LoRA on attention, new head trained in full
checkpoint: {enabled: true, save_dir: ./checkpoints/vit-food}
```

- Any model loading with `AutoModelForImageClassification`; the head is replaced to fit your classes.
- DDP, FSDP2 and HSDP (`fsdp.sharding_strategy: HYBRID_SHARD`).
- Class folders can be uploaded as a `.zip` (**Datasets › Add dataset**); `train`/`val`/`test` folders are kept as parts.
- The step line shows images/s, patch tokens/s, MFU and memory. The final model is a Hugging Face folder in `<save_dir>/final`.

Food-101 (101 classes, 75,750 pictures), 2 nodes (4 × A100):

| Model, method | Steps | Accuracy | Pictures/s |
|---|---|---|---|
| ViT-Base, full, DDP | 600 | 89.6% | 933 |
| ViT-Base, LoRA, DDP | 300 | 87.4% | 886 |
| ViT-Large, full, FSDP2 | 200 | 88.4% | 729 |

---
icon: material/image-multiple
---

# Multimodal Fine-tuning

ExaAI also fine-tunes models that read **images, video and audio** next to text, with the same strategies, recipes
and cluster setup as text models. The output is text.

| Input | Model family | Tested with |
|---|---|---|
| Image | Qwen3-VL (2B to 32B) | Qwen3-VL-2B and 8B |
| Video | Qwen3-VL (same model) | Qwen3-VL-2B |
| Audio | Qwen2.5-Omni (thinker) | Qwen2.5-Omni-3B |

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

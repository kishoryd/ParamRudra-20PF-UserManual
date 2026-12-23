---
icon: material/database
---

# Prepare data

Training data must be in a supported layout, cleaned, and tokenised (converted to numbers) before training. This page covers each step.

```mermaid
flowchart LR
    R[Raw files] --> I[inspect] --> C[clean] --> S[split] --> T[tokenise] --> K[(Parquet cache)]
    K --> TR[Training]
```

This page covers text. Pictures, video, audio and image classes: [Multimodal](multimodal.md). Downloading and versioning: [Downloads and versions](downloads.md).

## File types

`train_path` and `val_path` accept a file, a folder or a pattern (`/data/shards/*.csv`). One path holds one file type; `.gz` works for all.

| Type | Extensions | Notes |
|---|---|---|
| JSON Lines | `.jsonl` `.ndjson` | Best for large data |
| JSON | `.json` | One row per line or one array; streamed |
| CSV / TSV | `.csv` `.tsv` | Header row; JSON text in a cell is decoded |
| Parquet, Arrow, Feather | `.parquet` `.arrow` `.feather` | Read directly |
| Plain text | `.txt` `.text` `.md` | See [Plain text](#plain-text) |
| Hugging Face `save_to_disk` | folder | Point at one split |

## Column layouts (`data.format`)

| `data.format` | Each row needs | Typical sources |
|---|---|---|
| `chatml` | `messages`: list of `{role, content}` | OpenAI chat, UltraChat, Nemotron |
| `alpaca` | `instruction`, `output`, optional `input` | Alpaca |
| `sharegpt` | `conversations`: list of `{from, value}` | ShareGPT, Vicuna, OpenHermes |
| `prompt_completion` | `prompt`, `completion` | Q&A sets |
| `dolly` | `instruction`, optional `context`, `response` | Dolly |
| `qa` | `question`, `answer`, optional `context` | SQuAD, TriviaQA |
| `scored_response` | `prompt`, `response`, `score` | Rated answers |
| `tool_calling` | `messages` with `tool_calls` and `tool` turns, plus `tools` | Glaive, xLAM, Hermes |
| `reasoning` | `messages` with `reasoning_content`, or `prompt` + `reasoning` + `answer` | OpenThoughts, R1 distills |

Different column names: `data.format_options`, for example `{prompt_field: question, completion_field: answer}` or `messages_field`.

| Option | Effect |
|---|---|
| `use_chat_template: true` | `dolly`, `qa`, `prompt_completion` use the model's chat template instead of labelled plain text |
| `min_score: 0.7` | `scored_response` keeps rows at or above the score (supervised fine-tuning, not RL) |
| `think_open`, `think_close` | Markers around reasoning (default `<think>…</think>`); use a large `seq_len` |

!!! note
    `tool_calling` needs a model whose chat template supports tools. If tool schemas differ between rows, store `tools` as JSON text. Without `val_path`, only training data is tokenised and no evaluation runs.

## Plain text

Leave out `data.format`:

```yaml
data:
  name: local
  train_path: /scratch/<project>/<username>/data/books/
  val_path:   /scratch/<project>/<username>/data/val.txt
  seq_len: 4096
  format_options:
    text_split: file       # file | paragraphs | lines
    chunk: true            # cut long examples into seq_len pieces
```

Without `chunk: true`, anything past `seq_len` is dropped. One file is read by one worker, so split very large files. Files are read as UTF-8.

## Inspect and clean

All tools read every file type above and write JSONL.

```bash
python -m bhaskera.launcher.data_tools inspect raw.parquet --format chatml --seq-len 4096
python -m bhaskera.launcher.data_tools clean   raw.parquet clean.jsonl --format chatml --mask-pii --max-tokens 4096
python -m bhaskera.launcher.data_tools clean   books/ clean.jsonl --format text --text-split paragraphs
python -m bhaskera.launcher.data_tools convert data.csv.gz data.jsonl
./submit.sh tool data_tools clean <input> <output.jsonl> --mask-pii      # as a CPU job
```

`bhaskera-data` is the same tool.

| `clean` action | Detail |
|---|---|
| Repair | Control and zero-width characters, Unicode forms, trailing spaces, blank-line runs |
| Drop | Unreadable, empty, encoding-damaged, no reply, too short or long (`--min-tokens`, `--max-tokens`, exact with `--tokenizer`) |
| Deduplicate | Case- and space-insensitive (`--keep-duplicates` to keep) |
| Mask (`--mask-pii`) | See below |

| Masked as | Matches |
|---|---|
| `[EMAIL]` | E-mail addresses |
| `[PHONE]` | International, US and Indian mobile numbers |
| `[CARD]` | Card numbers passing the Luhn check |
| `[AADHAAR]` | Aadhaar numbers passing the check digit |
| `[SSN]` | US social security numbers |
| `[IP]` | IPv4 and IPv6 |
| `[SECRET]` | `password=`, `api_key:`, `Bearer`, `sk-`, `hf_`, `AKIA` |

!!! warning
    Masking is pattern matching. It misses names and addresses and may mask version numbers that look like IPs. It reduces risk; it does not remove it.

Speed: 3.2 GB JSONL in about 12 minutes on 8 CPUs; 1.5 GB Parquet in about 6 minutes using 2 GB of memory.

## Train, validation and test

| Part | Used for |
|---|---|
| Training | Learning |
| Validation | Eval loss, best checkpoint, early stopping |
| Test | Final, unbiased score; never read during training |

Files or folders named `train`, `validation` (`valid`, `val`, `dev`) and `test` are recognised automatically. To split one set:

```bash
python -m bhaskera.launcher.data_tools split clean.jsonl --val-fraction 0.02 --test-fraction 0.02 --seed 0
# writes clean.train.jsonl, clean.val.jsonl, clean.test.jsonl
```

| Option | Effect |
|---|---|
| `--seed` | Same seed, same split |
| `--test-fraction 0` | No test file |
| `--register NAME` | Register the three parts as one dataset version |

Image class folders are split per class and written as `{"image", "label"}` lists; pictures are not copied. Dashboard: **Datasets › More › Split data**. Scoring the test part: [Test on held-out data](homepage.md#test-on-held-out-data).

## Tokenise

```bash
cp recipes/tokenize-chatml.yaml recipes/my-tokenize.yaml    # or tokenize-alpaca, -prompt-completion, -plaintext, -hf-dataset
./submit.sh tokenize recipes/my-tokenize.yaml
```

The log ends with the `tokenized_path` and `val_tokenized_path` to paste into the training recipe.

## Train on several datasets

List the tokenised folders under `data.mix`, in place of `data.tokenized_path`:

```yaml
data:
  seq_len: 4096
  mix:
    - path: /scratch/<project>/<username>/cache/chat_train
      weight: 70
    - path: /scratch/<project>/<username>/cache/medical_train
      weight: 30
  val_tokenized_path: /scratch/<project>/<username>/cache/chat_val
```

| Weights | What the model reads |
|---|---|
| Given | That share of the training rows from each dataset. A small dataset is repeated, a large one is read in part |
| Left out | Every row of every dataset once per epoch |

All folders must be tokenised with the same tokenizer and the same `seq_len`. See what a mix would read before you train:

```bash
bhaskera-data mix cache/chat_train=70 cache/medical_train=30
```

Dashboard: **Add another dataset**, under the training data in Create recipe.

## Pre-tokenised data

| Column | Content |
|---|---|
| `input_ids` | Token ids |
| `labels` | Same length; -100 is ignored |
| `attention_mask` | 1 real, 0 padding (or set `data.pack_sequences: true`) |

Rename columns with `data.column_map`. `data.seq_len` must equal the row length. Add `metadata.json` (`{"model_name": "<model folder>", "seq_len": 4096}`) so length and tokenizer are checked and the dashboard lists the folder.

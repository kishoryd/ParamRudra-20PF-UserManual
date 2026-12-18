---
icon: material/database
---

# Data Format

Tokenising reads your raw data in two steps of choice: the **file type** (how the rows are stored) and the **column layout** (`data.format`: what the columns mean). Plain text needs neither.

This page is about text. Rows with pictures, video or audio (`llava`, `caption`, `vqa`, `transcription`, `openai` layouts) and labelled pictures for
image classifiers (a JSONL of `{"image", "label"}` or a folder per class, not tokenised) are in [Multimodal](multimodal.md).

## 1. File type

Give `train_path` (and `val_path`) as a file, a folder, or a pattern such as `/data/shards/*.csv`. **One path holds one file type** (JSON lines and JSON arrays may mix); add `.gz` to any of them.

| File type | Notes |
|---|---|
| **JSONL** `.jsonl` `.ndjson` | The usual choice and the best for large data. |
| **JSON** `.json` | One row per line, or one array `[{...}]`. Both are read a row at a time, so memory stays small. |
| **CSV / TSV** `.csv` `.tsv` | Header row; every cell is text. A cell holding a list as JSON text (`messages`, `conversations`) is decoded. |
| **Parquet** `.parquet`, **Arrow / Feather** `.arrow` `.feather` | Read as they are. |
| **Plain text** `.txt` `.text` `.md` | Documents with no columns: see [Plain text](#plain-text). |
| **Hugging Face dataset on disk** (`save_to_disk` folder) | Point at one split's folder. |

## 2. Column layout: `data.format`

| `data.format` | Each row needs | Typical sources |
|---|---|---|
| `chatml` | `messages`: list of `{role, content}` | OpenAI chat files, UltraChat, Nemotron |
| `alpaca` | `instruction`, `output`, optional `input` | Alpaca |
| `sharegpt` | `conversations`: list of `{from, value}` | ShareGPT, Vicuna, OpenHermes |
| `prompt_completion` | `prompt`, `completion` | Q&A sets, OpenAI's older files |
| `dolly` | `instruction`, optional `context`, `response` | Databricks Dolly |
| `qa` | `question`, `answer`, optional `context` | SQuAD, TriviaQA |
| `scored_response` | `prompt`, `response`, `score` | Rated or reward-scored answers |
| `tool_calling` | `messages` with `tool_calls` and `tool` turns, plus `tools` | Glaive, xLAM, Hermes function calling |
| `reasoning` | `messages` with `reasoning_content`, or `prompt` + `reasoning` + `answer` | OpenThoughts, DeepSeek-R1 distills |

Other column names are set under `data.format_options`: `messages_field`, and `<name>_field` for the others (for example `{prompt_field: question, completion_field: answer}`).

!!! tip "Which to choose"
    A chat model: use a chat layout (`chatml`, `sharegpt`, `tool_calling`, `reasoning`), or add `use_chat_template: true` to `dolly`, `qa` or `prompt_completion` so the model's own chat template is used. Otherwise those three write plain labelled text (`### Instruction:`, `Question:` / `Answer:`).

!!! warning "Good to know"
    - **`scored_response`** keeps only rows with `score >= min_score` (`format_options: {min_score: 0.7}`): fine-tuning on the good answers. It is **not** reward-model training or reinforcement learning; ExaAI does neither.
    - **`tool_calling`** needs a model whose chat template supports tools (Qwen3, Llama 3.1+, Mistral and others). If tool schemas differ between rows, store `tools` as JSON text.
    - **`reasoning`** writes `<think>…</think>` before the answer (`think_open` / `think_close` change the markers). Reasoning is long: use a generous `seq_len`, since longer rows are cut.
    - **No `val_path`:** only the training data is tokenised and training runs without an evaluation set.

Verified on PARAM Rudra: the same 2,000 rows as CSV, TSV and a JSON array tokenised to identical caches; tool calling, `prompt_completion` and plain text went through a real tokenise run.

## Plain text

For books, code or articles, leave out `data.format`:

```yaml
data:
  name: local
  train_path: /scratch/<project>/<username>/data/books/      # a folder of .txt files
  val_path:   /scratch/<project>/<username>/data/val.txt
  seq_len: 4096
  format_options:
    text_split: file        # file | paragraphs | lines
    chunk: true
```

- `text_split` sets what one example is: a whole **file** (default), a **paragraph** (blank-line separated) or a **line**.
- `chunk: true` cuts each example into `seq_len` pieces ending in the end-of-text token. Without it a long example is cut after `seq_len` tokens, which for a book loses almost all of it.
- One file is read by one worker, so split a very large file. Files are read as UTF-8. These two keys go in the recipe file; Create recipe does not ask for them.

## Cleaning data of any file type

Before tokenising, look at the data and clean it. Every tool reads every file type above (and `.gz`, and a folder or pattern of files), so a Parquet or CSV file needs no conversion first. Output is JSONL, which the trainer reads too.

```bash
python -m bhaskera.launcher.data_tools inspect raw.parquet --format chatml --seq-len 4096      # what is in it, and what is wrong
python -m bhaskera.launcher.data_tools clean   raw.parquet clean.jsonl --format chatml --mask-pii --max-tokens 4096
python -m bhaskera.launcher.data_tools clean   books/ clean.jsonl --format text --text-split paragraphs        # plain text
python -m bhaskera.launcher.data_tools convert data.csv.gz data.jsonl                                           # just change the type
python -m bhaskera.launcher.data_tools split   clean.jsonl --val-fraction 0.02 --test-fraction 0.02             # train, validation and test files
```

`clean` makes one pass and says what it dropped and why:

- **repairs** the text: control and zero-width characters, odd Unicode forms, spaces at line ends, runs of blank lines;
- **drops** rows that cannot be read, are empty, have encoding damage (many `\ufffd` characters), have no reply to learn from, or are too short or too long (`--min-tokens`, `--max-tokens`; exact with `--tokenizer <model folder>`);
- **removes duplicates**, ignoring case and spacing (`--keep-duplicates` keeps them);
- **masks personal data** with `--mask-pii`: e-mail addresses, phone numbers (international, American and Indian mobile numbers, also at the end of a sentence), card numbers (only those that start like a real card and pass the Luhn check), Aadhaar numbers (they must pass their check digit), US social security numbers, IP addresses (both kinds), passwords and keys (`password=…`, `api_key: …`, `Bearer …`, `sk-…`, `hf_…`, `AKIA…`) become `[EMAIL]`, `[PHONE]`, `[CARD]`, `[AADHAAR]`, `[SSN]`, `[IP]`, `[SECRET]`. This is pattern matching: it misses names and street addresses, and a version number such as `1.22.15.159` looks like an IP address, so it lowers the risk and does not remove it. A 3.2 GB JSONL file took about 12 minutes to clean on 8 CPUs, and a 1.5 GB Parquet file about 6 minutes in 2 GB of memory (it is read in pieces). Big files can run as a job: `./submit.sh tool data_tools clean <input> <output.jsonl> --mask-pii`.

`--format` is any of the nine layouts, or `text` for plain text rows (`{"text": "..."}`). Parquet and Arrow need `pyarrow`, which the training environment has.

## Training, validation and test parts

A dataset can have three parts, and each has its own job:

| Part | What it is for |
|---|---|
| **Training** | What the model learns from. |
| **Validation** | Checked while training runs: the eval loss, which checkpoint is best, early stopping. The model never learns from it, but the choices made on it make it slightly optimistic. |
| **Test** | Held out. Training never reads it, so a score on it at the end is a fair measure of the finished model. |

ExaAI finds the parts by their names. Files or folders called `train`, `validation` (also `valid`, `val` or `dev`) and `test` are kept apart as they are, whether they come from Hugging Face, an upload or a folder you register. A dataset that ships only train and test keeps its test part as the test part; it is not used for validation.

When your data is one set, split it:

```bash
python -m bhaskera.launcher.data_tools split clean.jsonl --val-fraction 0.02 --test-fraction 0.02 --seed 0
```

This writes `clean.train.jsonl`, `clean.val.jsonl` and `clean.test.jsonl`. The same seed gives the same split every time, so a later run can be compared with an earlier one. `--test-fraction 0` makes no test file. `--register NAME` also registers the three files as one dataset version that remembers its parts. On the page the same tool is **Datasets › More › Split data**; it runs as a small CPU job and writes to `data/split/<name>/`.

A folder of pictures with one sub-folder per class (`EuroSAT/Forest/*.jpg`, `EuroSAT/River/*.jpg`) is split class by class, so every part has every class in the same proportion. The split writes lists of pictures and their labels (`{"image": ..., "label": ...}` per line); the pictures themselves are not copied or moved.

To score a finished model on the test part, see [Test on held-out data](homepage.md#test-on-held-out-data).

## Data you tokenised yourself

A folder of Parquet files with `input_ids` and `labels` (and `attention_mask`, or set `data.pack_sequences: true`) works as `data.tokenized_path`, without ExaAI's tokenise step. Rename columns with `data.column_map`. Write a `metadata.json` (`{"model_name": "<model folder>", "seq_len": 4096}`) next to the files: without it ExaAI cannot check that the length and tokenizer match, and the dashboard does not list the folder. Rows are never re-padded, so `data.seq_len` must equal their length.


Getting data in from Hugging Face, and naming and versioning it: [Downloads and Dataset Versions](downloads.md).

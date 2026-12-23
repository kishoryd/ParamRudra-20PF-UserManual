---
icon: material/cloud-download
---

# Downloads and versions

!!! tip "In plain words"
    How to copy a model or dataset from the Hugging Face website to the cluster, and how to keep track of which version of your data a run used. Unknown word? See [Words explained](glossary.md).

Get models and data from Hugging Face, and version your data so every run records exactly what it trained on.

## In a recipe

```yaml
model:
  name: Qwen/Qwen3-1.7B
data:
  name: local
  format: alpaca
  train_path: hf://tatsu-lab/alpaca      # hf://owner/name@revision pins a version
```

```mermaid
flowchart LR
    R[Recipe with<br/>HF names] --> S[submit.sh] --> D[Download to<br/>models/ and data/hf/] --> C[Resolved copy<br/>.bhaskera/resolved/] --> J[Job]
```

- Your recipe is not changed; finished downloads are not repeated.
- Splits go to `_splits/train`, `_splits/val` and `_splits/test`. With no validation split, 2% of training rows become one. A test split is passed as `data.test_path`.
- `DRY_RUN=1 ./submit.sh ...` lists what would be downloaded.

## From the terminal

```bash
python -m bhaskera.downloads preview --kind model --repo Qwen/Qwen3-14B       # size, files, licence
python -m bhaskera.downloads get --kind model   --repo Qwen/Qwen3-14B   --target /scratch/<project>/<username>/models/Qwen3-14B
python -m bhaskera.downloads get --kind dataset --repo tatsu-lab/alpaca --target /scratch/<project>/<username>/data/alpaca
```

Run `get` again to resume. Gated models (Llama) need a Hugging Face key: `huggingface-cli login`, or **Sign in** on the dashboard.

!!! info "Login node without internet"
    Downloads run over SSH on a node listed in `download_hosts` of the cluster profile (or `BHASKERA_DOWNLOAD_HOSTS`). On PARAM Rudra: login01, 02, 03, 05. The target must be on the shared file system. `HF_TOKEN` set only in your shell is not passed on; sign in once so the key is stored in a file all nodes can read.

## From the dashboard

**Models › Add model › Download from Hugging Face**, or **Datasets › Add dataset › From Hugging Face**

1. Enter the repository (for example `Qwen/Qwen3-14B`) and an optional revision.
2. Enter a writable target folder.
3. **Check size** shows size, file count, licence and gating.
4. **Download** shows progress; **Cancel** stops it; starting again resumes.

| Rule | Detail |
|---|---|
| Source | Hugging Face only |
| Size | Over 50 GB asks for confirmation; free space is checked first |
| Concurrency | One download at a time |
| Result | Models appear under *Yours* in Create recipe; datasets are registered as a version |

**Hugging Face key**: create a *read* token at huggingface.co/settings/tokens, accept the model licence, then paste it under *Hugging Face access* and press **Sign in**. It is stored in `<run folder>/.cache/huggingface/token`, readable only by you, never logged. **Sign out** deletes it.

## Dataset versions

A version is a name, a number and a content fingerprint.

```bash
python -m bhaskera.dataversions add    --name support --path /scratch/<project>/<username>/data/train.jsonl --note "first cut"
python -m bhaskera.dataversions list
python -m bhaskera.dataversions show   support
python -m bhaskera.dataversions verify support:2
python -m bhaskera.dataversions remove support:2
```

Dashboard: **Data › Register data**.

| Behaviour | Detail |
|---|---|
| Versioning | Same content keeps its version; changed content gets the next number; old versions stay |
| Status | **unchanged**, **changed** or **folder missing** (quick check); **Verify** recomputes the fingerprint |
| Run record | MLflow stores `dataset.name` and `dataset.version` |
| Changed data | Training on a registered dataset whose files changed is refused until you register a new version or restore the files |
| Parts | Train, validation and test parts are stored with row counts; the test part is never used for training |
| Delete | Removes files only if they are yours, inside the run folder and unused by another version or a running job |
| Storage | `.bhaskera/datasets.json` in the run folder; no server |

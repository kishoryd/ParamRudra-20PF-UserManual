---
icon: material/package-variant
---

# Model registry

!!! tip "In plain words"
    Give a trained model a name, so you can use `my-assistant` instead of a long run id. Each new version gets its own number. Unknown word? See [Words explained](glossary.md).

The registry gives each adapter you keep a name, versions and aliases, so you refer to `my-assistant@champion` instead of a run id. It lives in MLflow (`~/mlflow-runs`); nothing to set up.

```mermaid
flowchart LR
    R1[Run a1b2...] -->|register| V1[my-assistant v1]
    R2[Run c3d4...] -->|register| V2[my-assistant v2]
    A([alias: champion]) -.-> V2
```

## Prerequisite

Set `logging.mlflow_log_adapter: true` (default in shipped recipes). The adapter is stored in PEFT format with the run. Without it, there is nothing to register, chat with or benchmark. `logging.mlflow_register_model: <name>` registers automatically at the end of training.

## Register

```bash
python -m bhaskera.launcher.register add --run <run id> --name my-assistant --alias champion \
    --note "For support questions. Weak on legal text."
python -m bhaskera.launcher.register list
python -m bhaskera.launcher.register show my-assistant:1
python -m bhaskera.launcher.register resolve my-assistant@champion     # prints the run id
```

Dashboard: **Models › More › Register model**, or **Register** in a run's side panel.

| Concept | Meaning |
|---|---|
| Version | Each registration under a name; records run, base model, eval loss and benchmark scores |
| Alias | Your label for one version; registering again with the same alias moves it |
| Note | Your text plus base model, LoRA settings, steps, LR, batch, `seq_len`, data, results and how to load it |

## Reference by name

| Form | Selects |
|---|---|
| `my-assistant` | Newest version |
| `my-assistant:3` | Version 3 |
| `my-assistant@champion` | Version the alias points to |

Works wherever a run id is accepted:

```bash
./submit.sh serve --run my-assistant@champion
./submit.sh eval  --run my-assistant:3 --tasks my_test --save-samples
./submit.sh tool export merge --run my-assistant@champion --out exports/my-assistant
```

## Load in your own code

```python
from mlflow.tracking import MlflowClient
from peft import PeftModel
client = MlflowClient(tracking_uri="file:///home/<you>/mlflow-runs")
folder = client.download_artifacts(run_id, "adapter")     # run id from `register resolve`
model = PeftModel.from_pretrained(base_model, folder)
```

The adapter needs its base model at the recorded path.

!!! note
    On a shared account, everyone using the same `~/mlflow-runs` sees the same registry.

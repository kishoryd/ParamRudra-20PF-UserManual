---
icon: material/restart
---

# Resume a run

ExaAI saves progress in checkpoints, so a run that stops early continues from the last one.

## Checkpoints

```yaml
checkpoint:
  save_every_steps: 500      # 0 = only at the end of each epoch
  keep_last_n: 2
```

A checkpoint holds the adapter, the optimizer state and the schedule position. A checkpoint is also written when the run ends; one still being written when a job dies is ignored.

| Run type | Checkpoint size | Advice |
|---|---|---|
| LoRA | under 1 GB | Save often; pick the interval by time (200 steps × 4.7 s ≈ 16 min at risk) |
| Full fine-tuning | tens of GB | Save less often |

## Resume

```bash
./submit.sh resume --run <run id>                        # same recipe, nodes, hours; latest checkpoint
./submit.sh resume --run <run id> --step 1500            # an earlier checkpoint
./submit.sh resume --run <run id> --nodes 8 --hours 6
python -m bhaskera.launcher.resume show --run <run id>   # list checkpoints, submit nothing
```

Dashboard: **Resume** in the run's side panel. **Restart** in a job's panel starts the run over from step 0 instead; its old
checkpoints are moved to `<folder>.before-restart-<time>`, not deleted.

| Restored | Not restored |
|---|---|
| Adapter, optimizer, LR schedule, data position (exact in the first epoch; later epochs restart at the epoch start) | Random state (dropout draws differ) |

The resumed job is a new MLflow run tagged `resumed_from`; step numbers continue.

!!! tip "Change settings before resuming"
    The recipe is read again at start, so you can lower `lr`, reduce `batch_size` or raise the time limit. If you change the node count, keep the global batch (`batch_size × grad_accum × GPUs`) by adjusting `grad_accum`.

### Roll back after a loss spike

```bash
python -m bhaskera.launcher.resume show --run <run id>     # e.g. 1000, 1500, 2000
./submit.sh resume --run <run id> --step 1500
```

Later checkpoints are renamed (`rolledback-0002000`), not deleted. Raise `keep_last_n` beforehand to have more to choose from.

## Automatic recovery

```mermaid
flowchart TD
    F[Failure] --> A{Process died,<br/>node healthy?}
    A -->|yes| B[Ray restarts workers in the same job<br/>from newest checkpoint, max 2]
    A -->|no| C{Node fault?}
    C -->|yes| D[Job resubmits itself, excludes the node,<br/>resumes, max 2 in a row]
    C -->|no: OOM, disk, recipe, time limit| E[Stop with a failure summary]
```

| Setting | Effect |
|---|---|
| `--max-failures` (default 2) | In-job worker restarts (`[FailurePolicy] RETRY` in the log) |
| `BHASKERA_MAX_RESTARTS` (default 2) | Resubmissions in a row |
| `BHASKERA_AUTO_RESTART=0` | Turn resubmission off |

No further restart happens when a restarted job saved no new checkpoint. If Slurm refuses the new job, the failed job is requeued; if that is refused too, resume by hand. Tested on 5 nodes: a worker killed at step 15 resumed from step 10 and finished all 40 steps.

## Troubleshooting

| Symptom | Cause | Action |
|---|---|---|
| Failure summary names a node | Faulty node | Resume; the node is skipped |
| State `TIMEOUT` (MLflow: killed) | Time limit too short | Resume with a larger `--hours` |
| Out of memory | Batch too large | Lower `batch_size`, resume |
| Loss jumps and stays high | LR too high or bad data | Resume from before the jump with lower `lr` |
| Nothing saved | `save_every_steps: 0`, stopped mid-epoch | Set it and submit again |
| Cannot resume | Job still running, no checkpoint, recipe deleted, or Slurm forgot the job | Read the reason shown |
| Checkpoints not found | Relative `checkpoint.save_dir` | Submit from the original folder, or use absolute paths |

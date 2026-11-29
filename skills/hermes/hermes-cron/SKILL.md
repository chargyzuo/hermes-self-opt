---
name: hermes-cron
description: "Manage, troubleshoot, and debug Hermes cron jobs — creation, configuration, the config drift guard, provider/model pinning, and common failure modes."
version: 1.0.0
author: Hermes Agent
platforms: [macos, linux, windows]
metadata:
  hermes:
    tags: [hermes, cron, scheduler, jobs, troubleshooting]
    related_skills: [hermes-agent]
---

# Hermes Cron Jobs

## Overview

Hermes supports scheduled jobs (cron) that run on a timer — periodic vocabulary reviews, report generation, data collection, or any agent-driven task. The scheduler runs inside the Hermes process (CLI or gateway). **CLI cron stops when the process exits**; always-on cron needs the gateway running as a service (`hermes gateway install && hermes gateway start`).

## CLI Reference

```bash
hermes cron list              # List jobs (--all for disabled)
hermes cron create SCHED      # Create: '30m', 'every 2h', '0 9 * * *'
hermes cron edit ID           # Edit schedule, prompt, delivery, skills, script
hermes cron pause ID          # Pause without deleting
hermes cron resume ID         # Resume a paused job
hermes cron run ID            # Trigger on next scheduler tick
hermes cron remove ID         # Delete a job
hermes cron status            # Scheduler health
hermes cron tick              # Run ALL due jobs immediately, then exit
```

### `hermes cron edit` options

```
--schedule SCHEDULE        New schedule string
--prompt PROMPT           New task instruction
--name NAME               Rename the job
--deliver DELIVER         Change delivery target
--repeat REPEAT           New repeat count
--skill SKILLS            Replace all skills (repeatable)
--add-skill ADD_SKILLS    Append a skill (repeatable)
--remove-skill REMOVE     Remove a skill (repeatable)
--clear-skills            Remove all skills
--script SCRIPT           Path to a script under ~/.hermes/scripts/
--no-agent / --agent      Toggle no-agent mode
--workdir WORKDIR         Set working directory
```

**NOTE:** `--provider` and `--model` flags are NOT exposed in the CLI. See the **Config Drift Guard** section below for how to pin these.

## Config Drift Guard (#44585)

### What It Is

Hermes snapshots the **global** `provider` and `model` values at job creation time into `provider_snapshot` and `model_snapshot`. On each tick, if:

1. The job has a **non-empty snapshot** (meaning the global config was resolvable at creation time), AND
2. The job has **no explicit `provider` or `model`** set (it's **unpinned**), AND
3. The **current global config differs** from the snapshot

...then Hermes **skips the run entirely** with a `RuntimeError` and delivers a loud actionable alert. **No inference call is made.** This prevents unintended spend when the global model/provider changes silently (e.g., switching from pro to flash tier, changing providers).

### How to Fix

Two options:

**A) Update to current config (recommended)** — pin explicit provider/model matching the current global defaults:

```python
from cron.jobs import update_job
result = update_job('<job_id>', {
    'provider': 'deepseek',
    'model': 'deepseek-v4-flash',   # current model
})
```

**B) Pin the original values** — preserve the creation-time config:

```python
# Read snapshot values first
for j in load_jobs():
    if j['id'] == '<job_id>':
        snap_provider = j.get('provider_snapshot')
        snap_model = j.get('model_snapshot')
        break
result = update_job('<job_id>', {
    'provider': snap_provider,
    'model': snap_model,
})
```

### How It Works Internally

When `update_job()` receives `provider` and/or `model` in the updates dict, the `_normalized_inference_axes()` comparison detects the change and recalculates `provider_snapshot` / `model_snapshot` via `_compute_provider_model_snapshots()`. The guard only fires when `provider_snapshot` is non-empty AND `provider` is falsy — setting an explicit value clears the snapshot and bypasses the check.

### Pitfalls

- **`hermes cron edit` has no `--provider`/`--model` flags.** You must use Python API (`cron.jobs.update_job()`) or modify the state DB directly.
- **Old error persists** in the `last_error` field even after fixing. Clear it explicitly:
  ```python
  update_job('<job_id>', {'last_error': None, 'last_status': None})
  ```
- **`hermes cron run <id>`** triggers the job on the **next scheduler tick**, not immediately. For instant execution, use `hermes cron tick`.
- **CLI cron dies with the process.** Jobs only run while the Hermes CLI/gateway is alive. For always-on scheduling, run the gateway as a systemd/launchd service.
- **Pre-existing jobs** (created before the drift guard was added) have empty snapshots — the guard never engages for them.

## Common Failure Patterns

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Job skipped, "config drift" error | Global model/provider changed, job is unpinned | Pin provider/model explicitly (see above) |
| Job never fires | CLI exited, process killed | Run gateway as service |
| Job runs but produces no output | `no_agent=true` script mode has no LLM call | Check script path, or switch to agent mode |
| "No updates provided" | `hermes cron edit` needs at least one `--` flag | Pass `--schedule`, `--skill`, etc. |
| Delivery not working | Gateway not running, or `deliver` target misconfigured | Check `hermes gateway status` |

## Verification

After fixing a cron job, verify with:

```bash
hermes cron list              # Clean display, no old errors
hermes cron tick              # Force-run due jobs (if past due)
```

Or check the Python API:

```python
from cron.jobs import load_jobs
for j in load_jobs():
    if j['id'] == '<job_id>':
        print('provider:', j.get('provider'))
        print('model:', j.get('model'))
        print('provider_snapshot:', j.get('provider_snapshot'))  # should be None
        print('last_error:', j.get('last_error'))
```

# Config Drift Guard — Debugging Walkthrough

## The Error

```
RuntimeError: Skipped to prevent unintended spend: global inference config drifted since this job was created (model 'deepseek-v4-pro' -> 'deepseek-v4-flash'), and this job is unpinned. No inference call was made.
```

Displayed in `hermes cron list` under the job's `Last run` → `error:` field.

## Root Cause

The job was created when the global model was `deepseek-v4-pro` (provider `deepseek`). Hermes snapshots these values at creation time into `provider_snapshot` and `model_snapshot`. Later, the global config was changed to `deepseek-v4-flash`. Since the job had no explicit `provider`/`model` set (it was "unpinned"), the config drift guard (#44585) blocked execution to prevent unexpected charges.

## Diagnosis Steps

### 1. Check the job's state via Python API

```python
import sys
sys.path.insert(0, '/Users/bytedance/.hermes/hermes-agent')
from cron.jobs import load_jobs

for j in load_jobs():
    if j['id'] == '<job_id>':
        print('provider:', j.get('provider'))                 # None = unpinned
        print('provider_snapshot:', j.get('provider_snapshot')) # e.g. 'deepseek'
        print('model:', j.get('model'))                       # None = unpinned
        print('model_snapshot:', j.get('model_snapshot'))       # e.g. 'deepseek-v4-pro'
```

When `provider_snapshot` is non-empty AND `provider` is None/empty, the guard is active.

### 2. Fix by pinning explicitly

```python
from cron.jobs import update_job

# Option A: Update to current config
result = update_job('caf3d01a8164', {
    'provider': 'deepseek',
    'model': 'deepseek-v4-flash',
})

# Option B: Pin the original values (from snapshots)
result = update_job('caf3d01a8164', {
    'provider': 'deepseek',
    'model': 'deepseek-v4-pro',
})

# Optionally clear old error state
update_job('caf3d01a8164', {'last_error': None, 'last_status': None})
```

### 3. Verify fix

```python
for j in load_jobs():
    if j['id'] == 'caf3d01a8164':
        print('provider:', repr(j.get('provider')))          # 'deepseek'
        print('model:', repr(j.get('model')))                # 'deepseek-v4-flash'
        print('provider_snapshot:', repr(j.get('provider_snapshot')))  # None
        print('model_snapshot:', repr(j.get('model_snapshot')))        # None
        print('last_error:', repr(j.get('last_error')))      # None (if cleared)
```

## Guard Logic (from `cron/scheduler.py`)

```python
_provider_snapshot = (job.get("provider_snapshot") or "").strip().lower()
if _provider_snapshot and not (job.get("provider") or "").strip():
    _current_provider = str(runtime.get("provider") or "").strip().lower()
    if _current_provider and _current_provider != _provider_snapshot:
        _drift.append(f"provider '{_provider_snapshot}' -> '{_current_provider}'")

_model_snapshot = (job.get("model_snapshot") or "").strip().lower()
if _model_snapshot and not (job.get("model") or "").strip():
    _current_model = str(model or "").strip().lower()
    if _current_model and _current_model != _model_snapshot:
        _drift.append(f"model '{_model_snapshot}' -> '{_current_model}'")
```

## Snapshot Update Logic (from `cron/jobs.py`)

When `update_job()` receives changes to `provider`, `model`, `base_url`, or `no_agent`:

```python
if inference_fields_changed:
    provider_snapshot, model_snapshot = _compute_provider_model_snapshots(
        provider=updated.get("provider"),
        model=updated.get("model"),
        base_url=updated.get("base_url"),
        no_agent=updated.get("no_agent"),
    )
    updated["provider_snapshot"] = provider_snapshot
    updated["model_snapshot"] = model_snapshot
```

The key insight: **setting explicit provider/model clears the snapshots to None**, which makes the guard skip its check entirely (the guard only activates when `provider_snapshot` is non-empty AND `provider` is empty).

## References

- Hermes source: `cron/scheduler.py` (~line 2720-2759)
- Hermes source: `cron/jobs.py` (~line 1089-1158, `update_job()`)
- GitHub issue #44585 (config drift guard)

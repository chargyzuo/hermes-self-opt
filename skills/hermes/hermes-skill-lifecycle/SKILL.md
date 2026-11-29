---
name: hermes-skill-lifecycle
description: "Use when the user asks about how skills are auto-generated, the curator system, skill lifecycle states, or how to manage the skill library for Hermes Agent. Covers prompt-driven creation vs background curator maintenance, agent-created vs bundled vs hub-installed distinctions, pinning/archiving, and skill lifecycle management."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [hermes, curator, skill-lifecycle, auto-generation, skill-management]
    related_skills: [hermes-agent, hermes-prompt-optimization]
---

# Hermes Skill Lifecycle Management

Skills in Hermes follow a structured lifecycle: creation (auto or manual), active use, possible staleness, and archival. This skill covers the **three mechanisms of auto-skill generation**, the **curator system** that maintains agent-created skills, and how to manage the skill library effectively.

## Architecture Overview

### Three Tiers of Auto-Generated Skills

| Mechanism | Driver | What it does | When |
|-----------|--------|--------------|------|
| **Prompt-guided creation** | The system prompt (hardcoded instruction) | Agent proactively offers to save a workflow as skill after complex tasks | During conversation, after 5+ tool calls / complex task resolution |
| **Background self-improvement review** | `agent/background_review.py` fork | Post-turn fork replays conversation and autonomously decides whether to save/update skills or memory | After **every** conversation turn (forked, non-blocking) |
| **Curator background maintenance** | `agent/curator.py` fork | Reviews agent-created skills periodically; marks stale, archives old, can patch/consolidate | Every `interval_hours` (default 7d) when idle ≥ `min_idle_hours` (default 2h) |

### Skill Origin Classification

Skills are classified into three mutually exclusive categories:

| Category | Created by | Editable? | Curator scope? |
|----------|-----------|-----------|----------------|
| **Bundled** | Shipped with Hermes in `skills/<category>/<name>/SKILL.md` | ❌ Read-only | ❌ No (unless `curator.prune_builtins` enabled) |
| **Hub-installed** | Installed via `hermes skills install` from the Skills Hub | ❌ Read-only | ❌ Never |
| **Agent-created** | Created via `skill_manage(action='create')` (either by the agent during conversation, or by a previous curator consolidation pass) | ✅ Full edit | ✅ Yes |

Protected built-in skills are never touched even if `prune_builtins` is enabled (e.g., load-bearing UX skills).

**Detection logic** (in `tools/skill_usage.py::is_agent_created()`):
1. If skill name is in bundled manifest OR hub-installed manifest → NOT agent-created
2. If skill directory is in `~/.hermes/skills/` (user-local) AND not in either manifest → agent-created
3. Skills in `skills.external_dirs` are treated as read-only

## Prompt-Guided Skill Creation (the conversation mechanism)

### How it works

The system prompt (`agent/prompt_builder.py`) includes the instruction:

> *"After difficult/iterative tasks, offer to save as a skill. If a skill you loaded was missing steps, had wrong commands, or needed pitfalls you discovered, update it before finishing."*

This means the agent (you) proactively proposes saving a skill when:
- A complex task required 5+ tool calls
- A tricky error was overcome
- A non-trivial workflow was discovered
- The user corrected an approach that should be remembered
- A loaded skill was found to be outdated or incomplete

### Process flow

1. Agent detects a valuable workflow was completed
2. Agent uses `clarify()` to ask user whether to save as a skill
3. User approves → agent uses `skill_manage(action='create', ...)` to write the skill
4. A `created_by: "agent"` provenance is implied (no explicit field, but distinguished by being absent from bundled/hub manifests)

### What NOT to create skills for

Per the system prompt guidance:
- Environment-dependent failures (missing binaries, unconfigured credentials, uninstalled packages)
- Negative claims about tools ("X tool is broken") — capture the fix, not the refusal
- Session-specific transient errors that resolved
- One-off task narratives (e.g., "summarize today's market")
- Anything that will be stale within 7 days

## Background Self-Improvement Review (per-turn fork)

### What it is

The background review is a **post-turn fork** implemented in `agent/background_review.py`. After every conversation turn, `AIAgent.run_conversation` calls `spawn_background_review_thread()` which fires a daemon thread that:

1. Forks the agent with the current conversation snapshot
2. Replays the snapshot through a forked AIAgent
3. Asks itself: *"Should any skill or memory be saved or updated based on this turn?"*
4. Writes directly to memory + skill stores

The main conversation and its prompt cache are **never touched**.

### Tool whitelist

The fork runs with a **strict tool whitelist** limited to memory and skill management tools only. All other tools are denied at runtime — it cannot execute code, browse the web, or modify files.

### Model selection

| Scenario | Cache behavior | Cost |
|----------|----------------|------|
| Main model (default, `auto`) | Reuses parent's warm prompt cache → full replay is cheap cache reads | Low |
| Different model (via `auxiliary.background_review.*`) | Cannot reuse parent's cache; fork is cold → replays a compact DIGEST instead of full transcript to minimise cold-written tokens | Configurable |

### Configuration

In `~/.hermes/config.yaml`:

```yaml
auxiliary:
  background_review:
    provider: auto       # "auto" = inherit parent's model; or set a concrete provider
    model: auto          # e.g. "deepseek/deepseek-chat" for a cheaper model
    base_url: ""         # optional, for custom endpoints
    api_key: ""          # optional, overrides the provider's default key
```

### Provenance

Skills created by the background review fork are tagged with `created_by: "background_review"` provenance (via `tools/skill_provenance.py`). This distinguishes them from:
- **Foreground agent-created skills** — user-approved via `clarify()` during conversation
- **User-created skills** — manually written by the user
- **Bundled/hub skills** — shipped or installed from catalog

The provenance is used by the curator to determine which skills are eligible for lifecycle transitions.

### Design invariants

1. **Non-blocking** — the fork runs as a daemon thread; the main session continues immediately
2. **No prompt cache invalidation** — never touches the main session's system prompt or message history
3. **Ephemeral fork** — if the parent process exits, the fork dies with it (daemon thread)
4. **Best-effort** — failures are logged but never raised to the main session
5. **Compact digest on cold fork** — when routed to a different model, replays a digest instead of the full transcript to avoid cold-writing thousands of tokens

---

## The Curator (periodic background maintenance)

### What it is

The curator is an auxiliary-model task in `agent/curator.py` that **periodically reviews agent-created skills**. It runs inactivity-triggered (not a cron daemon): when the main agent session finishes and the system has been idle for `min_idle_hours`, `maybe_run_curator()` spawns a forked AIAgent to do the review.

### Curator Responsibilities

| Operation | Description | Default threshold |
|-----------|-------------|-------------------|
| **Stale marking** | Mark skills with no recent activity as stale | 30 days unused |
| **Archive** | Move stale skills to archive (recoverable) | 90 days unused |
| **Consolidation** | Merge related narrow skills into umbrella skills (LLM-powered) | OFF by default (`consolidate: false`) |
| **Patch** | Update skill descriptions or content that became inaccurate | On review |
| **Pin bypass** | Pinned skills are exempt from ALL auto-transitions | Manual pin |

### Configuration

In `~/.hermes/config.yaml`:

```yaml
curator:
  enabled: true                # master switch
  interval_hours: 168          # 7 days between checks
  min_idle_hours: 2            # minimum agent idle time before curator runs
  stale_after_days: 30         # mark as stale after N days without activity
  archive_after_days: 90       # archive (recoverable) after N days stale
  consolidate: false           # LLM merge pass — off by default (cost + opinionated)
```

### interval_hours vs min_idle_hours — two serial gates

These are **serial conditions**, not alternatives. Both must pass:

```python
def maybe_run_curator(idle_for_seconds):
    # Gate 1: calendar frequency
    if not should_run_now():            # interval_hours elapsed?
        return None
    # Gate 2: idle time
    if idle_for_seconds < min_idle_s:   # idle long enough?
        return None
    return run_curator_review()
```

- **`interval_hours`** — how long since the last curator run (checked in `should_run_now()`, purely calendar-based)
- **`min_idle_hours`** — how long the agent has been continuously idle (checked at the call site where idle duration is known)

| Scenario | interval_hours | min_idle_hours | Result |
|----------|---------------|----------------|--------|
| Last run 3 days ago | ❌ Not yet 7d | — | **Skipped** |
| Last run 8 days ago, just finished a session | ✅ | ❌ Idle < 2h | **Skipped** |
| Last run 8 days ago, idle 3h | ✅ | ✅ | **Runs** |
| `hermes curator run` (manual) | **Bypassed** | **Bypassed** | **Runs immediately** |

### Invariants (strict rules)

1. **Only touches agent-created skills** — never bundled, hub-installed, or external-dir skills
2. **Never deletes** — max destructive action is archive (recoverable)
3. **Pinned skills bypass ALL auto-transitions** — pin, stale marking, and archive
4. **Uses the auxiliary LLM client** — never touches the main session's prompt cache
5. **Backed up before any change** — a pre-run tar.gz is created

### CLI / Slash Commands

```bash
hermes curator status          # Show state, last run, pinned skills, activity stats
hermes curator run             # Trigger a curator review pass now
hermes curator pause           # Pause automatic curator runs
hermes curator resume          # Resume automatic curator runs
hermes curator pin NAME        # Protect a skill from auto-transitions
hermes curator unpin NAME      # Remove pin protection
hermes curator archive NAME    # Manually archive a skill (recoverable)
hermes curator restore NAME    # Restore from archive
hermes curator prune           # Purge archived skills older than threshold
hermes curator backup          # Create a manual backup
hermes curator rollback        # Restore from last backup
```

Slash commands in session: `/curator status`, `/curator pin <name>`, etc.

### Telemetry & Usage Tracking

Sidecar file: `~/.hermes/skills/.usage.json`

Per-skill fields tracked:
- `use_count` — times the skill tool was invoked
- `view_count` — times `skill_view()` was called
- `patch_count` — times `skill_manage(action='patch')` was called
- `last_activity_at` — timestamp of last activity
- `state` — `active`, `stale`, or `archived`
- `pinned` — boolean

### Safety: Backup

Before any destructive curator pass, a full backup is created at `~/.hermes/skills/.curator-backups/` as tar.gz. Can be restored via `hermes curator rollback` or manually.

## Skill Lifecycle States

```
Created (agent-created) → Active (in use) → Stale (30d no activity) → Archived (90d) [recoverable]
                            ↑                            |
                            └────── (reuse resets timer) ──┘
```

- **Pinned** skills are frozen in their current state and never transition
- **Archived** skills are recoverable via `hermes curator restore`
- **Active** skills with regular use stay active indefinitely

## Managing the Skill Library

### View installed skills

```bash
hermes skills list              # List all installed skills
hermes skills config            # Enable/disable skills per platform
```

### Platform-specific disable (reduce prompt size)

```yaml
# In config.yaml
skills:
  platform_disabled:
    cli:
      - rarely-used-skill-name
      - another-rarely-used-skill
```

Skills disabled for a platform are **removed from the skills index** in the system prompt, saving 100-500 chars per skill.

### View agent-created skills

```bash
hermes curator status    # Shows agent-created count, pinned skills, activity stats
```

### Check for stale disabled entries

When skills are renamed or removed from disk, old names stay in `platform_disabled` (harmless but misleading). Audit:

```bash
find -L ~/.hermes/skills -name "SKILL.md" \
  | while read f; do basename "$(dirname "$f")"; done \
  | sort > /tmp/skill_dirs.txt
```

Cross-reference against the disabled list in `config.yaml`.

## Common Pitfalls

1. **Bundled/hub skills cannot be edited or deleted** — `skill_manage` will refuse. Only agent-created skills (in `~/.hermes/skills/`) are mutable.
2. **Consolidation is OFF by default** — the LLM merge pass costs tokens and is opinionated. Enable via `curator.consolidate: true` if desired.
3. **Curator only runs when agent is idle** — not a cron daemon. For always-on environments, the gateway must run as a service.
4. **Pin protects from deletion/archive BUT NOT from patches** — pinned skills can still be improved via `skill_manage(action='patch')` or curator patches.
5. **Skills directory may be a symlink** — use `find -L` to traverse; plain `find` returns zero results.
6. **Naming collisions** — if two skills share the same frontmatter `name:`, `skill_view()` fails with ambiguity. Rare but possible.
7. **Zero-activity skills are not removed** — the curator only archives them after 90 days. Manual disable is faster.
8. **Curator never deletes** — even `prune` only removes archived skills beyond the threshold. Original creation is always recoverable from backup.
9. **Background review runs after EVERY turn, not periodically** — don't confuse it with the curator. The background review (`agent/background_review.py`) creates/updates skills in real-time after each conversation turn. The curator (`agent/curator.py`) only runs periodically (default 7 days) and does maintenance on existing skills.
10. **Background review runs on main model by default** — it reuses the parent's warm prompt cache so full replays are cheap. Only switch to a cheaper auxiliary model if you explicitly configure `auxiliary.background_review.*`.
11. **Different provenance per creation path** — skills created by background_review carry different provenance (see `tools/skill_provenance.py`) than foreground-creations. The curator treats them the same, but the distinction helps debug which mechanism created what.
12. **Stale ≠ invisible in new sessions** — a skill marked `stale` (`.usage.json` state = `"stale"`) still appears in the system prompt's `<available_skills>` index at session start. `build_skills_system_prompt()` scans the filesystem and does NOT check `.usage.json` state. Only **archived** skills are excluded — their directory is physically moved from `~/.hermes/skills/<skill>/` to `~/.hermes/skills/.archive/<skill>/`, so the filesystem scan cannot find them. If you want to remove a skill from the prompt, use `platform_disabled` in config.yaml or archive it manually — stale marking alone does nothing for prompt size.

## Verification Checklist

- [ ] `hermes curator status` — confirm curator is ENABLED and shows expected state
- [ ] `hermes curator pin <name>` — protects critical skills from auto-archive
- [ ] `hermes skills list` — verify all expected skills are present
- [ ] For prompt-size issues, check `platform_disabled` in config.yaml
- [ ] After creating a new skill, verify it appears in a new session (`/reset` or fresh `hermes`)

## References

- `hermes-agent` bundled skill (see the Curator section in skill_view(name='hermes-agent'))
- `hermes-prompt-optimization` skill — for prompt-size reduction strategies that complement skill management
- `references/skills-prompt-composition.md` — exact structure of `build_skills_system_prompt()`, including filtering rules, rendering per category, and caching strategy
- Curator source: `agent/curator.py` (full implementation)
- Background review source: `agent/background_review.py` (post-turn fork, real-time skill/memory creation)
- Skill provenance: `tools/skill_provenance.py` (distinguishes background_review vs foreground vs user-created skills)
- Skill origin detection: `tools/skill_usage.py` (is_agent_created, is_bundled, is_hub_installed)
- Skill authoring guide: hermes-agent skill → references/skill-authoring.md

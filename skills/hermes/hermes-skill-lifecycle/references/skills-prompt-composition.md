# Skills Prompt Composition (`build_skills_system_prompt`)

When a new session starts, the skills section of the system prompt is built by `agent/prompt_builder.py::build_skills_system_prompt()`. This file documents the exact structure.

## Overall Structure

```
## Skills (mandatory)
<fixed intro paragraph (~800 chars)>

<available_skills>
  <category-name>:
    - <skill-name>: <description>
    - <another-skill>: <description>
  <another-category>:
    - <yet-another>: <description>
</available_skills>

Only proceed without loading a skill if genuinely none are relevant to the task.
[optional demotion note if compact_categories active]
```

## Filtering — which skills appear

Skills are **excluded** from the index when any of these conditions are met:

| Condition | How checked | Notes |
|-----------|-------------|-------|
| Platform mismatch | `skill_matches_platform(entry["platforms"])` | SKILL.md frontmatter `platforms:` field |
| Disabled list | `name in disabled` or `frontmatter_name in disabled` | From `skills.platform_disabled.<platform>` in config.yaml |
| Tool/condition mismatch | `_skill_should_show(entry["conditions"], available_tools, available_toolsets)` | SKILL.md `conditions:` field |
| External dir duplicate | Name already seen in local `~/.hermes/skills/` | Local takes precedence |
| **Archived** | File moved to `.archive/<skill>/` | Not a code check — filesystem scan simply doesn't find it |

**NOT filtered** (important):
- **Stale state** (`.usage.json` state=`"stale"`) — `build_skills_system_prompt()` reads the filesystem, not `.usage.json`
- **Source** — bundled, hub-installed, and agent-created all appear. There is no differentiation in the index.

## Rendering per category

### Normal categories
```
  <category>:
    - <skill-name>: <description>
```

### Demoted categories (compact_categories / coding posture)
```
  <category> [names only]: skill-a, skill-b, skill-c
```
Description is dropped. A footer note explains: `(Categories marked [names only] are outside the current coding context…)`. Skills are still loadable via `skill_view(name)`.

### Categories with DESCRIPTION.md
If a `DESCRIPTION.md` exists in the category directory with `description:` frontmatter, it's rendered as:
```
  <category>: <category description>
    - <skill>: <desc>
```

## Caching

Two-layer cache to avoid re-scanning on every session start:

1. **In-process LRU**: keyed by `(skills_dir, tools, toolsets, platform, disabled_list, compact_categories)`. Survives multiple sessions within same process.
2. **Disk snapshot**: `~/.hermes/skills/.skills_prompt_snapshot.json`. Validated by mtime/size manifest. Survives process restarts.

Cold path (both cache miss): full filesystem scan of all SKILL.md files + writes new snapshot.

## Source code reference

- Entry point: `agent/prompt_builder.py::build_skills_system_prompt()` (line ~1417)
- Skill file parsing: `_parse_skill_file()` (extracts frontmatter name, description, platforms, conditions)
- Snapshot building: `_build_snapshot_entry()` and `_build_skills_manifest()`
- Category DESCRIPTION.md: read from `DESCRIPTION.md` files alongside SKILL.md
- External dirs: scanned directly (no snapshot caching), local names take priority

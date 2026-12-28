# SOLIDWORKS Custom Properties Bulk Standardizer & PDM Tag Sync

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**SOLIDWORKS CAD** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Legacy CAD libraries have inconsistent property keys ('Part No', 'PartNumber', 'PN') that break title-block linking and PDM indexing.

## Engineering Context
Normalizes custom property schemas across configuration-specific and document-level tabs with dry-run diff previews.

Key integrated APIs and concepts:
- `CustomPropertyManager`
- `GetNames`
- `Add3`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/solidworks-custom-properties-sync/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/sync_custom_properties.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (CustomPropertyManager, GetNames)"]
    M --> O["Structured Artifacts (property_sync_diff.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/solidworks-custom-properties-sync` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/solidworks-custom-properties-sync ~/.gemini/antigravity/skills/solidworks-custom-properties-sync
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/solidworks-custom-properties-sync .claude/skills/solidworks-custom-properties-sync
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/solidworks-custom-properties-sync ~/.codex/skills/solidworks-custom-properties-sync
```

## Usage Example

```bash
python .agents/skills/solidworks-custom-properties-sync/scripts/sync_custom_properties.py --input .agents/skills/solidworks-custom-properties-sync/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/solidworks-custom-properties-sync/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/solidworks-custom-properties-sync/scripts/sync_custom_properties.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/solidworks-custom-properties-sync/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/solidworks-custom-properties-sync/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).

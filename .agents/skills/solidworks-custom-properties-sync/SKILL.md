---
name: solidworks-custom-properties-sync
description: "SOLIDWORKS Custom Properties Bulk Standardizer & PDM Tag Sync. Use when the user asks to automate solidworks custom properties bulk standardizer & pdm tag sync, run solidworks cad workflows (CustomPropertyManager, GetNames, Add3), or generate validated engineering outputs (property_sync_diff.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: solidworks_cad
  author: hmp30072003-byte
  version: "1.0.0"
---

# SOLIDWORKS Custom Properties Bulk Standardizer & PDM Tag Sync

## Purpose
Legacy CAD libraries have inconsistent property keys ('Part No', 'PartNumber', 'PN') that break title-block linking and PDM indexing.

## Engineering Context
Normalizes custom property schemas across configuration-specific and document-level tabs with dry-run diff previews.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `sync_custom_properties.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/sync_custom_properties.py`

| Flag | Description |
| --- | --- |
| `--docs-json` | CLI parameter for `sync_custom_properties.py` |
| `--schema-map` | CLI parameter for `sync_custom_properties.py` |
| `--dry-run` | CLI parameter for `sync_custom_properties.py` |
| `--output` | CLI parameter for `sync_custom_properties.py` |

Example invocation:
```bash
python .agents/skills/solidworks-custom-properties-sync/scripts/sync_custom_properties.py --input .agents/skills/solidworks-custom-properties-sync/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `property_sync_diff.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.

# Prompt Walkthrough: SOLIDWORKS Custom Properties Bulk Standardizer & PDM Tag Sync

## Example User Prompt
> "Use `solidworks-custom-properties-sync` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `solidworks-custom-properties-sync` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/solidworks-custom-properties-sync/scripts/sync_custom_properties.py --input .agents/skills/solidworks-custom-properties-sync/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.

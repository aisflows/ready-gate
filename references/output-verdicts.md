# Output Verdicts

## Product Verdicts

Use:

- `PASS`
- `PASS_WITH_RISKS`
- `PASS_WITH_GAPS`
- `BLOCKED`
- `NOT_DEEP_ENOUGH`
- `REWORK`

Always split:

```text
development baseline verdict:
release verdict:
```

## Skill/Method Verdicts

Use when the audit method itself is being tested:

- `PASS`
- `PASS_WITH_LIMITS`
- `PASS_WITH_EVIDENCE_GAP`
- `REWORK`
- `REWORK_TEST_INVALID`

## Required Downgrades

Downgrade when:

- evidence paths are missing;
- active/runtime/package sync is claimed without proof;
- private material is treated as public without evidence;
- old reports are reused without stale reconciliation;
- a timeout may be caused by the harness;
- a weak model needs hidden user-provided scaffolding;
- release and development baseline are collapsed into one verdict.

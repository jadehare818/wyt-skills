# Research artifacts and schemas

Use these structures in chat and, when persistent files are available, save them in a project directory.

## Project files

```text
learning-project/
├── 00-brief.md
├── 01-learning-map.md
├── 02-research-plan.md
├── 03-source-ledger.md
├── 04-evidence-matrix.md
├── 05-research-summary.md
├── 06-final-outline.md
├── 07-learning-guide.md
├── 08-source-audit.md
└── project-state.json
```

Do not create empty placeholder files. Create or update each artifact when its phase is reached.

## Brief

```yaml
topic: exact confirmed meaning
audience:
  role: ...
  current_level: ...
learning_goal: ...
depth: quick | systematic | deep-dive
estimated_time: ...
technology_version: ...
language: ...
practice_environment: ...
include: []
exclude: []
output_format: [markdown]
assumptions: []
```

## Learning map

Include:

1. observable learning outcomes;
2. audience and prerequisites;
3. concepts and modules;
4. dependency order, expressed as `A → B → C` when useful;
5. application and practice targets;
6. misconceptions and likely failure modes;
7. boundaries and exclusions.

## Research plan

For each module, specify:

| Module | Research questions | Preferred source types | Evidence threshold | Risks |
|---|---|---|---|---|

Also state target version, date range, likely authoritative sites or organizations, anticipated disputes, and stopping conditions.

## Source ledger

| ID | Title | URL | Author or institution | Published/updated | Accessed | Level | Confidence | Version | Supports | Limitations |
|---|---|---|---|---|---|---|---|---|---|---|

Use stable IDs such as `S01`, `S02`, and reference them from the evidence matrix.

## Claim-evidence matrix

| Claim ID | Claim | Type | Importance | Primary evidence | Supporting evidence | Confidence | Version/scope | Status | Notes |
|---|---|---|---|---|---|---|---|---|---|

Allowed statuses:

- verified;
- partially verified;
- disputed;
- version-dependent;
- context-dependent;
- insufficient evidence;
- rejected.

## Research summary

Use these sections:

1. scope actually researched;
2. key findings grouped by module;
3. concept and mechanism relationships;
4. version and freshness findings;
5. engineering-practice findings;
6. source-quality distribution and critical-claim coverage;
7. conflicts and uncertainty;
8. research gaps;
9. changes recommended to the initial learning map.

## Final outline

For every chapter include:

- chapter title;
- learning purpose;
- concepts and claims covered;
- planned example or demonstration;
- common misconceptions;
- exercise or self-check;
- principal evidence IDs;
- version or uncertainty notes.

## Project state

```json
{
  "topic": "confirmed topic",
  "mode": "systematic-learning",
  "phase": "awaiting_plan_approval",
  "checkpoint_a": "pending",
  "checkpoint_b": "not_reached",
  "technology_version": "...",
  "research_cutoff_date": null,
  "updated_at": "ISO-8601 timestamp"
}
```

Use one of these phases:

- `resolving_question`
- `routing_mode`
- `deciding_research`
- `answering`
- `capturing_intent`
- `planning`
- `awaiting_plan_approval`
- `researching`
- `awaiting_research_approval`
- `writing`
- `verifying`
- `complete`

Persisting state is helpful for resumability, but the conversational pause is still mandatory. A state file never substitutes for user approval.

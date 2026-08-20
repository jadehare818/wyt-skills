---
name: technical-learning-builder
description: Answer technical questions and create systematic, evidence-backed learning materials for internal employees. Use whenever a user asks a technical knowledge question or wants to learn, understand, study, or master a technical topic.
---

# Technical Learning Builder

Handle technical knowledge needs at two scales: answer a focused question quickly, or turn a broad learning goal into a traceable and teachable internal learning document.

## Core principles

- Clarify the user's actual question before answering or planning.
- Match the process and answer length to the user's intent; do not force a focused question through a curriculum workflow.
- Decide whether internet research is needed from freshness, version dependence, risk, requested citations, and uncertainty.
- When research is used, treat important claims as evidence-backed statements traceable to suitable sources.
- Judge authority in relation to the claim: a source can be authoritative for one claim and unsuitable for another.
- Separate normative facts, research findings, industry consensus, engineering advice, experience, disputes, and uncertainty.
- In systematic-learning mode, teach in prerequisite order and never pass either approval checkpoint without explicit user confirmation.

## Required workflow

Read `references/workflow-and-checkpoints.md` before starting. Always follow this order:

1. confirm what the user is actually asking and remove material ambiguity;
2. choose `quick-answer` or `systematic-learning` mode;
3. follow only the selected mode's workflow.

### Step 1: Confirm the question and remove ambiguity

Inspect terms in context. If an acronym, product name, overloaded phrase, version, or scope has multiple plausible meanings that would change the answer, ask one focused clarification and stop.

Offer likely interpretations when useful, but do not invent expansions. A small lookup is allowed only to identify plausible meanings. Do not begin substantive research or answer a guessed interpretation before the user confirms it.

If the question is already clear, proceed without asking the user to reconfirm a paraphrase.

### Step 2: Select the mode

Choose **quick-answer** when the user asks a concrete, bounded question and appears to want an immediate explanation, comparison, diagnosis, definition, or recommendation.

Choose **systematic-learning** when the user asks to study a topic systematically, build a learning path, create a tutorial or internal training guide, master a broad body of knowledge, or produce reusable learning material.

If both are requested, answer the urgent bounded question first only when that is clearly useful, then begin the systematic workflow. If the intended scale is genuinely unclear and would materially change the result, ask which outcome the user wants.

## Quick-answer mode

Read and follow `references/quick-answer.md`.

The required flow is:

1. confirm the question and remove ambiguity;
2. decide whether internet research is needed;
3. give the answer.

Do not create a learning map, source ledger, project directory, or approval checkpoint for an ordinary quick answer. If the user later asks to expand the answer into systematic learning material, switch to systematic-learning mode from Phase 1.

## Systematic-learning mode

Capture or infer the audience, current level, learning outcome, depth, estimated study time, technology version, practice environment, inclusions, exclusions, language, and output format. Mark inferred values as assumptions and use safe defaults for low-impact details.

Default to a Chinese Markdown guide for technical employees with basic adjacent-domain knowledge, using the systematic depth and public internet sources.

### Phase 1: Build the learning map and research plan

Create the initial learning map and research plan using `references/research-output-schema.md`.

The plan must identify:

- observable learning outcomes;
- prerequisites and concept dependencies;
- modules and their teaching order;
- research questions for every module;
- version and time boundaries;
- expected source types and evidence thresholds;
- likely controversies, risks, and exclusions;
- research stopping conditions.

Then enter **Checkpoint A**. Present the plan, assumptions, and decisions that need review. Stop immediately and wait for explicit user approval. Do not begin substantive research in the same turn.

### Phase 2: Research and evaluate evidence

After Checkpoint A is approved:

1. Read `references/source-evaluation.md` completely.
2. Invoke `web-access` for all internet operations. If it is unavailable, report the missing dependency instead of substituting an ungoverned crawler or ad hoc network method.
3. Search from the research questions rather than from an unstructured topic query.
4. Open and inspect original pages; never use a search snippet or an AI-generated search summary as evidence.
5. Create a source ledger and a claim-evidence matrix using `references/research-output-schema.md`.
6. Prefer primary and normative sources, check version applicability and freshness, and triangulate important claims when appropriate.
7. Record conflicts, weak evidence, vendor interests, missing information, and unresolved questions instead of smoothing them over.
8. Follow the compliant-access rules in `references/source-evaluation.md`. Do not bypass authentication, paywalls, CAPTCHAs, access controls, robots restrictions, or site terms.

Use PDF/document capabilities to inspect source files when necessary. Use safe code execution to validate code examples or technical behavior when practical; distinguish executed results from unexecuted examples.

### Phase 3: Synthesize findings and finalize the outline

Produce:

- a research summary;
- source-quality and coverage statistics;
- important conclusions with confidence and evidence status;
- conflicts, uncertainty, and research gaps;
- relevant version and freshness notes;
- a final teaching outline whose chapters include learning intent, planned examples, misconceptions, practice, and principal evidence.

Then enter **Checkpoint B**. Stop and wait for explicit user approval. Do not write the full learning document in the same turn.

If the user requests more research or changes the scope, perform the requested revision and return to Checkpoint B. If the change invalidates the approved learning goal or research plan, return to Checkpoint A.

### Phase 4: Write the learning document

After Checkpoint B is approved, read `references/learning-document-template.md` and follow its teaching structure.

- Explain why before what and how.
- Introduce concepts in dependency order.
- Keep claims calibrated to their evidence and scope.
- Put citations close to important claims.
- State versions and preconditions for commands, APIs, and examples.
- Include examples, common misconceptions, practice tasks, self-assessment, answers with explanations, a glossary, and a next-step learning path when appropriate for the selected depth.
- Paraphrase and synthesize source material; do not reproduce long copyrighted passages.

### Phase 5: Verify and deliver

Read and apply `references/quality-rubric.md` before delivery.

Deliver at least:

1. `learning-guide.md` — the employee-facing learning document.
2. `source-audit.md` — the reviewer-facing record of source quality, claim coverage, conflicts, versions, uncertainty, and research cutoff date.

When the environment supports persistent files, also preserve intermediate artifacts and the current state as described in `references/research-output-schema.md`. If the user requests Word or PDF, use the relevant document skill only after the Markdown content passes quality review.

Automatically correct ordinary quality issues. If verification reveals a material factual problem that changes an approved conclusion or outline, disclose it and return to Checkpoint B rather than silently changing the agreed content.

## Approval semantics

Treat clear expressions such as “确认”, “可以，继续”, “按这个方案执行”, and equivalent language as approval. Silence, partial feedback, or lack of objection is not approval.

If approval is partial:

- apply the approved changes;
- list what remains unresolved;
- remain at the current checkpoint.

## Systematic-learning depth modes

- **Quick introduction:** core mental model, essential concepts, smallest useful example, misconceptions, and a short self-check.
- **Systematic learning (default):** principles, practical use, failure modes, troubleshooting, exercises, and explained answers.
- **Deep dive:** specifications or source code, design tradeoffs, edge cases, experiments, and an extended research path.

Scale length and exercises to the user's available study time. Do not merely make a deep-dive document longer; increase the depth of evidence, mechanisms, and practice.

# Quality rubric

Run this review after drafting. Fix ordinary failures before delivery.

## 1. Intent and scope

- The document uses the exact topic meaning confirmed by the user.
- Audience, level, goals, depth, and study time match the approved brief.
- Included and excluded topics match Checkpoint A.
- The document follows the outline approved at Checkpoint B.

## 2. Factual and evidence quality

- Every critical factual claim maps to suitable evidence.
- Citations actually support the nearby claim and are not merely topically related.
- Definitions and specified behavior prefer original or normative sources.
- Security, deprecation, compatibility, and version claims use current primary evidence.
- Engineering recommendations are not presented as universal facts.
- Conflicts and uncertainty remain visible where unresolved.
- Search snippets, inaccessible reposts, and rejected sources are not cited as evidence.

## 3. Version and freshness

- The applicable technology version is explicit.
- APIs, examples, commands, and configuration belong to compatible versions.
- “Latest” claims have an access date and are used cautiously.
- Fast-aging sections are identified in the source audit.
- The document includes a research cutoff date and an appropriate review suggestion.

## 4. Teaching quality

- Learning outcomes are observable and covered by the content.
- Prerequisites appear before dependent concepts.
- Explanations connect motivation, mental model, mechanism, and use.
- Examples directly illuminate the concepts around them.
- Misconceptions explain both the error and the correction.
- Practice tasks reflect realistic work and the stated goals.
- Assessments test application and reasoning as well as recall.
- Answers explain reasoning rather than giving only final responses.

## 5. Technical examples

- Environment, versions, dependencies, and preconditions are stated.
- Executed and unexecuted examples are clearly distinguished.
- No fabricated output is presented as an execution result.
- Safety-sensitive operations are scoped and warned appropriately.
- The example's result is explained.

## 6. Document integrity

- Heading hierarchy and terminology are consistent.
- No placeholders, planning notes, or unreviewed claims remain.
- References point to original pages and use consistent formatting.
- Long copyrighted passages have not been copied.
- `learning-guide.md` is readable without the audit report.
- `source-audit.md` contains source cards, claim coverage, conflicts, uncertainty, versions, limitations, and cutoff date.

## 7. Return-to-checkpoint test

Return to Checkpoint B instead of silently fixing the document when:

- a critical approved conclusion must change;
- a major approved chapter must be removed or replaced;
- the approved version is unsupported or incompatible with the examples;
- a source failure materially lowers confidence in the guide;
- new evidence reverses an approved recommendation.

## Delivery summary

At delivery, briefly report:

- files produced;
- topic and version;
- research cutoff date;
- whether technical examples were executed;
- unresolved uncertainty or expert-review recommendations;
- suggested content review interval.

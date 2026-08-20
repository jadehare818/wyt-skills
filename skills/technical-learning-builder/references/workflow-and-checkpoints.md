# Mode routing, workflow, and checkpoints

Use mode routing to keep focused questions fast while preventing systematic research or writing from running ahead of user intent.

## Shared entry

Every request starts in `resolving_question`.

1. Determine the user's actual question or learning goal from context.
2. If a material ambiguity remains, ask one focused question and stop.
3. When the meaning is clear, route to `quick-answer` or `systematic-learning`.

Do not ask for explicit confirmation when a clear question needs no clarification.

## Mode routing

| Signal | Route |
|---|---|
| Concrete definition, explanation, comparison, diagnosis, or bounded recommendation | `quick-answer` |
| “系统学习”, “体系化”, “学习路径”, “完整教程”, “内部培训材料”, or broad mastery goal | `systematic-learning` |
| Clear request for reusable learning documentation | `systematic-learning` |
| Ambiguous request whose output scale would differ substantially | Ask which outcome is wanted |

Quick-answer mode has no learning-map or research-summary checkpoint. Systematic-learning mode always uses Checkpoints A and B.

## States

| State | Work allowed | Exit condition |
|---|---|---|
| `resolving_question` | Interpret context and clarify ambiguous terms | Exact meaning is explicitly confirmed or unambiguous |
| `routing_mode` | Select quick answer or systematic learning | Mode is clear |
| `deciding_research` | In quick mode, decide whether internet research is needed | Decision is made |
| `answering` | In quick mode, research if needed and answer proportionately | Question is answered |
| `capturing_intent` | Collect goals and apply labeled defaults | Enough information exists to draft a plan |
| `planning` | Create learning map and research plan | Both artifacts are ready |
| `awaiting_plan_approval` | Present Checkpoint A only | User explicitly approves |
| `researching` | Search, inspect, evaluate, and synthesize sources | Research stopping conditions are met |
| `awaiting_research_approval` | Present Checkpoint B only | User explicitly approves |
| `writing` | Create the full learning guide and source audit | Drafts are complete |
| `verifying` | Run factual, citation, version, teaching, and document checks | Quality gates pass |
| `complete` | Deliver artifacts | User receives the outputs |

The states from `capturing_intent` through `complete` apply to systematic-learning mode. Quick-answer mode normally ends after `answering`.

## Question disambiguation gate

Ambiguity includes:

- an abbreviation with multiple plausible expansions;
- a product or library name shared by multiple projects;
- a broad term whose interpretations produce substantially different answers or curricula;
- an unspecified technology version when versions differ materially;
- a phrase whose technical and non-technical meanings are both plausible.

Ask one focused question that helps the user select the intended meaning. When possible, provide two or three likely interpretations with short context, but do not manufacture expansions.

Example:

> 你说的 MCP 是指 AI 工具集成中的 Model Context Protocol，还是其他领域中的 MCP？确认具体含义后，我再回答或设计学习计划。

If no interpretation is sufficiently likely, ask for the surrounding domain or desired use case. Do not continue based on the most popular expansion alone.

A limited lookup may be used to find possible expansions. It must not turn into substantive research before the user confirms the topic.

## Checkpoint A: learning map and research plan

Present:

1. interpreted topic and exact scope;
2. audience, current level, and learning outcomes;
3. labeled assumptions;
4. prerequisites and knowledge dependency map;
5. proposed modules and order;
6. research questions by module;
7. technology version and research time boundary;
8. target source types and evidence thresholds;
9. exclusions, likely disputes, and risks;
10. research stopping conditions.

End with a compact request for confirmation and say what will happen next. Stop the turn without substantive research calls.

If the user modifies the plan, revise it and present Checkpoint A again. Do not interpret a correction as implicit approval of everything else unless the user clearly says to proceed.

## Checkpoint B: research summary and final outline

Present:

1. actual research scope and cutoff date;
2. most important findings, classified by claim type;
3. source-quality distribution and critical-claim coverage;
4. conflicts, uncertainty, weak evidence, and missing information;
5. version-specific or fast-aging sections;
6. differences between the initial map and the researched structure;
7. final outline, including the teaching purpose, examples, misconceptions, practice, and principal evidence for each chapter;
8. issues that may need an internal subject-matter expert later.

End with a compact request for confirmation and explain that approval starts full document writing. Stop the turn without drafting the full guide.

User choices at this checkpoint include:

- approve and write;
- change the outline;
- remove or soften a conclusion;
- require stronger sources;
- request more research;
- change the version or scope.

Additional research returns to Checkpoint B. A changed goal, audience, or major scope boundary returns to Checkpoint A.

## Conditional return after verification

Ordinary corrections do not require another confirmation. Return to Checkpoint B when verification discovers any of the following:

- an approved critical conclusion is false or materially incomplete;
- a critical source does not support the claim attributed to it;
- version incompatibility changes the teaching content;
- a major chapter needs removal or replacement;
- newly discovered uncertainty changes the recommended practice.

# Quick-answer workflow

Use this workflow for a concrete, bounded technical question. Optimize for a correct and useful answer with proportionate effort.

## 1. Confirm the question

Identify:

- the exact concept, product, API, error, comparison, or decision;
- relevant version, environment, or constraints when they materially affect the answer;
- whether the user is asking for a fact, explanation, recommendation, diagnosis, or example.

Ask a clarification only when ambiguity can change the answer. If the question is clear, continue immediately without requiring ceremonial confirmation.

For an ambiguous acronym or name, offer likely meanings and stop. A minimal lookup may help find plausible meanings, but do not research or answer a guessed interpretation.

## 2. Decide whether to use the internet

Use internet research when any of these applies:

- the user explicitly asks to search, verify, cite, quote, or provide links;
- the answer depends on current versions, release status, support policy, pricing, vulnerabilities, deprecations, compatibility, or other changing facts;
- the question concerns security, legal, financial, medical, compliance, or another high-stakes area;
- the user references a specific page, document, standard, repository, issue, or dataset that has not been provided;
- the topic is niche, emerging, disputed, or uncertain enough that memory may be unreliable;
- an exact official rule, API behavior, benchmark, or quotation is important.

Internet research is usually unnecessary when the question concerns a stable foundational concept, the answer is not version-sensitive, no citation is requested, and confidence is high.

When research is needed:

1. invoke `web-access` for every network operation;
2. prefer the smallest sufficient set of primary or authoritative sources;
3. open the original pages rather than relying on search snippets;
4. apply the relevant rules from `source-evaluation.md`;
5. cite sources near the claims they support.

Do not create a full source ledger or evidence matrix unless the question's risk or complexity warrants one. If required research cannot be performed, state the limitation and avoid presenting unstable information as verified.

## 3. Give the answer

Lead with the direct answer. Then include only what improves understanding or action:

- concise reasoning or mechanism;
- a small example;
- version or scope caveats;
- alternatives or tradeoffs;
- citations when research was used.

Calibrate confidence and wording to the evidence. Distinguish facts from recommendations and say when the result depends on context.

Do not narrate the search process, reproduce a curriculum, or add exercises and assessments unless the user asks. End after the question is answered; an optional next step should be brief and genuinely useful.

# Source evaluation and compliant research

Evaluate a source in relation to the claim it supports. Reputation alone is not enough, and a source can be strong for product behavior while weak for neutral product comparison.

## Proportional use

In quick-answer mode, apply the same authority, freshness, version, and conflict principles without mechanically producing a source ledger. Use the smallest sufficient set of strong sources and cite them near relevant claims.

In systematic-learning mode, maintain the full source ledger and claim-evidence matrix so the final material is auditable.

## Source levels

### S — primary or normative

- official technical documentation;
- standards, specifications, RFCs, and standards-body publications;
- official source repositories, release notes, and security advisories;
- original datasets and research papers;
- authoritative government or regulatory materials.

Use these for definitions, protocol behavior, API behavior, versions, compatibility, security requirements, and other normative claims.

### A — high-confidence secondary

- peer-reviewed reviews and replications;
- respected research institutes and technical organizations;
- well-maintained technical books or educational resources with clear references;
- independent analyses that transparently cite primary evidence.

Use these to explain mechanisms, synthesize primary material, and provide independent validation.

### B — credible practice evidence

- detailed engineering articles with named authors;
- maintainer articles and conference presentations;
- transparent, reproducible benchmarks;
- high-quality tutorials that state versions and cite sources.

Use these for implementation experience, tradeoffs, troubleshooting, and contextual recommendations.

### C — community leads and anecdotal evidence

- issue discussions and community forums;
- Q&A sites;
- ordinary personal blogs;
- social discussions.

Use these to discover edge cases, vocabulary, and real-world questions. Do not use them as the sole basis for critical factual, security, or compliance claims.

### Reject or quarantine

- unattributed or undated aggregations;
- copied pages that hide the original source;
- SEO content farms and unverifiable AI-generated material;
- pages whose original content cannot be inspected;
- obviously obsolete material presented as current;
- sources with material factual errors;
- search snippets without the underlying page.

## Source card

Record:

| Field | Question |
|---|---|
| Identity | What is the title, URL, author or institution? |
| Source level | S, A, B, C, or rejected? |
| Claim relevance | Which exact claim can it support? |
| Originality | Is it primary, secondary, or copied? |
| Expertise | Is authorship clear and relevant? |
| Verifiability | Does it provide specifications, code, data, experiments, or citations? |
| Publication data | When was it published and last updated? |
| Version fit | Which software, protocol, or product version does it cover? |
| Independence | Is it independent, vendor-authored, sponsored, or marketing-oriented? |
| Corroboration | Is it supported by genuinely independent evidence? |
| Access | Can employees reach the original source? |
| Limitations | What can this source not establish? |

Assign a practical confidence label:

- **High:** suitable for important claims within a clear scope.
- **Medium:** useful but needs qualification or corroboration.
- **Low:** lead, anecdote, or weak contextual support only.
- **Do not use:** unverifiable, misleading, inaccessible, or materially unsuitable.

Avoid pseudo-precision such as arbitrary scores of 87/100.

## Claim classification

Classify synthesized statements as:

- normative fact;
- research finding;
- industry consensus;
- engineering recommendation;
- experience or observation;
- disputed conclusion;
- unverified hypothesis.

Match language strength to the classification. Do not write “must”, “always”, “best”, or “safe” when the evidence only supports a contextual recommendation.

## Verification rules

- Prefer the original official or normative source for definitions and specified behavior.
- Verify security, deprecation, compatibility, and version claims against current primary sources.
- Corroborate important claims with an independent source when feasible. A single definitive specification may be sufficient for what the specification requires, but not necessarily for real-world behavior or product comparison.
- Treat copied or mutually derived articles as one evidence chain, not independent confirmation.
- Do not use vendor benchmarks alone for neutral comparisons with competitors.
- Treat community sources as discovery and contextual evidence unless independently verified.
- Open the page and inspect relevant context; never cite a result snippet.
- Record access date and applicable version.
- When reliable sources conflict, inspect version, environment, metric definition, experimental method, and incentives. Preserve the conflict when it cannot be resolved.
- If evidence is insufficient, omit the claim, narrow it, lower its confidence, or label the uncertainty.

## Freshness and version policy

For each project, record:

- target technology version;
- research cutoff date;
- expected review interval;
- sections with high aging risk.

High-aging-risk content includes security guidance, product pricing or support, cloud-service behavior, dependency versions, API deprecation, compatibility matrices, and rapidly evolving best practices.

Prefer versioned documentation. When only “latest” documentation exists, record the access date and avoid implying it applies to older versions.

## Compliant access

- Access only public content or content the user is authorized to provide.
- Respect site terms, robots directives, rate limits, and technical access restrictions.
- Prefer official APIs, feeds, sitemaps, and downloadable public documents when available.
- Do not bypass authentication, CAPTCHAs, paywalls, geographic controls, or other access controls.
- Do not scrape pages that prohibit automated access; find a compliant alternative.
- Minimize requests and collect only content relevant to the research questions.
- Do not collect unrelated personal information.
- Record original URL, title, publication or update date when available, and access date.
- Paraphrase and cite; do not reproduce long copyrighted passages.

The initial skill does not require a custom crawler. If a crawler is later added, keep it as a separate tool layer and require explicit public-only access, robots compliance, rate limiting, scoped extraction, and traceable output.

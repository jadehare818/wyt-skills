# Learning document template

Adapt the length to the selected depth and study time, but retain traceability, version context, practice, and assessment.

```markdown
# [Technical topic]

## Document information
- Intended audience:
- Current level:
- Learning depth:
- Estimated study time:
- Prerequisites:
- Applicable version:
- Research cutoff date:
- Suggested review date:

## Learning outcomes
After completing this guide, the learner can:
1. ...

## Learning route
Explain the module order and dependencies.

## 1. Background and problem
Explain why the topic exists, the problem it solves, and when it matters.

## 2. Core concepts
Introduce precise terminology with intuitive explanations and contrasts.

## 3. How it works
Explain components, data or control flow, state changes, and boundary conditions.

## 4. Minimal working example
State environment, versions, dependencies, steps, expected results, and what the example demonstrates.

## 5. Engineering practice
Separate normative requirements, broadly supported practice, and context-dependent recommendations.

## 6. Failure modes and troubleshooting
Connect symptoms to likely causes, diagnostic steps, and remedies.

## 7. Security, performance, compatibility, and limits
Include only relevant dimensions; state evidence and scope carefully.

## 8. Integrated practice
Provide a realistic task that combines the major learning outcomes.

## 9. Common misconceptions
Explain why each misconception is tempting and how to correct it.

## 10. Self-assessment
Use questions that test explanation, application, diagnosis, and tradeoff reasoning—not only recall.

## 11. Answers and explanations
Explain why the answer is correct and why likely alternatives fail.

## 12. Glossary

## 13. Next learning path
Recommend sequenced next topics and why they follow.

## References
List the original sources with titles, links, applicable versions, and access dates.
```

## Chapter writing pattern

Where appropriate, each substantive chapter should contain:

1. learning objective;
2. motivation;
3. core explanation;
4. mechanism or reasoning;
5. concrete example;
6. boundary or counterexample;
7. common mistake;
8. practice or reflection;
9. key takeaways;
10. nearby citations for important claims.

Do not mechanically repeat every subsection when it makes the document harder to read. Preserve the teaching function even when headings are combined.

## Technical example policy

- Declare language, runtime, dependency, platform, and technology versions.
- Prefer the smallest example that demonstrates the intended mechanism.
- Distinguish commands that were executed from examples reviewed only statically.
- Do not invent execution output.
- Avoid destructive, production, privileged, or paid operations unless the user specifically requests them and understands the implications.
- Explain the result and connect it to the learning objective.

## Citation style

- Place citations near the claim they support.
- Prefer descriptive link text over raw URLs in prose.
- Cite original sources rather than search pages or copied articles.
- Add version and access date when freshness matters.
- Keep the employee-facing references readable; put full source assessment in `source-audit.md`.

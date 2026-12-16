# Engineering interview scorecards

Ask each candidate the same core prompts. Score independently before debriefing. Record concrete evidence, not impressions. **N/E** means not evaluated, not a score of 1. Use 2 and 4 for evidence between the anchors. An untested must-have needs a follow-up, not an average.

## QA automation engineer

**Scenario:** A fictional checkout suite fails intermittently in CI but passes locally. How would you triage it and demonstrate a durable fix?

| Competency | 1: Limited evidence | 3: Meets expectations | 5: Strong evidence |
|---|---|---|---|
| Test design | Covers the happy path only | Covers boundaries, failure states and meaningful assertions | Prioritizes by risk and explains what belongs at API vs UI level |
| Automation | Depends on sleeps or brittle selectors | Uses stable selectors, condition-based waits and isolated fixtures | Explains tradeoffs and how to keep the suite reliable as it grows |
| Debugging | Reruns without collecting evidence | Uses traces or logs to isolate likely causes | Tests competing hypotheses, reproduces the issue and verifies the fix across runs |
| CI ownership | Cannot explain a failed run | Interprets reports and files actionable failures | Defines triage ownership and tracks flake rates without hiding release risk |

## Embedded firmware engineer

**Scenario:** A fictional environmental sensor intermittently stops updating after sleep. How would you investigate and what would a fix need to prove?

| Competency | 1: Limited evidence | 3: Meets expectations | 5: Strong evidence |
|---|---|---|---|
| C/C++ fundamentals | Cannot reason about state or ownership | Identifies likely state or lifetime issues | Explains memory and concurrency tradeoffs with concrete evidence |
| RTOS and concurrency | Cannot distinguish task and interrupt responsibilities | Explains event signaling and scheduling constraints | Identifies race and timing risks and proposes bounded verification |
| Hardware debugging | Changes code without isolating the failure | Uses traces and checks the wake sequence on hardware | Correlates hardware and firmware observations to narrow competing hypotheses |
| Reliability | Tests one successful boot only | Checks repeated sleep/wake and common edge conditions | Defines regression coverage, failure recovery and measurable acceptance criteria |

## Decision record

- Must-have and evidence:
- Missing evidence or focused follow-up:
- Recommendation and reason:

Publish blank templates and fictional scenarios only. Keep candidate reviews and internal job descriptions out of public repositories.

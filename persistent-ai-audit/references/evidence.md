# Evidence

## Choose the observation

Pin evidence to a revision, environment and time or run ID. Separate declared configuration, code behavior, isolated reproduction and live observation. Trace reports to their sources; two dashboards reading one log give one observation. Prefer direct inspection of the resulting state.

| Claim | Independent check | Misleading pass |
|---|---|---|
| All items migrated | Compare identities, multiplicities and extras against an independently obtained expected list | Equal counts, different members |
| Release is live | Match the serving artifact to the candidate and exercise the intended entry point | Healthy old instance |
| Job ran once | Link start, terminal outcome and durable effect to the same run; check retries | Clean exit without the intended effect |
| Recovery succeeded | Check restored version, data and behavior | Rollback accepted but not applied |
| Policy forbids this | Compare the actual configuration and fallback with the applicable rule | Name match alone |

If sampling, state how cases were selected and what remains unchecked. Never project a sample pass onto the whole population. Where predictable tests could mask failure, independently vary case, timing or method within scope. Record the chosen case so another reviewer can reproduce it.

## Challenge the result

- For consequential claims, compare a plausible counterexample with a known-good case and healthy neighbors. Use only authorized disposable isolation for experiments. Change one condition at a time; restore it and verify recovery when relevant.
- Check both status and effect. A failed query with partial output cannot prove absence. A successful command matching no intended objects cannot establish change.
- State an expected relationship between relevant counts, states or events and its basis. Compare like populations and time windows. Investigate material gaps and corroborate explanations such as compression or retries. An anomaly is a lead, not proof of a defect.
- Distinguish setup failure, observation failure and target failure. If unresolved, identify the missing evidence.

## Resolve conflicts

First separate different claims: a healthy process and a failing authenticated request can both be real. For competing observations of the same claim, compare provenance, directness, freshness, independence and coverage. Never vote by count. Seek the smallest discriminating observation. If still unresolved, separate established facts from unknowns, mark the disputed claim UNVERIFIED where evidence is insufficient, and revisit dependent verdicts. A demonstrated failure is not erased by unrelated passes.

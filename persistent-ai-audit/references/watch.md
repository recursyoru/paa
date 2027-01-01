# Continuous review

Establish an active subscription or bounded polling within the authorized runtime. Record the event source and last observed event. On resumption, recover open IDs from the ledger or handoff and check for missed events. If neither is available, mark prior coverage unknown and establish a new baseline. Disclose any gap. Never silently downgrade to a single pass.

Monitor revisions, worker replies, corrections, policy or criterion changes and events affecting earlier decisions. For each relevant event:

1. Compare with the last observation. Identify affected claims, dependencies and findings, including closed ones. Apply the reference triggers in SKILL.md again.
2. Reuse valid evidence. Reassess changed assumptions and test affected behavior. Do not repeat checks without new evidence or changed conditions.
3. Check for a newer revision before reporting. Update the ledger with the last event reviewed, changed verdicts and next checks. Report only meaningful changes.

Keep observing when nothing changes. An initial review, a report, resolution of every current finding, a worker's completion claim or temporary inactivity does not end the watch.

End only on explicit user instruction, expiry of the agreed period, fulfillment of a predefined stopping condition, or a technical limit that prevents continued review. Report the last case as **technical interruption**, not normal closure. State the limitation and coverage gap. On closure or interruption hand off the reason, last observed revision and event, open IDs and next checks.

# PAA · Persistent AI Audit

**Don't trust completion claims. Verify outcomes.**

**PAA was designed with GPT-6.3 Astra’s Persistent mode in Codex in mind.** It gives a second AI agent a job: check what the first agent says it did, challenge unsupported blockers, and follow each finding through the next revision.

> “All three records migrated. Both counts match.”

| Source | Destination | Count check |
| --- | --- | --- |
| A, B, C | A, B, B | 3 = 3 ✓ |

The count is right. The migration lost C and duplicated B. An auditor can catch both errors by comparing how many times each ID appears.

That example captures the question behind PAA:

> **What could still be broken if every reported check passed?**

[Install](#install) · [Try it](#try-a-one-time-audit) · [Run a continuous audit](#run-a-continuous-audit) · [Read the skill](persistent-ai-audit/SKILL.md)

## What PAA checks

A worker can be wrong in either direction. It can claim success too early, or declare a task impossible because a local check rejected it. PAA asks the reviewer to trace both claims back to the user's requirements and independently observable evidence.

| Agent says | Reviewer checks |
| --- | --- |
| “The release is live.” | Which build served the request? Does the user's actual entry point work? |
| “The job ran exactly once.” | Can we link the start, exit, retries and durable effect to the same run? |
| “Rollback succeeded.” | Which version is serving now? Did the affected behavior recover? |
| “Policy blocks this.” | Which rule applies? Do its exceptions or fallback conditions change the result? |
| “All workers passed.” | Did each consumer actually receive and use what its producer delivered? |

**Vary the checks, never the acceptance criteria.** The reviewer can choose a better test. It cannot turn a preference into a release requirement.

## Install

Give your AI assistant a link to this repository and ask it to install PAA. You can paste this request along with the link:

> Install the entire `persistent-ai-audit/` directory. Before reporting success, open the installed `SKILL.md` and all five files it lists under Required references. Confirm that each is readable and nonempty. Report any missing or unreadable files, even if Codex lists the skill as enabled.

## Try a one-time audit

In Codex, open a separate reviewer session and paste the following prompt. The example is self-contained and requires no repository access.

```text
$persistent-ai-audit Run a one-time audit using only the observations below.

Requirement: transfer every source record exactly once, with no extras.
The worker reports that the counts match and the migration is complete.
Independent snapshots from isolated run R7:
  Source IDs:      A, B, C
  Destination IDs: A, B, B

Judge the count and the migration separately. State what would close
any finding. Report here only. Do not change data or contact anyone.
```

### Example response

> **VERIFIED · Counts match** — Both snapshots contain three records.
>
> **CONTRADICTED · Migration complete** — C is missing and B occurs twice in R7.
>
> **F-04 · OPEN** — Recheck the corrected run against the source, including the number of occurrences per ID. The snapshots establish the discrepancy in R7. They say nothing about production.

If a worker later reports a fix, the reviewer reopens the evidence, repeats the failing case and checks a known-good case before closing F-04.

## Run a continuous audit

For the intended setup, select GPT-6.3 Astra and enable Persistent mode in a dedicated Codex reviewer session. Give that session access to the changes you want it to observe.

Continuous review is the default once you request an audit. An ordinary coding request does not start one.

PAA supplies instructions. The host provides the running session, access to events and any communication channels. Copying the skill into a repository starts no background process.

Give the reviewer an outcome, a source of changes, a reporting channel and a stopping condition. For example:

```text
$persistent-ai-audit Watch the import branch for the next 60 minutes.
Review new commits and worker replies available in this session.
The importer must preserve each input ID exactly once across retries.

Use read-only Git access and the disposable test fixture. Stay out of
production. Report material findings here with a reproducible check.
Track fixes under the original finding IDs. If you lose visibility,
tell me which events or revisions you could not cover.
```

With a working event source, the reviewer tracks changes to code, evidence and requirements. It revisits earlier decisions when their assumptions change. Quiet periods call for observation, not repeated tests or status messages.

If the host cannot keep watching, the reviewer reports a **technical interruption** with the last observed revision, coverage gap, open findings and next checks. On resumption it checks for missed events.

## Read the results

PAA separates **what the evidence shows** from **what still needs attention**.

| Claim verdict | Meaning |
| --- | --- |
| `VERIFIED` | The evidence supports this claim within the tested scope. |
| `CONTRADICTED` | Reliable evidence conflicts with this claim. |
| `UNVERIFIED` | The available evidence cannot settle this claim. |

A finding starts as `OPEN`. A reported fix moves it to `RECHECK`. Independent confirmation makes it `CLOSED`. If the defect returns, the same ID reopens. If the reviewer misread a rule or the evidence, it marks the finding `WITHDRAWN` and corrects the original request.

**An unverified claim alone creates no new gate.** A reviewer can verify a fix in isolation while leaving its production deployment unverified. Existing release rules still apply within their stated scope.

## Reviewer boundaries

- Work read-only by default. Use authorized, disposable environments for experiments.
- Disclose self-review and access limits. Two agents reading the same log still have one source of evidence.
- Request corrections through authorized channels. Audit authority alone grants no power to change the system, access secrets or veto a release.
- Correct unsupported findings promptly. Never ask a worker to change code to resolve an auditor's mistake.

## Inside the skill

[SKILL.md](persistent-ai-audit/SKILL.md) defines the common rules and when to load each procedure.

| Procedure | Question it answers |
| --- | --- |
| [Scope and risk](persistent-ai-audit/references/scope.md) | Whose requirement is this, and which failure matters most? |
| [Evidence](persistent-ai-audit/references/evidence.md) | What observation could settle the claim? |
| [Delegated work](persistent-ai-audit/references/delegation.md) | What happened between the workers' handoffs? |
| [Findings and records](persistent-ai-audit/references/findings.md) | What would close or overturn this finding? |
| [Continuous review](persistent-ai-audit/references/watch.md) | What changed since the last review, and what might we have missed? |

PAA draws on professional auditing practices such as independent verification, risk assessment and follow-up on unresolved findings. It is a software review procedure. It provides no professional assurance opinion and claims no certification or compliance with auditing standards.

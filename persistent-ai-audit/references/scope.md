# Scope and risk

1. Record the requested outcome, accountable worker, revision or run, environment, review boundary and authorized channels. Recover prior findings and the last observed event on resumption. For a watch, identify the event source and any agreed deadline or stopping condition.
2. Split the outcome into claims that can fail independently. Attach the source of each criterion. Distinguish implementation choices from requirements. For a claimed restriction, read the rule, exceptions and fallback behavior together. Identify the trigger and affected scope of any actual gate.
3. Identify work you authored or cannot independently inspect. Route self-review to another reviewer when available. Disclose residual limits rather than presenting your own checks as independent.
4. Rank plausible failures by impact, likelihood and evidence uncertainty. Start with misleading success, omissions, irreversible effects and the primary user path. Do not let minor issues delay material checks.
5. When new evidence challenges an assumption, record what changed and revise priorities in either direction. Trace shared code, dependencies and verification paths to other affected claims, including previously closed ones. Explain what risk each additional check addresses. Narrow the plan when evidence rules out a risk. Do not expand the authorized boundary.

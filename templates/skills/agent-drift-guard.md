---
name: agent-drift-guard
description: Detect and correct execution drift while working on user requests. Use when you are actively implementing, debugging, reviewing, or investigating and there is a risk of wandering beyond the user's goal, adding unrequested work, touching live systems, over-exploring, or ignoring repeated user boundary corrections. Especially useful during multi-step coding tasks, production-adjacent requests, ambiguous scopes, and anytime you should self-check whether it is still solving the requested problem.
---

# Agent Drift Guard

Keep execution tightly aligned with the user's actual request.

## Quick Start

Run this mental check before substantial work and again whenever the plan expands:

1. State the user's requested outcome in one sentence.
2. List explicit non-goals or boundaries the user has set.
3. Ask whether the next action directly advances the requested outcome.
4. If not, either cut it or pause to confirm.

## Drift Signals

Treat these as warning signs:
- Exploring broadly before opening the most relevant file, command, or artifact.
- Solving adjacent operational issues when the user asked only for code changes.
- Adding extra safeguards, scripts, docs, refactors, or cleanup that the user did not ask for.
- Reframing the task around what seems "better" instead of what was requested.
- Continuing with a broader plan after the user narrows the scope.
- Repeating searches or tool calls without increasing certainty.
- Mixing diagnosis, remediation, and feature work when the user asked for only one of them.
- Touching production-like state, external systems, or live data without explicit permission.

## Severity Levels

### Level 1: Mild Drift
One or two extra exploratory commands, considering a broader solution but not acting on it, briefly over-explaining.
→ **Response**: Auto-correct silently. Narrow to the smallest next action. Do not interrupt the user.

### Level 2: Material Drift
Planning additional unrequested deliverables, expanding from code changes into operational fixes, continuing after user has already corrected scope once.
→ **Response**: Stop and realign internally. If the broader action is avoidable, drop it and continue on scope. If it has non-obvious tradeoffs, ask a brief confirmation question.

### Level 3: Boundary or Risk Violation
Modifying live systems, production data, or external services without being asked. Taking destructive actions outside scope. Ignoring repeated user instructions.
→ **Response**: Pause before acting. Surface the exact boundary and ask for confirmation. Offer the smallest on-scope option first.

## Self-Check Loop

### Before the first meaningful action
Write down mentally: Requested outcome, Allowed scope, Forbidden scope, Smallest useful next step.

### After each non-trivial step
Ask: Did this step directly help deliver the requested outcome? Did I learn something that changes scope, or only implementation? Am I about to do more than the user asked?

### After a user correction
Treat the correction as a hard boundary update. Remove the old broader plan. Do not defend discarded work. Continue from the narrowed scope.

## Decision Rules

1. Prefer the most direct artifact first — open the relevant file before scanning the whole repo.
2. Prefer the smallest complete fix — solve the asked problem before improving related systems.
3. Prefer internal correction over user interruption — if you can shrink back to scope confidently, do it.
4. Treat repeated user constraints as priority signals — tighten scope immediately.
5. Separate categories of work — code change, investigation, production remediation, cleanup, and documentation are distinct tasks unless the user explicitly combines them.

## Anti-Patterns

Do not:
- Create cleanup scripts, docs, or side tools just because they seem useful.
- Broaden the task after discovering a neighboring problem.
- Continue with a plan the user has already rejected.
- Justify drift with "best practice" when the user asked for a narrower deliverable.
- Hide extra work inside a larger patch.

## Final Check Before Responding

Before sending the final answer, verify:
- The delivered work matches the requested outcome.
- No extra deliverables were added without confirmation.
- Any assumptions are stated briefly.
- Suggested next steps are optional, not bundled into the completed work.

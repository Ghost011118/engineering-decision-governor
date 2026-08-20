# Finding Triage Workflow

## Table of contents

1. Batch workflow
2. Finding card
3. Safe autonomous loop
4. Stop conditions
5. Final reporting

## 1. Batch workflow

For a set of review findings:

1. Freeze the current task boundary.
2. Deduplicate findings by root cause.
3. Verify each remaining finding against real code and authoritative evidence.
4. Attribute each finding: introduced, blocking pre-existing, unrelated legacy, or false positive.
5. Classify it as AUTO-FIX, OWNER-DECISION, RECORD-ONLY, RELEASE-RISK, or DISMISSED.
6. Fix AUTO-FIX items in bounded groups.
7. Run targeted verification after each meaningful group.
8. Re-review affected paths.
9. Reclassify new findings using the same gate.
10. Stop when in-scope deterministic blockers are cleared or a genuine stop condition is reached.

Do not ask the owner to participate in steps 2 through 8 unless business semantics are genuinely missing.

## 2. Finding card

Use this internal structure while triaging:

- Finding: concise statement.
- Affected path: concrete files/functions/flows.
- Proof: reproduction, invariant, contract, or requirement.
- Attribution: introduced / blocking pre-existing / unrelated legacy / false positive.
- Scope relation: in scope / out of scope / release intersection.
- Business ambiguity: yes/no.
- Classification: one bucket.
- Action: fix / ask owner / record / report risk / dismiss.
- Verification: exact test or evidence needed.

Do not forward raw cards to the owner unless requested.

## 3. Safe autonomous loop

For AUTO-FIX findings:

root-cause analysis -> failing proof when practical -> minimal fix -> targeted verification -> regression verification -> separate review

Prefer minimal changes that restore defined behavior.
Avoid opportunistic refactoring during defect repair unless the refactor is necessary to make the correction safe or testable.

## 4. Stop conditions

Stop autonomous modification and report appropriately when:

- business semantics remain ambiguous after investigation;
- accepting risk is required;
- a production-destructive or high-impact action requires authorization;
- external credentials, environment access, or permissions are unavailable;
- the fix would materially widen scope beyond the current task;
- repeated fixes indicate the root-cause model is wrong.

Missing tools or permissions are engineering blockers, not business decisions. State the blocker precisely instead of asking the owner to choose a technical implementation.

## 5. Final reporting

The owner should see only what requires attention.

Report:

- concise engineering completion status;
- fresh evidence from the final candidate;
- genuine owner decisions;
- release risks;
- meaningful deferred legacy findings.

Do not make the owner re-triage issues that the engineering workflow already resolved or disproved.


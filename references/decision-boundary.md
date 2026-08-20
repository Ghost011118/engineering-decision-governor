# Decision Boundary

## Table of contents

1. Auto-fix gate
2. Owner-decision gate
3. Record-only gate
4. Release-risk gate
5. Dismissal gate
6. Mixed examples
7. Evidence authority

## 1. Auto-fix gate

A finding may be changed autonomously only when every answer below is yes:

- Is it in the current task scope?
- Is there a single objectively supportable expected behavior?
- Is that behavior supported by authoritative evidence?
- Can it be fixed without inventing business semantics?
- Is the blast radius controlled?
- Can the result be verified?

Examples:

- arithmetic or boolean logic is objectively wrong;
- explicit API contract rejects malformed input but implementation returns success;
- defined Asia/Shanghai timestamp is converted using machine-local timezone;
- stable pagination requirement is violated by an implementation that provably skips rows;
- defined authorization boundary can be bypassed;
- idempotency invariant is violated by duplicate writes.

## 2. Owner-decision gate

Escalate when investigation still leaves multiple legitimate business outcomes.

Examples:

- whether a business notification should be emitted from all saves or only selected business entry points;
- whether an old integration is still a supported product capability;
- whether a status transition is valid when no approved state model defines it;
- whether a known residual risk is acceptable for release.

Do not turn implementation options into owner questions. If the business result is fixed, choose the technical implementation yourself.

## 3. Record-only gate

Record rather than fix when a finding is real but outside the current task and non-blocking.

Examples:

- unrelated legacy null handling in another module;
- a historical query bug with no connection to the touched path;
- cleanup or naming refactor;
- a code smell that does not violate a current requirement.

## 4. Release-risk gate

Use when the issue affects confidence in release but is not automatically authorized for modification or acceptance.

Examples:

- final full regression cannot run because of pre-existing compilation failures;
- required production DDL has not been applied or verified;
- an online unique index may lock a large table;
- external side effects cannot be safely isolated in the test environment;
- a high-severity pre-existing defect intersects the touched path but fixing it would materially expand scope.

Recommend GO or NO-GO, but never accept the risk.

## 5. Dismissal gate

Dismiss findings that are:

- not reproducible or not logically provable;
- based only on reviewer taste;
- duplicates of a resolved root cause;
- contradicted by higher-authority requirements;
- speculative without a real affected execution path.

## 6. Mixed examples

### Unknown status maps to a concrete terminal state

If no requirement authorizes the default mapping, treating unknown as a specific known state is an objective information-loss defect. Remove the false certainty if that correction is in scope.

If the permitted business transitions between known states are not defined, do not invent the transition table. Escalate only that state-model decision.

### Reviewer finds a legacy courier bug during a PDD feature

If the courier bug is unrelated to the PDD execution path, classify RECORD-ONLY.

If the shared method changed by the PDD feature now exposes the courier bug and makes the current release unsafe, classify the current-release impact as RELEASE-RISK. Do not silently rewrite the entire courier subsystem.

### Old test conflicts with current requirement

Treat the current approved requirement as higher authority. Update the test if the test is stale. Do not regress correct implementation merely to make old tests green.

## 7. Evidence authority

Default hierarchy:

1. owner's explicit current decision;
2. current approved requirements and acceptance criteria;
3. formal contracts and security/data boundaries;
4. proven invariants and objective logic;
5. requirement-traceable tests;
6. existing implementation and historical tests;
7. best practices and reviewer preference.

The hierarchy is a default, not a substitute for checking whether a source actually applies to the current behavior.


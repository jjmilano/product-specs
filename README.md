# Product specs

A small public set of feature specifications, written the way I write them at work: problem
before solution, users before features, acceptance criteria that a QA engineer or an API client
can execute, and the awkward cases written down instead of discovered in production.

Everything here is **fictional**. The companies, systems, scopes and numbers are invented to
demonstrate method. No employer documents, customer names, endpoints, prices or internal metrics
are reproduced. Where a real spec would carry a baseline, this one says the baseline is unknown
and sets a target to validate.

## Why publish these

Because "I write specs" is a claim, and a spec is either readable or it is not. These two are
samples of the parts that decide whether a feature ships well:

- The **problem** is stated with its consequence, and the evidence gap is admitted.
- **Users** are roles with a job to do, not a persona paragraph.
- **Acceptance criteria** are in Given/When/Then and numbered, so a failing test can point at one.
- **Edge cases** get as much attention as the happy path — especially uncertain outcomes, retries
  and partial failures, which are where B2B flows actually break.
- **Out of scope** is explicit and defended, because scope creep is a decision, not an accident.
- **Rollout** has stages, gates and a rollback.
- **Success metrics** have definitions, a counter-metric, and a decision rule for what happens if
  the result is bad.

## The two specs

| Spec | What it covers | The hard part |
| --- | --- | --- |
| [Self-service ticketing](specs/self-service-ticketing.md) | A customer opens and tracks a support ticket from a B2B portal instead of by email or phone | Submission that cannot duplicate, and a form that produces triageable information without interrogating the customer |
| [API partner onboarding](specs/api-partner-onboarding.md) | A partner registers, gets sandbox credentials, proves one successful call and requests production access | Making a multi-team, security-gated process self-service without removing the gate |

## How a spec in this repo is structured

```
Header table   status, version, owner, reviewers, release scope
1. Problem            current state, consequence, what we do not know yet
2. Users              roles, goals, permissions
3. Stages             the state machine, when the flow has one
4. User stories       US-n, each with numbered acceptance criteria AC-n.m
5. Edge cases         E-n, each with the expected behaviour
6. Out of scope       what this version will not do, and why
7. Rollout plan       stages, gates, rollback, communication
8. Success metrics    M-n with definition, target and instrumentation
9. Open questions     Q-n with an owner and what unblocks the answer
```

The ticketing spec omits the stages section because a ticket's lifecycle is part of its
requirements; the partner spec needs it, because "where is this partner" is the problem.

IDs are stable: a requirement keeps its number through review. If a requirement changes
meaning, it is replaced, not silently rewritten, so a test written last month still points at
something.

## Conventions

- **Given/When/Then** for behaviour. "Then" describes something observable: a state, a message,
  a record, an event. Not "the user is happy".
- **No hidden requirements.** If a rule is needed to make a story true, it appears in the edge
  cases or the out-of-scope section.
- **Numbers are decisions.** Limits, timeouts and thresholds appear with a value and are marked as
  proposed until validated with engineering.
- **Honest baselines.** If we have no data, the metrics section says so and sets a target that
  would justify the work.

## Using these

They are readable as documents, but they are also usable as inputs: each acceptance criterion can
become a test, each edge case a QA case, each metric an event in an analytics plan. If you are
reviewing one, the useful questions are in the open-questions section — start there.

<!-- TODO: José — add a LICENSE if these are meant to be reused, and a line saying whether
     corrections/issues are welcome. -->

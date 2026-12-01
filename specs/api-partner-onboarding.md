# API partner onboarding

> **Sample specification.** Fictional scenario, written to demonstrate method. No real company,
> endpoint, scope name, price or internal metric appears in this document. Numbers marked
> *(proposed)* are placeholders to be confirmed with engineering, security and the partner team.

| | |
| --- | --- |
| **Status** | Draft for review |
| **Version** | 0.4 |
| **Owner** | Product (José Milano) |
| **Reviewers** | Platform engineering, Security, Partner management, Support, Legal |
| **Scope of release** | Partner portal and platform API. Existing partners migrate manually. |

---

## 1. Problem

### Current state

A company that wants to integrate with the platform contacts its partner manager. What follows is
a sequence of emails:

1. The partner manager asks for company data, a technical contact and a description of the use
   case.
2. An engineer creates a sandbox tenant and credentials by hand, and sends them by email.
3. The partner tries to integrate, hits an error, and writes to a shared address. The reply
   depends on who is on duty.
4. When the partner believes it is ready, it asks for production access. A security questionnaire
   is sent as an attachment, filled in with varying completeness, and reviewed by whoever is
   available.
5. Production credentials are issued, again by email.

### Consequence

1. **Nobody can say where a partner is.** State lives in mailboxes, a spreadsheet, and the memory
   of one partner manager. A handover loses it.
2. **Time to first successful call is unknown.** It is not measured, so it cannot be improved, and
   partners cannot be given an expectation.
3. **Credentials travel by email.** They are long-lived, shared, and revoked by asking someone.
4. **The security review is a document, not a gate.** Its completeness depends on the reviewer and
   the partner's patience. Commercial pressure is applied to the reviewer, not to the process.
5. **Support absorbs the ambiguity.** Most onboarding tickets are questions the portal could have
   answered once, in writing, for everyone.

### What we do not know yet

We have no measurement of onboarding duration, no count of how many partners abandon between first
contact and production, and no record of which step generates the most support contacts. Any
target below is a proposal to be validated in the pilot.

<!-- TODO: José — instrument the current email flow for 60 days before build: first-contact date,
     sandbox issued date, first successful call, production request, approval, first production
     call. Even a manual spreadsheet gives a baseline worth more than a target. -->

### Why this shape of solution

Two alternatives were considered:

- **A better onboarding pack** (PDF, checklists, sample code). Cheap, and it fixes the support
  load, but not the state problem: the process remains invisible and manual.
- **Fully self-service production keys.** Fast, and unacceptable: it removes the security gate
  that exists because partners handle customer data.

The chosen design automates everything **up to** the gate, and makes the gate itself explicit,
timed and auditable. Sandbox access is self-service. Production access is a reviewed request with
a stated decision time and a named owner.

---

## 2. Users

| Role | Who | Goal | Key constraint |
| --- | --- | --- | --- |
| **Partner developer** (primary) | Builds the integration. May be an agency or a contractor, not the partner's employee. | Get a sandbox, understand the contract, prove one call works, get production. | Wants to work at night, in their own time zone, without waiting for a human. |
| **Partner technical lead** | Owns the integration decision and the go-live. | Know what is missing and when it will be approved. | Needs a status they can report upward. |
| **Partner manager** (internal) | Owns the commercial relationship. | Not be the message bus. | Judged on partner time-to-revenue. |
| **Onboarding specialist** (internal, new role) | Owns the queue of production requests. | Review complete requests fast; return incomplete ones with a reason. | Cannot approve security exceptions. |
| **Security reviewer** (internal) | Reviews data handling, residency and access scopes. | See the same information for every partner, in the same shape. | Has no authority to be bypassed by deal pressure. |
| **Platform support** (internal) | Answers integration questions. | Answer once, in the portal, and link to it. | Tires of repeating the same error-code answers. |

**Design consequence:** the developer is the primary user, and the developer may not be employed by
the partner company. Identity, invitation and permission therefore cannot assume a single corporate
directory.

---

## 3. Onboarding stages

Every partner organisation is in exactly one stage. The stage is visible to the partner, with the
owner and the next action.

```mermaid
stateDiagram-v2
    [*] --> Registered
    Registered --> SandboxProvisioned
    SandboxProvisioned --> IntegrationVerified
    IntegrationVerified --> ProductionRequested
    ProductionRequested --> SecurityReview
    SecurityReview --> AwaitingPartner : information requested
    AwaitingPartner --> SecurityReview
    SecurityReview --> Approved
    SecurityReview --> Rejected
    Approved --> Live
    Live --> Suspended
    Suspended --> Live
    Registered --> Withdrawn
    SandboxProvisioned --> Withdrawn
    IntegrationVerified --> Withdrawn
    ProductionRequested --> Withdrawn
    Withdrawn --> [*]
    Rejected --> [*]
```

| Stage | Entered when | Owner | Next action shown to the partner |
| --- | --- | --- | --- |
| `Registered` | Organisation and use case submitted and email domain verified | Partner | "Create your sandbox application" |
| `SandboxProvisioned` | Sandbox tenant and first credentials issued | Partner | "Run the three contract checks" |
| `IntegrationVerified` | All three checks pass against the sandbox | Partner | "Request production access" |
| `ProductionRequested` | Complete request submitted | Onboarding specialist | "We are checking your request" |
| `SecurityReview` | Reviewer picks up the request | Security reviewer | "Under review, decision by <date>" |
| `AwaitingPartner` | Reviewer needs information | Partner | The specific question |
| `Approved` | Scopes, residency and review accepted | Onboarding specialist | "Production credentials available" |
| `Live` | First successful production call recorded | Partner manager | "Integration live" |
| `Rejected` | Decision with a written reason and a path to reapply | Security reviewer | Reason and what would change the outcome |
| `Suspended` | Credentials revoked or contract inactive | Partner manager | Reason and contact |

---

## 4. User stories and acceptance criteria

### US-1 — Register the organisation and the use case

As a partner developer, I want to register my company and describe what we will build, so that I
can start without waiting for a call.

- **AC-1.1** Given a visitor on the partner portal, when they submit company name, legal entity
  country, company website, a business email address and a one-paragraph use case, then an
  organisation record is created in stage `Registered` with a reference.
- **AC-1.2** Given the email domain matches the company website domain, then the verification link
  is sent and the registration completes when it is used.
- **AC-1.3** Given the email is from a free provider (not the company domain), then registration
  proceeds but the organisation is flagged for manual verification before production, and the
  partner is told that this will add a review step.
- **AC-1.4** Given the company already exists as an organisation (matched on a verified domain or
  tax identifier), then registration does not create a second organisation; the user is invited to
  request access to the existing one, and the request is visible to the existing organisation's
  administrators.
- **AC-1.5** Given registration succeeds, then the partner developer can invite colleagues by email
  with a role of `developer` or `admin`; invitations expire in 7 days *(proposed)* and can be
  reissued.
- **AC-1.6** Given a registration is abandoned after submission, then it remains recoverable and
  the same email can resume it for 30 days *(proposed*) without creating a duplicate.

### US-2 — Get sandbox access and scoped credentials

As a partner developer, I want a sandbox tenant and credentials I control, so that I can build
without waiting for an engineer.

- **AC-2.1** Given an organisation in `Registered` with a verified domain, when a `developer`
  creates a sandbox application, then a sandbox tenant is provisioned with seed data and the
  organisation moves to `SandboxProvisioned`.
- **AC-2.2** Given an application is created, then a client identifier is shown, and the client
  secret is shown **once**, with a warning and a copy action. It is never retrievable again; only
  rotation is offered.
- **AC-2.3** Given the developer selects scopes, then each scope is presented with a plain-language
  description and the sandbox accepts only the scopes selected. Requesting an unknown scope is
  rejected at creation, not at call time.
- **AC-2.4** Given an application exists, then the portal shows its base URL, authentication
  method, rate limits, a copyable example request and the expected response for each selected
  scope.
- **AC-2.5** Given the developer creates a second application (for example, a second environment),
  then credentials are separate and revoking one does not affect the other.
- **AC-2.6** Given the sandbox is provisioned, then it can be reset to seed data by an `admin`, at
  most once every 24 hours *(proposed)*, with a confirmation that states what will be lost.

### US-3 — Prove the integration with machine-checked contract tests

As a partner developer, I want to know that my integration is correct before asking for production,
so that the review is about my data handling, not my HTTP client.

Three checks, run by the platform against the partner's application:

| Check | What it verifies | Pass condition |
| --- | --- | --- |
| **C-1 Authentication** | The client obtains a token and calls a read endpoint | HTTP 200 with a valid payload within the sandbox time limit |
| **C-2 Pagination and errors** | The client handles a page cursor and a deliberate `429` | Second page requested and a retry after the stated reset succeeds |
| **C-3 Webhook delivery** | The registered endpoint accepts a signed test event | Endpoint returns 2xx within 5 s and the signature is validated |

- **AC-3.1** Given the developer opens the contract check, then each check can be run individually
  and shows the request sent, the response received, and the failing assertion when it fails.
- **AC-3.2** Given a check fails, then the failure names the condition ("expected 200, received
  401") and links to the relevant documentation section. No generic "integration error".
- **AC-3.3** Given all three checks pass, then the organisation moves to `IntegrationVerified` with
  a timestamp per check, and the state is attributable to a specific credential.
- **AC-3.4** Given the developer rotates credentials after passing, then the checks are re-run
  automatically and the stage returns to `SandboxProvisioned` if a check fails. A verified state
  never refers to a revoked key.
- **AC-3.5** Given the partner needs to test failure handling, then the sandbox accepts a
  documented test header that forces a specific error code, and responses produced this way are
  marked as test-forced in the response body.
- **AC-3.6** Given a check fails 10 times in a row *(proposed)* on the same assertion, then the
  portal offers "ask onboarding" with the last request identifier pre-filled. The limit exists so
  the escalation path is offered, not to block retries.

### US-4 — Request production access

As a partner technical lead, I want to submit one complete request, so that the review starts on
the first attempt.

The request contains: environment and data residency, requested scopes per environment, expected
volume band, integration go-live date, support contact, data-flow description, security
questionnaire (fixed set), and an explicit confirmation that the sandbox checks passed.

- **AC-4.1** Given the organisation is `IntegrationVerified`, when a `developer` or `admin` opens
  the production request, then the requested scopes default to the sandbox scopes and any addition
  requires a written justification.
- **AC-4.2** Given a field is missing, then the request cannot be submitted, and the form states
  which sections are incomplete. Incomplete requests are not queued for review.
- **AC-4.3** Given the request is submitted, then it moves to `ProductionRequested` with a
  timestamp, a named owner and a stated decision date (5 business days, *proposed*).
- **AC-4.4** Given the reviewer needs more information, then the request moves to
  `AwaitingPartner`, the specific question is shown, and the decision clock pauses. The pause is
  visible with its reason.
- **AC-4.5** Given the request is rejected, then the reason is written, the partner sees what would
  change the outcome, and the organisation can submit a new request after 7 days *(proposed)*.
- **AC-4.6** Given the request is approved, then production credentials are created but **not**
  activated until the partner confirms the environment; activation is a separate, logged action.
- **AC-4.7** Given approval expires unused, then credentials are not created; approval is valid for
  30 days *(proposed)* and can be renewed by the same reviewer without a new security review.

### US-5 — See the state of the integration at any time

As a partner technical lead, I want the current stage and the next action, so that I can report
status without emailing anyone.

- **AC-5.1** Given an organisation exists, then the portal shows its stage, the owner of the current
  step (partner or platform), the next action, and the date of the last transition.
- **AC-5.2** Given the stage is `SecurityReview` or `ProductionRequested`, then the expected
  decision date is shown, based on business days in the reviewer's calendar.
- **AC-5.3** Given the decision date passes without a transition, then the portal states that the
  request is overdue and shows the escalation contact. It does not silently extend the date.
- **AC-5.4** Given any transition occurs, then an email and an in-portal notification are sent to
  the organisation's `admin` and `developer` users, and the transition is recorded with actor,
  timestamp, previous stage and new stage.
- **AC-5.5** Given the organisation has more than one application, then stage is per organisation
  and application status is shown per application, so a second environment does not reset the
  first.

### US-6 — Rotate and revoke credentials safely

As a partner developer, I want to replace a key without an outage, so that a rotation is routine.

- **AC-6.1** Given an application has an active secret, when a `developer` rotates it, then a new
  secret is created, the previous one remains valid for 24 hours *(proposed)*, and both are listed
  with creation and expiry timestamps.
- **AC-6.2** Given the overlap window is open, then both secrets authenticate successfully and the
  audit log records which one was used per request.
- **AC-6.3** Given a secret is revoked, then it is invalid for the next request, with no cache
  window. Revocation is immediate, including for a leaked key.
- **AC-6.4** Given an `admin` revokes production credentials, then the application moves to
  `Suspended`, the partner is notified, and a reason is required.
- **AC-6.5** Given a credential is suspected leaked, then a single action revokes it, rotates a
  replacement, and opens an incident record with the partner manager. No reviewer approval is
  needed to remove access.

### US-7 — Manage environments

- **AC-7.1** Given an organisation is `Approved`, then production and sandbox credentials are
  separate and cannot be used against the other environment; a production key used on sandbox
  returns `403` with a specific error code.
- **AC-7.2** Given the partner registers webhook endpoints, then each environment has its own
  endpoint and signing secret, and the portal shows the last delivery attempt with its response.
- **AC-7.3** Given a webhook endpoint returns errors for 24 hours *(proposed)*, then the partner is
  notified and the endpoint is marked degraded in the portal. It is not silently disabled.

---

## 5. Edge cases

| ID | Situation | Expected behaviour |
| --- | --- | --- |
| E-1 | Partner is an agency building for a customer, not the data owner | The organisation registers as the integrator and must name the data owner in the request. Residency and data-flow answers are validated against the named owner, and the owner's consent is recorded. |
| E-2 | Partner registers twice with different emails on the same domain | Second registration joins the existing organisation as a pending user; it does not create a parallel onboarding. |
| E-3 | Partner requests a scope it cannot justify | Request can be submitted with a justification field; reviewer can approve a subset. The partner sees which scopes were granted and which were refused, with reasons. |
| E-4 | Scope escalation after go-live | A new request is created for the added scopes only; existing production credentials keep working while the addition is reviewed. |
| E-5 | Suspected credential leak | Immediate revocation and rotation (AC-6.5); audit entries preserved; partner manager notified; no request to "wait for review". |
| E-6 | Commercial pressure to skip security review | No exception path exists in the product. Escalation is routed to the security owner with the written reason, and the decision is recorded on the request. |
| E-7 | Sandbox tenant is idle for 60 days *(proposed)* | Sandbox data is archived, credentials are disabled, and the organisation is notified 7 days before. Reactivation restores the organisation without re-registering. |
| E-8 | Partner abandons onboarding | Nudges at 7, 21 and 45 days; after 90 days the organisation is archived and can be reopened. No commercial follow-up is automated. |
| E-9 | Reviewer is unavailable near the decision date | The queue shows overdue requests to a backup reviewer; the decision date is recalculated only with a recorded reason. |
| E-10 | Partner's webhook endpoint is unreachable during the contract check | Check C-3 fails with the connection error; the partner can resend a test event without redoing C-1 and C-2. |
| E-11 | Partner's rate limit is exceeded during onboarding | `429` includes the reset time; the portal documentation states the limit per environment. Repeated `429` does not affect the verified state. |
| E-12 | Partner runs production and sandbox webhooks on the same URL | Allowed, with a warning: signing secrets differ and events cannot be distinguished by URL, only by payload and signature. |
| E-13 | Partner's owner leaves and no admin remains | Organisation is locked for changes until a new admin is verified by the partner manager; existing credentials keep working so a live integration is not broken by a staffing change. |
| E-14 | Legal entity changes after approval (merger, rename) | Stage returns to `SecurityReview` with the existing answers pre-filled; credentials are not revoked while the review is open unless the entity is different from the data controller. |

---

## 6. Out of scope

| Excluded | Why |
| --- | --- |
| Pricing, revenue share and commercial contracting | Runs in the existing partner agreement flow; the portal links to it, it does not replace it. |
| Digital signature of the partner agreement | Legal owns the signature process and its evidence. |
| Marketplace or directory listing | A separate discovery product; not needed to integrate. |
| SDKs for multiple languages | One reference snippet per selected scope in the portal; SDKs are a maintenance commitment without proven demand. |
| Self-service production keys without review | Removes the gate. The design shortens the review, it does not delete it. |
| Migration of existing partners | Manual in v1, 20 partners per week *(proposed)*, with a named owner per partner. |
| Custom scopes per partner | Every exception becomes a permanent contract. Gaps are collected and considered for the next API version. |
| Partner certification or badge programme | Nothing to certify until onboarding data exists. |
| Sandbox load or performance testing at production scale | Sandbox is a contract-compatibility environment, not a benchmark. Stated in the portal. |
| Per-partner SLA negotiation | Commercial, and it would make the review queue unfair by contract. |

---

## 7. Rollout plan

| Stage | Who | Duration | Gate to next stage |
| --- | --- | --- | --- |
| **0. Internal dogfood** | Two engineers acting as a fake partner, plus the onboarding specialist | 2 weeks | A full onboarding, including a deliberate rejection and a rotation, is completed without email |
| **1. Design partners** | 3 partners: one existing, one new, one agency | 4 weeks | All three reach `IntegrationVerified` without a call; review decisions inside the stated date |
| **2. New partners only** | All new registrations | 8 weeks | No onboarding ticket caused by missing portal information; email flow still available as fallback |
| **3. Migration** | Existing partners, 20 per week | Until complete | Each migrated partner confirms production still works; no credential issued twice |
| **4. Retire email onboarding** | Partner management | After migration | Written decision by partner management and security, not by product alone |

**Feature flag.** `partner.onboarding.selfserve`, per organisation. Existing partners are unaffected
until their migration slot. The email path stays available at every stage, because a partner
mid-onboarding during a rollout must not be stranded.

**Rollback.** Disable the flag: registration and sandbox creation stop, existing credentials and
organisations remain readable, production keys are untouched. A separate, deliberate action
revokes sandbox keys if they must be withdrawn. Rollback is never a data deletion.

**Communication.** Partner managers get the stage model and what they are expected to do (nothing
during review, escalation only when the portal says so). Security reviewers get the questionnaire
and the rubric. Support gets the error catalogue and the "ask onboarding" route.

**Dependencies.** Identity and organisation model that supports invited external users;
provisioning automation for sandbox tenants; machine-executable contract checks; audit log with
per-request key identification; notification service; the security rubric written down before the
review is automated.

---

## 8. Success metrics

No baseline exists at the time of writing. Targets are proposals for the pilot.

| ID | Metric | Definition | Target *(proposed)* | Source |
| --- | --- | --- | --- | --- |
| M-1 | Time to first successful call | Median time from verified registration to the first successful sandbox call | ≤ 1 business day | Provisioning log + API gateway |
| M-2 | Sandbox completion | Share of organisations that reach `IntegrationVerified` within 7 days of registration | ≥ 70% | Stage transitions |
| M-3 | Stage drop-off | Organisations that stop at each stage for more than 14 days | Track per stage; no target in v1 | Stage transitions |
| M-4 | Onboarding contacts per partner | Support tickets and emails attributable to onboarding, per organisation | ≤ 2 | Ticket system tag |
| M-5 | Decision time | Median business days from complete request to `Approved` | ≤ 5 | Request timestamps |
| M-6 | Overdue decisions | Share of requests past the stated decision date without a transition | ≤ 10% | Request timestamps |
| M-7 | Post-live configuration incidents | Production incidents in the first 30 days attributable to authentication or scope misconfiguration | Target 0; investigate every one | Incident records |
| M-8 | Security findings per review | Findings raised, by severity | Track; no target — a falling number can mean a weaker review | Review records |

**Counter-metrics.**

- M-5 must not improve by approving incomplete requests. The rejection rate and the reasons are
  reviewed monthly with security.
- M-4 must not improve by removing the ability to ask a human during a review. The escalation route
  is a requirement, not a leak.
- M-2 must not improve by lowering what "verified" means. The three checks are the definition.

**Decision rule.** If M-1, M-2 and M-5 meet target with M-7 at zero, proceed to migration. If M-2
fails while M-1 succeeds, the check design is the problem: developers get past registration and
then stall, which points at documentation or at C-2 specifically. If M-6 fails, the review queue is
understaffed and the product cannot fix it — the decision date becomes a commitment the
organisation cannot keep.

---

## 9. Open questions

| ID | Question | Owner | What unblocks it |
| --- | --- | --- | --- |
| Q-1 | Who has authority to approve a scope subset, and is that recorded as a decision or as a comment? | Security + Product | Agree the rubric and the audit requirement before stage 1 |
| Q-2 | Can read-only production scopes be auto-approved after the contract checks pass? | Security | A written risk decision; the mechanism exists either way |
| Q-3 | Which data-residency options are offered in v1? | Platform + Legal | Confirm which regions are actually provisioned |
| Q-4 | Does the agency model (E-1) need its own organisation type, or is a named data owner enough? | Product | Two agency conversations during the pilot |
| Q-5 | What is the retention period for sandbox data after archival? | Security + Legal | Written decision before GA |
| Q-6 | Is the "onboarding specialist" a real role with capacity, or a rotation of support? | Partner management | Staffing decision before stage 2 |
| Q-7 | Should rejection reasons be templated? | Onboarding + Security | Sample 20 rejections and check whether free text is actionable |

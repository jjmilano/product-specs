# Self-service ticketing in a B2B customer portal

> **Sample specification.** Fictional scenario, written to demonstrate method. No real company,
> customer, endpoint, price or internal metric appears in this document. Numbers marked
> *(proposed)* are placeholders to be confirmed with engineering.

| | |
| --- | --- |
| **Status** | Draft for review |
| **Version** | 0.3 |
| **Owner** | Product (José Milano) |
| **Reviewers** | Engineering lead, Support operations, Security, Customer success |
| **Scope of release** | Web portal, desktop and mobile browsers. No native app. |

---

## 1. Problem

### Current state

Customers of the platform contract several services — connectivity, voice, security — across
several sites. The portal shows contract data, invoices and service status. It has no way to
report a problem. Every incident therefore starts in a channel that was not designed to carry
structured information:

- an email to a shared support address, or
- a phone call to the account manager or the support line.

### Consequence

1. **Triage starts from prose.** The agent has to ask for the service, the site, the start time
   and the impact before the ticket can even be routed. That conversation happens on every
   incident, with every customer, in a different format.
2. **Context is lost between channels.** A customer describes the issue by phone, is asked to
   send details by email, and the eventual ticket carries neither the original description nor
   the promise made on the call.
3. **The customer cannot see progress.** Status lives in the agent's tool. The customer's only
   way to learn anything is to ask again, which adds load to the same queue they are waiting on.
4. **Nothing is measurable.** Without a ticket created by the customer, there is no timestamp for
   "reported", no record of what was asked, and no way to separate "we were slow" from "we were
   told late".

### What we do not know yet

We have no baseline for the volume split between phone and email, no measured first-response time
for email-originated incidents, and no data on how often the same incident is reported twice
through two channels. The targets in section 8 are therefore targets, not improvements over a
known number.

<!-- TODO: José — before build, pull 90 days of incident volume by channel and the rework rate
     (tickets that needed a follow-up question before triage). Without it, section 8 stays
     aspirational and the pilot cannot be evaluated. -->

### Why this shape of solution

The cheapest fix would be a mail-to-ticket parser. It was considered and rejected for v1: it
improves the agent's experience while leaving the customer in a channel where they cannot see
status, and it cannot enforce the fields that make a ticket triageable. The portal form costs the
customer three minutes once and removes the follow-up question.

---

## 2. Users

| Role | Who | Goal | Permission |
| --- | --- | --- | --- |
| **Customer operations contact** (primary) | Coordinates incidents for one or more sites at a customer company. Not technical. Works during an outage, often on a phone. | Report a problem once, with enough detail that nobody calls back to ask what broke. | `tickets.create`, `tickets.view_own`, `tickets.comment` |
| **Customer account administrator** | Owns the customer's portal users and contracts. | See every open ticket for the company and know who is handling it. | `tickets.view_account`, `users.manage` |
| **Support agent** (internal) | Receives and works the ticket. | Get a ticket that is already routed, classified and complete. | Internal tooling |
| **Support supervisor** (internal) | Owns queue health. | See whether self-service tickets are better or worse than email ones. | Internal tooling |

Two things follow from this and constrain the design:

- The form is completed **during an incident**, possibly from a phone, possibly by someone whose
  own service is degraded. It must be short, resumable and forgiving.
- The customer does not know internal priority codes. Severity is expressed as consequences
  ("service unavailable", "degraded", "question"), and the mapping to internal priority is a
  server-side rule that the customer never sees.

---

## 3. User stories and acceptance criteria

Story numbering is stable. Criteria are numbered `AC-<story>.<n>` and each one is independently
testable.

### US-1 — Open a ticket from a contracted service

As a customer operations contact, I want to start a ticket from the service it concerns, so that
the context is attached without me retyping it.

- **AC-1.1** Given a customer user with `tickets.create` and at least one active service, when
  they open a service card in the portal, then an "Open a ticket" action is available on that card.
- **AC-1.2** Given the customer starts from a service card, when the form opens, then service,
  contract, site (if the service has exactly one site) and the customer's contact details are
  pre-filled and visible; the customer can change the site.
- **AC-1.3** Given the customer starts from the general "Support" section instead, when the form
  opens, then the service selector lists only services the account has active contracts for.
- **AC-1.4** Given all required fields are valid, when the customer confirms, then a ticket is
  created with a human-readable reference, status `Received`, and it appears in "My tickets"
  within 5 seconds of the confirmation being shown.
- **AC-1.5** Given the account has no active service (all in provisioning or terminated), when the
  user opens the Support section, then the create action is disabled, the reason is stated, and
  the account manager's contact route is shown. The user is not left with a dead end.
- **AC-1.6** Given the account's contract is suspended for payment, when the user opens a ticket,
  then creation is allowed and a neutral notice states that response times may be affected.
  Support is not withheld as a collection tool.

### US-2 — Describe the incident in a form that produces a triageable ticket

As a customer operations contact, I want the form to ask only what triage needs, so that I finish
in minutes and the agent does not have to call me back.

Fields, in order: category (from a fixed list), severity (expressed as consequence), affected
service, affected sites (multi-select), start time, description (max 5,000 characters), optional
attachments.

- **AC-2.1** Given the customer selects category "Service unavailable", when the form validates,
  then start time and at least one affected site are required.
- **AC-2.2** Given the customer selects category "Question" or "Configuration request", then start
  time is optional and the severity selector is not shown.
- **AC-2.3** Given the customer chooses a severity, then each option is labelled with a
  consequence in the customer's language ("Service unavailable for all users", "Degraded",
  "Question"), and no internal priority code (P1/P2/…) is displayed anywhere in the flow.
- **AC-2.4** Given the customer submits a description shorter than 40 characters, then submission
  is blocked with a message describing what is missing, not with a generic "invalid field".
- **AC-2.5** Given the customer enters a start time, then it is captured with an explicit time zone
  (the browser's, changeable), stored in UTC, and shown back in the customer's local time.
- **AC-2.6** Given the ticket is created, then the internal record carries category, severity,
  affected services and sites, reported-at timestamp, channel `portal`, and the customer's locale.
  Fields the customer did not provide are empty, not guessed.

### US-3 — Avoid creating a duplicate of an incident already reported

As a customer operations contact, I want to see whether this incident is already open, so that I
add information to the existing ticket instead of opening a second one.

- **AC-3.1** Given the customer has entered service and category and is about to submit, when the
  portal checks for possible duplicates, then it looks for open tickets on the same account and
  service in the same category created within the last 7 days *(proposed)*.
- **AC-3.2** Given one or more possible duplicates exist, then up to 3 are shown with reference,
  status, last update and the last public comment, before the submit action completes.
- **AC-3.3** Given the customer selects an existing ticket, then no new ticket is created; the
  customer's description is added as a comment on the selected ticket and the customer is shown
  its current status.
- **AC-3.4** Given the customer selects "This is a different issue", then submission proceeds and
  the new ticket records that duplicate suggestions were shown and dismissed.
- **AC-3.5** Given the duplicate check fails or times out (2 s, *proposed*), then the check is
  skipped silently and submission proceeds normally. A failed convenience check never blocks a
  report of an outage.

### US-4 — Follow a ticket without asking a human

As a customer operations contact, I want to see status and history, so that I do not have to call
to ask whether anyone is working on it.

Ticket statuses and allowed transitions:

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> InAnalysis
    Received --> Cancelled
    InAnalysis --> WaitingOnCustomer
    InAnalysis --> Scheduled
    InAnalysis --> Resolved
    WaitingOnCustomer --> InAnalysis
    WaitingOnCustomer --> Cancelled
    Scheduled --> InAnalysis
    Scheduled --> Resolved
    Resolved --> Closed
    Resolved --> InAnalysis
    Closed --> InAnalysis : reply within 14 days
    Closed --> [*]
    Cancelled --> [*]
```

- **AC-4.1** Given a ticket exists, when the customer opens "My tickets", then tickets they created
  or watch are listed with reference, service, status, last update and whether a reply is expected
  from them.
- **AC-4.2** Given the status is `Waiting on customer`, then the detail view states what is needed
  and the date after which the ticket will be closed if there is no answer (10 calendar days,
  *proposed*), and the list marks the ticket as awaiting the customer.
- **AC-4.3** Given the status is `Resolved`, then a resolution note written for the customer is
  shown, and the customer can reply ("not solved") to return it to `In analysis` or confirm
  closure.
- **AC-4.4** Given a ticket has been `Resolved` for 5 calendar days without a customer reply, then
  it moves to `Closed` automatically and a notification is sent once. No further reminders.
- **AC-4.5** Given a `Closed` ticket receives a customer reply within 14 calendar days, then it
  reopens to `In analysis` with the same reference and the previous history intact.
- **AC-4.6** Given a `Closed` ticket receives a reply after 14 calendar days, then the customer is
  offered a new ticket that references the closed one; the old ticket is not modified.
- **AC-4.7** Given the customer is an account administrator, then "All account tickets" shows every
  ticket for the account with filters for site, service, status and assignee.
- **AC-4.8** Given the customer has only `tickets.view_own`, then tickets created by colleagues are
  not visible in list, detail, search or export. Permission is enforced server-side, not by hiding
  UI.

### US-5 — Recover when a submission result is unknown

As a customer operations contact, I want to know whether my report arrived, so that I do not open
the same ticket three times during an outage.

- **AC-5.1** Given the customer confirms a submission, then the request carries a client-generated
  idempotency key that is stable for that draft, including across retries and page reloads.
- **AC-5.2** Given the submission request times out or the network drops, then the portal shows
  "We could not confirm that your report arrived", displays the draft reference, and offers
  **Check status** as the primary action. It does not offer a plain "Submit again".
- **AC-5.3** Given the customer uses **Check status** and the ticket was created, then the portal
  shows that ticket.
- **AC-5.4** Given the customer uses **Check status** and no ticket exists, then the portal offers
  to resend with the same idempotency key, and exactly one ticket is created however many times
  the resend is used.
- **AC-5.5** Given the same idempotency key reaches the server twice, then the second request
  returns the first ticket's reference with a success status, not an error and not a second ticket.
- **AC-5.6** Given the customer's session expires while the form is open, then the draft, including
  attachments already uploaded, is preserved locally for 24 hours *(proposed)* and restored after
  sign-in, with a banner stating that it was restored and not submitted.
- **AC-5.7** Given two browser tabs are submitting the same draft, then a second live submission is
  rejected with a message pointing at the ticket created by the first.

### US-6 — Attach evidence

As a customer operations contact, I want to attach a screenshot or a log, so that the agent sees
what I see.

- **AC-6.1** Given the customer attaches files, then up to 5 files of up to 10 MB each
  *(proposed)* are accepted, in PNG, JPEG, PDF, TXT, LOG, CSV, XLSX, DOCX and ZIP.
- **AC-6.2** Given a file exceeds a limit or has a disallowed type, then it is rejected before
  upload with the specific reason and the limit.
- **AC-6.3** Given an upload fails, then that file can be retried independently and the rest of the
  form is not lost.
- **AC-6.4** Given a file fails the malware scan, then the ticket is still created without that
  file, and the customer is told which file and why. A bad attachment does not lose the report.
- **AC-6.5** Given files are attached, then the ticket detail lists name, size, upload time and
  uploader, and the customer can remove an attachment before submission but not after the ticket
  is created.
- **AC-6.6** Given the customer uploads a file, then an inline notice states that attachments are
  visible to their company's portal users with access to the ticket, and that third-party personal
  data should be redacted.

### US-7 — Hand a ticket to a colleague

As a customer operations contact going off shift, I want a colleague to follow the ticket, so that
the incident does not wait for me.

- **AC-7.1** Given a user with access to a ticket, when they add a colleague as watcher, then the
  colleague receives notifications and sees the ticket in their list.
- **AC-7.2** Given the watcher is added, then the ticket history records who added whom and when.
- **AC-7.3** Given the account administrator removes a user from the portal, then that user's
  watcher entries are removed and the tickets they created remain, attributed to the account.

---

## 4. Edge cases

Behaviours are decisions, not open questions. Where a decision is deferred, it says so.

| ID | Situation | Expected behaviour |
| --- | --- | --- |
| E-1 | Service is in provisioning and has no contract number yet | Ticket creation allowed from the account level, with the service attached as "in provisioning". The agent routes it as a delivery question, not an incident. |
| E-2 | Customer has 200+ sites | Site picker is searchable and paginated; the last used site is proposed first. Selecting "all sites" is a single option that sets the impact scope explicitly. |
| E-3 | Same incident reported by two different users at the same company | Duplicate check is account-wide, not user-wide, so the second user sees the first ticket. If both submit before either exists, both tickets are created and the agent merges them; the merge is visible in both histories. |
| E-4 | Portal is entirely unavailable during an outage | The error page shows the support phone number and a plain email address, and states that a ticket can be opened there. Service status page is linked. |
| E-5 | Ticket is created but the confirmation email fails to send | The ticket exists and the reference is shown in the UI. The notification is retried by the messaging job; a failed email never rolls back the ticket. |
| E-6 | Customer writes in a language other than the portal locale | The text is stored and shown as written; no automatic translation in v1. The locale is recorded so the agent can route to a speaker. |
| E-7 | Description pasted from a monitoring tool exceeds 5,000 characters | Input is capped, with a counter and guidance to attach the full log as a file. Pasted content is not silently truncated on submit. |
| E-8 | Attachment contains a customer's end-user personal data | Notice at upload (AC-6.6). Retention follows the ticket retention policy; deletion requests are handled by the existing data-subject process, not by this feature. |
| E-9 | Customer's browser clock is wrong, so the start time is in the future | Client-side warning, submission allowed, server stores the reported value and flags the anomaly for the agent. |
| E-10 | User loses `tickets.create` mid-session (permission changed by admin) | The next action returns a permission error with an explanation and the form content is preserved locally, so it can be submitted after the permission is restored. |
| E-11 | Account administrator leaves the company | Their watcher entries are removed; the tickets remain with the account. A reminder to review portal users is sent to the remaining administrators monthly. |
| E-12 | Agent reassigns the ticket to another team | The customer sees the team's public name and the change in the timeline, not internal queue or agent identifiers. |
| E-13 | Customer replies to a notification email instead of the portal | In v1 the reply is not ingested. The email states that replies are not tracked and links to the ticket. |
| E-14 | Ticket is open for 30 days without resolution | It stays open; a weekly internal escalation review is a support-process concern, not a product rule. No automatic closure. |

---

## 5. Out of scope

Explicitly excluded from this release. Each one is a separate decision.

| Excluded | Why |
| --- | --- |
| SLA computation, credits and contractual penalties | Requires contract data and finance sign-off; the portal shows status, not entitlement. |
| Live chat and agent handover | Different operational model; would duplicate the ticket as the record of truth. |
| Field dispatch and technician scheduling | Separate product area with its own data model. |
| Change requests and maintenance windows | A different flow with approval and calendar semantics; forcing it into the incident form would produce worse tickets for both. |
| Billing disputes and invoice questions | Routed to the account manager by contract; not support's queue. |
| Email-to-ticket ingestion | Rejected for v1 (section 1); reconsider after portal adoption is measured. |
| Bulk ticket import for customers migrating from another provider | One-off operational work; handled by support with a scripted import. |
| Custom fields per customer | Every customer would ask for their own required fields, and triage would lose its common shape. |
| Automatic triage or suggested resolution from ticket text | No model in this release; the value is unproven and the failure mode (wrong routing at scale) is expensive. |
| Native mobile app | The portal is responsive; a native app is a separate investment. |
| Ticket export for the customer | Data-portability requirement, tracked separately. |

---

## 6. Rollout plan

| Stage | Who | Duration | Gate to next stage |
| --- | --- | --- | --- |
| **0. Internal dry run** | Support operations, product, engineering | 1 week | Every team member opens a ticket through the form and the resulting ticket is triageable without a follow-up question |
| **1. Pilot** | 5 accounts: 2 small, 2 multi-site, 1 that works in a second language | 4 weeks | ≥ 60% of those accounts' incidents arrive through the portal *unprompted*; no increase in duplicate tickets; agents report equal or better information |
| **2. General availability** | All accounts | — | Pilot exit criteria met and the support team confirms staffing assumptions |
| **3. Email channel review** | Product, support | After 8 weeks of GA | Decision on whether to keep, automate or retire the support email address |

**Feature flag.** `portal.ticketing.enabled`, evaluated per account. Off by default; the Support
section is hidden entirely when off, not shown disabled.

**Rollback.** Turn the flag off per account or globally. Tickets already created stay readable and
commentable by agents; the customer's list is hidden, and the confirmation emails continue to carry
the reference. No data is deleted as part of a rollback. Rollback is a one-person action, not a
release.

**Communication.** Account administrators receive a short note with a 90-second recording of the
flow and a one-page PDF for their own users. Support agents get a 30-minute session on the new
fields and the duplicate merge. No announcement to end users of the customer companies; the
customer's administrator decides how to introduce it.

**Training material is a deliverable**, not an afterthought: if the agent cannot explain the
severity labels, the customer will pick the wrong one.

**Dependencies.** Service and site data must be readable by the portal from the contract system
(read-only); notification templates exist; the ticket system accepts tickets from a new channel
with an idempotency key; malware scanning is available for uploads.

---

## 7. Success metrics

No baseline exists at the time of writing (section 1). Targets are proposals to validate during
the pilot, and every metric has a stated source so it can be checked.

| ID | Metric | Definition | Target *(proposed)* | Source |
| --- | --- | --- | --- | --- |
| M-1 | Portal share of incidents | Incidents opened through the portal ÷ all incidents from pilot accounts | ≥ 40% by week 4 of GA | Ticket system, channel field |
| M-2 | Time to submit | Median time from opening the form to confirmation | ≤ 3 minutes | Product analytics event pair |
| M-3 | Triage-complete rate | Tickets that reach `In analysis` without an agent asking for missing information | ≥ 80% | Support tag "info requested" |
| M-4 | Duplicate rate | Tickets merged or closed as duplicate ÷ tickets created | ≤ 5% | Ticket system |
| M-5 | Self-service status checks | Sessions that view a ticket detail without contacting support in the following 48 h | Track only; no target in v1 | Analytics + CRM contact log |
| M-6 | Submission recovery rate | Uncertain submissions resolved by **Check status** without a duplicate | ≥ 95% | Idempotency log |

**Counter-metrics.** These exist to stop the obvious wrong optimisation:

- M-2 must not improve at the cost of M-3. A faster form that produces worse tickets is a worse
  form.
- M-1 must not improve because the phone number was hidden or the email address stopped being
  answered. Channel availability is checked monthly during the pilot.
- M-4 must not improve by blocking legitimate second reports. The "different issue" path (AC-3.4)
  is measured, not discouraged.

**Decision rule.** If, at the end of the pilot, M-1 and M-3 are met and M-4 is within target, go to
GA. If M-3 fails while M-1 succeeds, the form is wrong and gets one revision before GA. If M-1
fails while M-3 succeeds, adoption is the problem — investigate communication and entry points
before adding features.

---

## 8. Open questions

| ID | Question | Owner | What unblocks it |
| --- | --- | --- | --- |
| Q-1 | Is severity a customer-facing choice at all, or should the portal ask impact questions and derive severity? | Product + Support | A/B in the pilot with two severity presentations |
| Q-2 | Who owns the resolution note quality? A bad note reopens tickets. | Support operations | Agree a template and a review sample of 20 tickets per week |
| Q-3 | What is the attachment retention period, and does it follow the ticket or its own policy? | Security + Legal | Written retention decision before pilot |
| Q-4 | Can an account administrator open a ticket on behalf of a user who has no portal access? | Product | Decide before GA; affects the permission model |
| Q-5 | Which second language is required for the pilot, and does the agent pool cover it? | Customer success | Confirm staffing for the pilot cohort |
| Q-6 | Does a customer reply by email need to be ingested after all? | Product + Support | Measure E-13 volume during the pilot |
| Q-7 | Is a ticket reference stable enough to be quoted on a phone call, or does it need a shorter alias? | Support operations | Test with 10 agents reading references aloud |

# Sales CRM and meeting intelligence

## Context
Sales ran on a booking tool, a shared spreadsheet and memory. A prospect booked a call, someone took it, notes were written if there was time, and whether that call ever turned into a paying student was a question nobody could answer the same way twice. There was no shared view of who owned a lead, what had been said, or what was owed next.

I built the CRM that replaced it. It is the largest system I have designed: a single operational object, around ninety serverless functions, and roughly sixty-five scheduled jobs.

## What I built

| Layer | What it does |
|---|---|
| Ingestion | Booking webhooks, a reconciliation pull that repairs anything a webhook dropped, manual entry, a two-way sync with the legacy sheet the team still used, and read-only mirrors of applications and payments from the commercial systems |
| The meeting record | One table is the operational system. Booking facts, raw payload, attendance evidence, analysis, scoring, attribution, follow-up slots, owners and lifecycle all hang off it |
| Lifecycle | Ten stages from new lead through nurturing and opportunity to converted and post-conversion, with dead, reactivation and unsubscribed as side states |
| Ownership | A self-claim model enforced in the database, not the interface |
| Meeting intelligence | Attendance decided from evidence, transcript analysis, lead scoring, commitment extraction, pre-call prep briefs |
| The agent layer | A rule engine that decides the next action, composers that draft it, and gates that decide whether it may be sent at all |
| Reporting | Pipeline, funnel, per-person performance, conversion evidence and attribution, computed live from the records rather than stored |

## Entity resolution and ingestion
A lead is not a row somebody types. It is assembled.

Every webhook payload is written to a log **before** its signature is checked, so a malformed or hostile payload is still evidence rather than a gap. Verification is then strict: when a signing key is configured, a failed signature is terminal and must not fall through to a weaker check, because anything softer lets a forged payload through.

Deduplication keys on the booking's own identifier, so replays update in place. Reschedules are tracked two ways: the explicit signal when the booking tool sends one, and a heuristic for when the prospect simply books a fresh slot. That heuristic only links a prior meeting that is earlier in real time, still open, and carries **no attendance evidence at all** — a recorded no-show is treated as already decided and left alone.

Booking forms drift. Someone renames a question and a field silently stops arriving. So the question labels are learned: every label seen is registered, a daily watcher looks for schema changes, and a backfill repairs blank fields historically without any AI involvement.

Enrichment is a ladder, strongest evidence first: an explicit answer, then the country implied by the dialling code, then the country implied by the timezone. A language model is allowed to fix casing and typos only, under an instruction never to invent, translate or change meaning, and it is skipped entirely when the AI switch is off — by then the booking is already saved.

## Assignment is a human act
The loudest decision in the codebase is that **nothing is assigned automatically**. No round robin, no territory rules, no "first active owner" fallback, and no system-authored owner rows. The reason is written down: automatic assignment had quietly routed every lead to one person.

What replaced it is a claim model enforced by row-level security rather than by screens:

- A member may insert an assignment row only for themselves, only if they are active staff, and only when the meeting has no owner yet.
- An existing owner may add a co-owner. Anyone may release themselves.
- Administrators get the full picker.
- Every active member can **see** every assignment, on purpose, so unowned work is visible to the whole team.

The cost of refusing to auto-assign is that work can sit unclaimed. That cost is paid with visibility instead of routing: a notification fires to everyone when a new meeting has no owner, a nudge job chases unowned work, a dashboard panel lists what is up for grabs, and a message with a single "assign me" button lets someone claim a lead from their phone.

Who *ran* the call is kept as a separate concept from who *owns* the lead, and from whose calendar it landed on. These three get conflated everywhere and the reporting is wrong forever after. Here the attendee roster proposes who took the meeting and a human confirms it.

## Service levels as idempotent work
The follow-up discipline is not a reminder email. It is a nightly sweep that turns each clause of the sales standard operating procedure into a task with a deterministic key, inserted with "do nothing on conflict" so the sweep is safe to run forever:

- Proposal cadence tasks at day four, ten and eighteen, raised only when the last contact predates the due day.
- A thirty-day forcing function: a deal sitting in an early stage with no reply must be lost or parked, because it cannot stay warm indefinitely.
- A twenty-four hour service level on meeting notes, routed to whoever ran the call.
- A proposal expiry warning, worded in the task as a reason to call rather than a threat.
- A gate well before a programme starts that forces confirm, rescue, postpone or convert.

Separately, an outbound message with no reply, no open draft and no open task becomes a follow-up task after a few days, and any inbound reply creates exactly one draft task per meeting.

## Attendance decided from evidence
Whether someone attended is the number everything else rests on, so it has a single decider with a four-rung ladder and an explicit bias.

1. **Roster match.** An exact address match with a minimum stay, or a fuzzy name match with a longer minimum stay. Before matching it removes note-taking bots by name and address pattern, and removes likely hosts by sender address, company domain and staff names.
2. **Substitute attendee.** A non-host human on the same organisational domain who stayed long enough, optionally confirmed by a model asked only whether that person represented the invitee's organisation.
3. **Transcript judge**, with a hard guardrail: if the conferencing tool reports zero non-host humans, the judge is not consulted at all. Summary text alone can be generic, recycled or hallucinated, and is not proof that anyone was in the room. Below a confidence floor the result becomes a no-show flagged for human review.
4. **No evidence is a no-show.**

The policy is written plainly: zero guests means no-show, no exception, and bias to no-show when uncertain. Cancellations from the booking tool are authoritative and skipped entirely. Evidence columns are centralised in one exported list with a comment requiring any new column to be registered there, because the failure mode is a new signal that only half the system knows about.

Collection prefers the transcript API over cloud recordings, because most calls are not recorded while the transcript still exists. Matching is restricted to a bounded window around the scheduled occurrence and requires substantive content, so a reused meeting link cannot fabricate a conversation. A sweeper force-decides anything long past its end time, so nothing sits as "scheduled" forever.

## The agent layer, and what it is not allowed to do
The decision engine is a **pure rule function**, deliberately not a language model. Given a meeting, a trigger and the email history it returns the next lifecycle state, the next action, the content type, a next contact date and its reasoning. Rules run in priority order: unsubscribe is terminal, a hard decline is terminal, a reply moves the lead to opportunity, repeated no-shows retire the lead with a reactivation date, otherwise a three-step follow-up chain with widening gaps, then a four-step nurture rotation, then retirement.

The handler has hard locks. It never sends email. It never marks a lead converted. It returns early on unsubscribed and on converted, because a converted lead is human-owned. Every decision is appended to an immutable log with the before and after state, the reasoning and the confidence, and that log is visible in the interface — so when the system does something surprising, the answer to "why" is a record, not a guess.

Language models are used, but fenced:

- Always through a strict tool-call schema or a JSON response format. Never free-text parsing.
- The canonical links are pinned in code so a composer cannot invent one.
- Programme names and fees are read live from the catalogue, and **if that read fails the run drafts nothing** rather than quoting a stale price.
- Deterministic post-processing enforces the greeting, the closing order and a house style rule about punctuation, after the model has written.
- Context is capped, and one organisation is never shown another's programme.

The one-step-at-a-time gate deserves its own mention: no agent may produce the next message while a draft or an open task already exists for that lead. Human revision deliberately bypasses it. And the whole chain is gated behind a thank-you root, so every lead has exactly one conversation thread rather than several parallel ones.

The safety layer around all of this is large enough to be its own write-up: [Automation safety engineering](../05-Automation-And-AI/Automation-Safety-Engineering.md).

## Reporting that survives being checked
Headline numbers are computed from live records through role-checked functions, not stored. One materialised view exists as a cache, refreshed hourly and hidden from the API behind a wrapper.

Conversion attribution is segment-aware, which is the part most systems get wrong. A prospect who is a student or parent converts as an individual: the count is zero or one, matched on the applicant and the institution code. A prospect who holds a school role converts in bulk: the institution's applications inside a window around the meeting. Crediting a school's whole intake to one parent, or one student to a principal, is the kind of error that discredits a dashboard permanently.

The canonical evidence layer allows one completed, non-internal meeting per application, resolves a default owner through a documented order, keeps received-date and meeting-date metrics strictly separate, and accepts only confidence-one institution aliases. It exists because independently rebuilt drill-downs disagreed with headline totals, which is the moment a reporting system stops being believed.

A product-level rule runs through the whole interface: **no currency amounts anywhere**. The system tracks applications and paid students. The money columns exist in the database in minor units and are never converted at rest, but the screens show counts. One helper even refuses to render a derived zero as "0", because that reads as "worth nothing" rather than "not quoted".

## Decisions worth noting
- **Missing attribution is stored as nothing, never as "direct".** A convenient default had filled the reports with fabricated direct traffic, and a migration exists purely to delete it. An untagged link is honestly unknown.
- **The procedure beats deduplication.** Deals are keyed by institution *and* programme. A trigger refuses cross-programme merges and the interface must surface the database's refusal verbatim, never swallow it and never retry with a looser key. One institution running two programmes having two records is the correct state, not a defect. The report that lists them is for a human to read, never an automatic fix target.
- **A real state machine.** Stages advance one at a time, and the advance collects *all* blockers before raising one readable exception, rather than failing on the first.
- **Asymmetric fail-safes, chosen per risk.** Sending fails open so a database hiccup cannot silently stop every follow-up forever; automatic drafting fails closed because an unwanted draft is worse than a late one; attendance biases to no-show; alerts fail closed when an identity cannot be resolved.
- **One write path per concern.** One attendance decider, one attribution helper, one conversion view, one alert policy shared by two senders, one navigation file, one module allowed to impersonate a mailbox.
- **Bug-driven rules are written down with their cause.** The decision log reads as cause and effect: the activity view that made the leaderboard take seventeen seconds, the model-worded deduplication keys that produced near-duplicate tasks by the thousand, the mirrored source rows that doubled every count, the greeter bot that excluded itself by display name and so hid the very person it was waiting for.
- **Nothing is hard-deleted.** Merges are soft, history is appended, and the logs of decisions, edits, syncs, matches and webhooks are immutable.

## What I'd change
Two things. The decision log is split across four places — a memory directory, directory-scoped instruction files, dated plan files and a roadmap — and finding the rule that governs a given file takes longer than it should. I would collapse it to one indexed source.

And the procedure-driven pipeline is built ahead of adoption. The mechanism is sound and tested; the team is still working primarily through the meetings core. Building ahead of demand is a real cost, and I would now sequence it behind a committed user.

## Related
[Automation safety engineering](../05-Automation-And-AI/Automation-Safety-Engineering.md) covers the gates and switches. [Attribution and conversion measurement](Attribution-And-Conversion-Measurement.md) covers the numbers. [Platform estate architecture](../02-Data-And-Backend/Platform-Estate-Architecture.md) explains the shared backend this runs inside.

## A note on numbers
No volumes, conversion rates, pipeline values or revenue figures appear here. They are company data. Counts of jobs, functions and stages describe the design, not the business.

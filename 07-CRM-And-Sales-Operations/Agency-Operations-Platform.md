# Agency operations platform: a production pipeline with a real gate

## Context
Built for a digital marketing agency, outside the education work. Creative production ran on message threads: a client asked for an asset, somebody made it, somebody else reviewed it if they remembered, and revisions were argued about from memory. Nobody could say which stage work was stuck in, or which client was quietly consuming three times the agreed revisions.

It is a smaller and more conventional system than the sales platforms, and I include it because the interesting parts are in the constraints rather than the scale.

## What I built
Clients, projects and tasks moving through an enforced production and quality pipeline, plus a team roster, attendance and leave, notifications and analytics.

Tasks move through six stages: assigned, in progress, submitted for review, changes requested, approved, delivered. Assets are typed, so a landing page, an emailer, a social creative and a printed standee are distinguishable in reporting rather than all being "design work".

## Three decisions worth the write-up

### The quality gate is a database trigger
A task cannot reach approved unless manager review and design review have both passed. This is not validation in the interface — it is a trigger that raises an exception before the update commits. No client, no script, no well-meaning bulk edit and no future developer can route around it.

The video review field is **nullable on purpose**, so the video stage is genuinely optional rather than a stage every task has to fake-pass. Making an optional step mandatory-but-skippable is how a gate becomes theatre.

### Stage durations are intervals, not timestamps
The obvious design is a column per stage with a timestamp. The better one is a log of stage entries with an entered time, an exited time and a computed duration. The status-change trigger closes the open row, computing its duration, before opening the next.

A partial index over the still-open row makes "which stage is this task in right now" a single index hit rather than a scan. Two views sit on top: one lists tasks past a configurable threshold for their current stage, one averages durations by asset type, stage, manager and assignee.

The thresholds are **data, not code** — seeded per stage and editable by the founder. A bottleneck definition that requires a deployment to change is a bottleneck definition nobody tunes, so nobody uses the report.

### Scope creep becomes a queryable flag
Every revision is recorded with a source — internal or client — and a reason from a fixed list. A trigger increments the right counter and raises a flag once client-requested revisions pass a cap.

That turns the most awkward conversation in agency work from a dispute about memory into a row with a number in it. The reason codes are what make it analysable: "client changed their mind" and "brief was wrong" are both revisions and they mean opposite things about who should pay.

## Access control
Roles live in their own table, never as a column on the user profile, with every policy calling a stable, security-definer predicate. That gives three consistent visibility tiers across every object — founder sees everything, manager sees their projects, member sees their own — without recursive policy lookups, and it means a role can never be escalated by a profile update.

## Roster-first identity
The team roster is populated independently of accounts, so external contractors can be modelled and assignments planned before anyone has signed in. A trigger claims the matching roster row when a profile is created.

Worth being honest about: the match is exact on address and happens once. Someone who signs up with a different address leaves an unlinked roster row and no error. I would add a reconciliation view for unlinked roster rows rather than trusting a single-shot trigger.

## What I'd change
The database stage enum and the interface's stage labels have drifted apart — the interface grew stages the enum never gained. That is exactly the "one renderer" failure I design against elsewhere, appearing in a project that never got a written decision log. The lesson generalises: the project without the decision log is the project where the drift happened.

## Related
[Automation safety engineering](../05-Automation-And-AI/Automation-Safety-Engineering.md) and [Building processes from scratch](../06-Process-Design/Building-Processes-From-Scratch.md).

## A note on numbers
No client names, team members, project volumes or commercial terms appear here.

# The automated communication engine

## Context
An applicant who does not pay is not a lost cause, they are an unanswered question. Chasing them was a person's morning job, done inconsistently, and the inconsistency was invisible — nobody knew which applicants had been chased twice and which had been forgotten entirely.

Replacing that with automation is easy. Replacing it with automation that a family does not experience as spam, and that an operator can reason about, is the actual work.

## The schedule is a pure function
The scheduler has no database access and no clock of its own. It takes the facts and returns which stage is due. Everything else — reading applications, checking guards, sending — happens outside it.

That one decision is why the schedule is testable, and testability is the only reason anyone ever trusts a system that sends mail on its own.

**Every stage has a due time and a window close.** A stage is valid only inside its own window. This is the difference between a schedule and a backlog: a job that runs late skips what it missed instead of firing three messages in one burst, and a deadline-day message is good for exactly one day.

On top sit four constraints:

| Rule | What it prevents |
|---|---|
| A minimum gap between any two messages to one person for one programme, obeyed by manual actions too | Two people, or a person and a job, chasing the same applicant within the hour |
| A hard stop a fixed number of days before the programme starts | Chasing someone about a deadline that has effectively passed |
| Exactly one final notice per person and programme, which always comes after the first nudge | A "final reminder" arriving before anything else did |
| Weekly messages near a final notice are dropped | Anything reading as a second "final" |

There is a hard ceiling on how many messages one application can ever generate, and a bounded span the sender scans — plus cohorts whose final day is today, so an older application still receives its final notice without scanning all history.

A second, simpler schedule exists for residential and event programmes, running from the day the application arrives: a thank-you only if payment has not already been made, an offer after a delay, then a short run of reminders ending on the deadline day. The per-applicant deadline is the application date plus a payment window, **capped at the programme start date**, and the reminder offsets are trimmed to fit — so a short window simply yields fewer messages rather than a compressed burst.

Two review processes exist, one pay-first and one interview-first, with **separately keyed stages so they can never mix**, and a list of programmes locked to one of them. A missed interview is offered one more chance, never more.

## Templates, and the preview that lied
A console once kept its own copy of the email header and footer. It drifted from the senders, and an approved preview turned out not to be what families received — missing a partner logo, a brochure row and a refund disclosure.

The copy was deleted. Now:

- There is **one server-side renderer**, and preview calls the sender's own wrapper with the sender's own options.
- A test reads the sender files and fails if the chrome changes without the preview following.
- A body edited in the console is posted to the server, sanitised there, returned, and the console **saves what came back** — and the save is refused outright when cleaning would change visible text or any link destination.
- Brand values live in settings with per-field fallbacks to built-in defaults, so branding can never stop an email going out.

The sanitiser is configurable per surface for a concrete reason: live payment buttons are literally a placeholder URL, and a strict link check would silently produce a dead button on the one message that matters most.

There is deliberately **no numbered template-version table**. Versioning is one renderer, a server round-trip on save, and a dated written log — chosen because version tables in practice get a row per save and tell you nothing about why.

## Personalisation without a second source of truth
Programme names in messages resolve through one function with a documented precedence: a linked form uses the live catalogue name, a regional copy uses its own title, and an override is honoured only where there is nothing to override. A message must never quote a name or a fee that the checkout screen will contradict.

Confirmation messages are **built once at registration** from the form settings plus the session read live from the catalogue, stored on the record, and never rebuilt — with the reason written beside it: a second copy is how a preview starts lying.

Per-stage copy is a fixed branded layout with a small number of named editable blocks, so an operator can change the words without being able to break the structure. Tokens are escaped when rendered into HTML, and an upper-case token name upper-cases its value, which is the sort of small affordance that stops people hand-editing a template.

One flag drops the advisor booking line from the closing, set only on the message to an institution contact — because a school contact is not a prospect, and treating them like one is how a partnership conversation goes cold.

## Channels
One mail path and one messaging path for the entire estate, so there is one place to fix anything.

Messaging has its own suppression rules and they are strict: a shared blocklist enforced by default, where only an explicit opt-out value disables it, because a missing switch must never let a blocked number through. Any failure to read the blocklist suppresses the message. A suppression writes an audit row, and if that write fails the message still stays suppressed.

Programme-level stops **override** individual opt-ins, and are rechecked immediately before bulk dispatch rather than once at the start of a run.

Automated messaging is deliberately limited to the programmes where it was agreed, and that limit is the **first statement in the handler** — above everything else, returning immediately. Policy enforced at the top of a function is policy you can see; policy enforced by not scheduling a job is policy that comes back the day someone schedules the job.

Email and messaging retry independently, so a success on one channel cannot hide a failure on the other.

## Unsubscribe, deliberately asymmetric
Unsubscribe links are signed, and the list is honoured — but the sender does **not** filter essential programme mail against it. Someone who applied and owes a payment gets told about the deadline.

Bulk and marketing-style sends must explicitly opt into the unsubscribe header to satisfy bulk-sender requirements; one-off transactional messages do not. Drawing that line clearly, in code, is better than one global rule that is wrong in one direction or the other.

## What an operator sees
Every send, failure and suppression is a logged row with a status, a reason and who or what triggered it. Unresolved failures surface on an overview screen, and dismissing one archives it **by its own identifier**, so new failures stay visible rather than being hidden by a blanket acknowledgement.

The safety layers underneath — kill switches, the circuit breaker, idempotency guards, run leases, rate limits and the backlog firewall — are their own write-up: [Automation safety engineering](Automation-Safety-Engineering.md).

## Decisions worth noting
- **A schedule is a pure function.** Everything else follows from that.
- **Windows, not due dates.** A late job must skip, never catch up.
- **One renderer.** Preview and send are the same code, or the preview is a lie.
- **Build the confirmation once.** A second copy drifts.
- **Policy at the top of the handler**, not in the absence of a schedule.
- **Essential mail is not marketing mail**, and the distinction belongs in code.

## Related
[Application portal](../04-Product/Application-Portal.md) is the system this sits inside. [Application-to-payment journey](../04-Product/Application-To-Payment-Journey.md) covers the funnel and how it was measured. The runnable version of the scheduler is [crm-automation-engine](https://github.com/nishantaraj/crm-automation-engine).

## A note on numbers
Intervals, caps and ceilings are described by role rather than quoted where a figure would reveal volume. No send counts, recipient counts or conversion figures appear here.

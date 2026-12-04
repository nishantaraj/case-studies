# Attribution and conversion measurement

## Context
Every system I have built eventually gets asked the same question: *where did this paying customer come from, and who gets the credit?* It looks like a reporting question. It is actually a data-modelling question, and getting it wrong is unusually expensive, because a dashboard only has to be caught lying once before nobody opens it again.

This is the write-up of how attribution is modelled across the application portal and the sales CRM, and the specific mistakes that shaped it.

## The convenient default that poisoned a year of reporting
Campaign tags arrive missing far more often than people expect. The obvious thing to do is fill the gap with `direct`.

That default put thousands of fabricated direct rows into the reports. Every channel comparison was wrong, and nobody could tell which rows were real. The fix was a migration whose only job was to delete the fabricated values, and a rule: **missing attribution is stored as nothing**. An untagged link is honestly unknown.

"Unknown" is a legitimate and useful answer. "Direct" is a claim, and a claim you cannot support is worse than an absence, because an absence is visibly an absence.

## Acquisition is frozen; payment touches are immutable
The core model separates two different questions that get collapsed into one number everywhere:

- **Where did this person come from?** Frozen once, on first contact, into the application record. Written with a compare-and-swap over both the record's timestamp and its full payload, retried a bounded number of times, then failing loudly rather than overwriting a concurrent edit.
- **What drove this specific payment?** Recorded per payment attempt, keyed on the payment intent, and **never overwritten**. Each intent is immutable evidence. A retry cannot replace another payment's evidence, and the primary payment stays distinguishable from later instalments and add-ons.

Two further rules sit on top:

**One complete touch, never a blend.** If any payment-side tag is present, the whole set comes from the payment touch. Taking the source from one campaign and the medium from another produces a combination that never happened and cannot be reconciled with anything.

**Never infer missing payment evidence from the acquisition source** — even when that acquisition source is itself an automated campaign, and so the inference would flatter us. That is precisely when the temptation is strongest and the resulting number is least trustworthy.

When an audit could not establish an origin from immutable evidence, those records were **left unchanged** rather than backfilled with a best guess.

## Crediting a conversion to a person
In the sales CRM the attribution rule is segment-aware, which is the part most systems get wrong.

| Who the contact is | How conversion is counted |
|---|---|
| Student, parent or unknown | **Individual.** Matched on the applicant, falling back to name plus institution code. The count is zero or one |
| An institutional role — principal, coordinator, head, director and similar | **Bulk.** All of that institution's applications inside a window around the meeting |

Crediting an entire school's intake to one parent, or one student to a principal, is the error that discredits a dashboard permanently. The distinction is derived from the contact's stated role by a trigger, so it is one rule in one place rather than a condition repeated across reports.

## A canonical evidence layer
The reason this exists is specific: independently rebuilt drill-downs disagreed with the headline totals. That is the moment a reporting system stops being believed, and no amount of explaining fixes it.

So one view became canonical, and everything reads through it:

- One completed, non-internal meeting per application. Internal bookings are excluded, not quietly counted.
- A default credit holder resolved through a documented order — earliest assignee, then the host, then a name match — with one written exception for a differently-named campaign tag.
- Received-date and meeting-date metrics kept strictly separate. Mixing them produces a number that is wrong in a way nobody can locate.
- Institution aliases resolved only through confidence-one sources, and only where a key maps to exactly one institution.
- Unresolved institution, payment or tracking evidence is **visibly flagged** rather than quietly credited.

Access is through role-checked functions, and the source records are preserved so any figure can be opened down to the evidence.

## Ambiguity returns nothing
On the portal side, a sent message is attributed to one application by matching the programme code carried in the trigger tag. **If more than one application matches, it returns nothing.**

That is the whole philosophy in one line. Ambiguous legacy history is not guessed at. A report that says "unattributable" for a slice is usable; a report that silently picks one of two possibilities is not.

Likewise, "paid because of a reminder" is defined narrowly rather than generously: the payment touch's source, campaign and medium must all fall inside a small list of automated values. And attributed amounts are scaled to the net retained amount, so a refund cannot reinflate the number.

## The reporting discipline underneath
- **One timezone everywhere.** All displays, exports, day buckets and clocks use the same one, and calendar dates are decoded explicitly so a date never shifts by a day between the payment provider and the database.
- **Applications bucket by creation; revenue buckets by payment date.** Different questions, different clocks.
- **Currencies are never converted at a guessed rate.** A fallback that treated an unknown currency as one-to-one was found and removed. Amounts are stored in minor units and never converted at rest.
- **Count each record once, however many tags match.** The team writes a person's name into whichever tag slot they feel like, so search runs across all slots — but per-tag breakdown rows are allowed to overlap, and the report says so rather than pretending the rows sum to the total.
- **The arithmetic lives in its own module**, away from the page, so it is tested independently.

## What this costs, and why it is worth it
This model reports fewer confident conversions than a naive one. Rows sit in "unknown". Some drill-downs end in "unattributable". A generous model would show better numbers to a founder.

The trade is deliberate. A number I can defend to someone who wants to check it is worth more than a bigger number I would have to walk back. Once a report has been caught overstating, every other report it ships with is doubted too.

## What I'd change
I would have built stage-level measurement before building the automated follow-ups rather than after, so the schedule was shaped by evidence from day one.

And the honest limit of all of this remains: *paid after a reminder* is not *paid because of a reminder*. The clean separation is a holdout — withhold reminders from a small random slice of new applicants and compare. Everything above makes the observational number trustworthy; only the holdout makes it causal. That test is still on my list.

## Related
[Sales CRM and meeting intelligence](Sales-CRM-And-Meeting-Intelligence.md), [Application-to-payment journey](../04-Product/Application-To-Payment-Journey.md), [Automated financial reporting](../03-Finance/Automated-Financial-Reporting.md).

## A note on numbers
No conversion rates, volumes, channel performance or revenue figures appear here. The mechanisms are the subject.

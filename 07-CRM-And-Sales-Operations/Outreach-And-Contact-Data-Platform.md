# Outreach platform and contact data at scale

## Context
Growing partnerships internationally meant working a contact database assembled from more than a hundred sources: directory scrapes, purchased lists, conference exports, inbound forms, and years of spreadsheets. Every source disagreed with every other one. The same institution appeared under four spellings, the same person under two addresses, and nobody could say where any given field had come from.

Merging that with "last write wins" produces a mush that cannot be audited or re-synced. I built it the other way round.

## Field-level provenance instead of last write wins
One contact table is the source of truth, and every ingestion must do three things: record the **origin of each individual field**, append to a source log that says which fields that source provided and with what confidence, and record the external identifier it was known by.

Matching is a fixed ladder, strongest signal first: external identifier, then normalised email, then professional profile URL, then normalised name combined with the organisation's domain. On a match, the rule is **fill empty fields only** — a new source may complete a record but never overwrite what another source already established.

This is the single best idea in the platform. It turns a hundred-source table from a mush into something auditable: for any field you can ask where it came from, how confident that source was, and what would happen if you re-ran the import. It is also what makes a bad source reversible.

Deletion is soft, and a deprecated staging table is explicitly marked do-not-extend rather than quietly kept alive.

## A cooldown that belongs to the contact, not the campaign
Outreach platforms usually rate-limit per campaign. That is the wrong unit. A person who hears from three campaigns in a week has heard from *you* three times in a week.

So eligibility is global: a contact is out if they were added to **any** campaign recently, or if they have an active queued, scheduled, sending or sent row in **any** campaign. Administrator overrides work by removing a contact from the cooldown set through a safe view, never by weakening the rule itself — the exception is a data row, not a code path.

The query pages in batches rather than relying on a default row cap, because the quiet version of this bug is a limit silently truncating the exclusion list and letting people through.

## Targeting that is testable, and honest about thin data
The scoring that selects who to contact is a **pure function with no input or output of its own**: five weighted components covering seniority match, geography, address quality, historical performance and freshness, each normalised, with fuzzy title matching that degrades from exact to contained to word overlap.

Two decisions matter more than the weights:

- **A hard floor.** Zero address quality or zero seniority match yields a total of zero, not a low score. Unusable is a different state from unattractive, and a weighted average will happily average a fatal flaw away.
- **A minimum evidence bar.** A cluster's historical reply rate is only trusted above a minimum number of prior sends; below that it falls back to the global average. Otherwise one lucky reply out of two sends becomes a hundred percent reply rate and the whole plan chases noise.

On top sits a wave strategy: the first week splits across the two strongest segments evenly, and later weeks shift to whichever actually performed, with a user-set horizon that recomputes per-week volume so every selected contact still fits inside it.

## Discovery where the model proposes and the data adjudicates
New institutions are found with a language model, but its output is **re-scored against evidence** before anyone sees it: a bonus and a "proven history" flag for a name or domain matching a past registration, a smaller bonus for a historically strong market, less again for a marginal one.

The model is a generator of candidates. The historical record is the judge. That ordering is the whole trick, and it is the same shape as the rule engine in the sales CRM: let the model propose, let deterministic logic decide.

## Tracking injected at prepare time
Sending runs through a workflow tool, but the platform never hands it a finished decision. At prepare time the platform creates the batch, mints a per-recipient message identifier, rewrites every link through its own click endpoint with the destination encoded, appends the open pixel and a per-recipient unsubscribe footer, and returns the rendered body.

The consequence is that the platform never holds mailbox credentials. Bounce and reply polling stays inside the workflow tool and reports back through webhooks. Reply matching uses **substring containment** on the message identifier rather than equality, specifically because mail providers rewrite outgoing identifiers — an equality check silently matches nothing and the system reports a reply rate of zero while replies pile up.

Those workflow definitions are checked into the repository as files, so the automation is reviewable and restorable like any other code rather than living only inside a tool's interface.

## A write-only integration boundary
This platform feeds the central record system, and the integration is written as a hard constraint rather than a convention: never write to the core tables directly, never change their structure, never seek elevated access. Every write goes through one function, carrying a system identifier, a kind, a bounded payload and a **stable idempotency key**. A repeat returns a duplicate acknowledgement, so retries are free. One record is one call, never one call per field.

And explicitly: **there is no read back**. Rows land in an inbound queue, identity resolution happens on the other side, and this platform must not assume a record exists because it sent one.

Stating an integration boundary that plainly — including what the integration deliberately cannot do — is what stops two systems slowly growing into one tangled system.

## Decisions worth noting
- **Provenance per field beats a merge strategy.** Any merge rule you pick will be wrong for some source; knowing where each value came from lets you fix it afterwards.
- **Cooldowns belong to the person.** Per-campaign limits measure the wrong thing.
- **A hard floor beats a low weight** when a signal is disqualifying rather than unattractive.
- **Require minimum evidence before trusting a rate.** Small denominators are how analytics lies.
- **Version-control the automation**, including workflows built in external tools.
- **Single organisation by design.** Multi-tenancy is explicitly refused, so no code carries a tenant parameter "just in case". Unused generality is a cost paid every day.

## What I'd change
The decision log is indexed far more thoroughly than it is written — the index lists many more entries than exist as files. A dangling index is worse than no index, because it reads as though a rule was written down when it wasn't. I would either write them or trim the index to what is real.

## Related
[Sales CRM and meeting intelligence](Sales-CRM-And-Meeting-Intelligence.md) is where qualified conversations land. [Automation safety engineering](../05-Automation-And-AI/Automation-Safety-Engineering.md) covers the send-side guardrails.

## A note on numbers
No contact counts, send volumes, reply rates, markets or institution names appear here. Thresholds are described by role rather than value where a figure would reveal scale.

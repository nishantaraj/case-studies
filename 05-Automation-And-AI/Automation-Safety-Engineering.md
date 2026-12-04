# Automation safety engineering

## Context
Every automated system I have built sends something to a real person: an application reminder, a follow-up, an offer letter, a message on a phone. The failure that matters is not a job that doesn't run. It is a job that runs twice, or runs on the wrong list, or keeps running after someone asked it to stop.

A scheduled send is a loaded weapon pointed at a customer list. This write-up is the safety work: the layers I put between a cron job and a human inbox, and why each one exists.

Most of these rules were bought rather than designed. They are written down with their cause, so nobody un-learns them later.

## The layers, outermost first

### 1. Kill switches, with deliberately different failure modes
Every estate has a global switch for automated sending, read **fresh before every send** so that stopping something is never hidden by a cache.

The interesting part is what a switch does when it cannot be read. That is a design decision, not an accident, and the right answer differs by switch:

| Switch | On read failure | Why |
|---|---|---|
| Automated sending | Fails **closed** | A missing row, a bad response or any exception means do not send. Silence is recoverable; an unwanted send is not |
| Follow-up sending in the sales system | Fails **open** | A database hiccup must not silently stop every follow-up forever. The absence of a message is itself a failure here |
| Automatic AI drafting | Fails **closed**, and is off by default | A draft nobody wanted is worse than a draft that waits |
| Payment rate limiting | Fails **open** | A database hiccup can never block a genuine payment |
| Blocklist lookups | Fails **closed** | A read failure suppresses the message entirely. A missing switch must never let a blocked number through |
| Live catalogue read | Drafts **nothing** | Better to send no message than to quote a stale price |

I found the same switch implemented twice in one codebase, once failing open and once failing closed. That divergence is the bug: the direction must be chosen, written down, and identical everywhere.

Below the global switch sits an explicit opt-in switchboard. A stage only sends when a programme has a row with that stage set to true. **A programme with no row sends nothing.** Nothing ever goes out by accident because somebody added a programme.

### 2. A circuit breaker
Consecutive provider failures past a threshold flip the breaker: sending pauses, the reason is recorded, and the global switch goes off with it. The state is updated by compare-and-swap on its own timestamp with a bounded retry loop; contention throws rather than guessing. A message that was already accepted by the provider never fails just because the safety logging failed afterwards.

The distinction the operator screen has to make, and usually doesn't, is **paused** versus **failing**. Those need different reactions and they look identical in a log.

### 3. Idempotency, which is where the real bugs live
The worst production bug I have fixed in this area was not dramatic. The guard that checked "has this already been sent" used a single-row read with no limit. The moment two log rows existed for one recipient and template, the query errored, the guard read the error as "nothing found", and the email re-sent **on every scheduled run, forever**.

The replacement rules:

- Checks are **count-based**, never single-row reads, and they **fail closed** on a query error.
- One message per recipient and template, ever, with an explicit exclusion list for genuine re-sends.
- A runaway cap rather than a naive per-address quota, because families and institution coordinators legitimately share one address. It trips only when the *same* person receives the *same* template repeatedly in a short window, or when one address receives an unreasonable volume of one template.
- Address comparison is exact. A substring comparison once made two unrelated addresses share a cap.
- Dedupe keys are structured and readable, and a deliberate schedule change suffixes earlier keys rather than rewriting history, so a restarted sequence is allowed through without lying about the past.

At the database level the same discipline appears as partial unique indexes on "scheduled" rows, unique constraints on source identifiers so an hourly pull is safe to re-run, conflict-ignoring inserts for procedure-generated tasks, and message-id deduplication on mail import.

Where a job claims work before doing it, it claims first and updates after, **so a crash loses a note rather than repeating one** — and a safety stop releases the claim instead of spending one of that person's allowed sends.

### 4. Run leases
A scheduled job that overlaps itself double-sends. Every automation claims a named lease with a fresh owner token before it runs and releases it after. Claim errors throw rather than proceed. Release verifies the owner token, so an expired run cannot clear its successor's lock.

### 5. Rate limits and pacing
Two layers for anything that touches money or a provider: an in-memory sliding window per worker with key eviction, and a durable shared window in the database for correctness across regions.

In the sales system the same idea appears as a per-lead cooldown — agents may never burst on one person — plus per-agent per-minute caps so one noisy trigger cannot saturate a provider.

Client address detection matters more than it looks: the proxy header is read from the rightmost entry, because everything before the proxy-appended value is caller-supplied and spoofable.

### 6. Suppression, consent and the backlog firewall
Suppression lists are written from three places: the unsubscribe endpoint, a classifier reading genuine opt-out language in a reply, and bounce handling. One subtlety that cost real leads: the classifier must strip the quoted history out of a reply first, because a reply that quotes our own footer contains the word "unsubscribe" and was suppressing interested people.

Internal addresses are blocked by a pure function over the company's own domains, checked by every sender, with a migration that retro-cancelled queued sends to internal addresses.

The rule I am most pleased with is the **backlog firewall**. When sending is switched back on, anything created before the moment it resumed is backlog and is never released automatically. Switching emails back on must never flush weeks of queued messages at a customer list. The read of that resume timestamp returns *now* on error, so a hiccup can never release the backlog either. Paused work is left untouched in its scheduled state, so everything resumes naturally rather than needing a repair.

Where a backlog genuinely must be released, a drip function does it: a hard cap per run, at most one message per person, newest first, and it refuses to release more while a previous batch is still pending.

### 7. A central anti-spam rule
Rather than scattering "should we send this" checks, one server-only function answers it and returns a **reason string** instead of a boolean. No address. Internal address. Suppressed. Already booked again. A recovery message already sent to this person on any record. Contacted too recently. A reason is debuggable; a false is not.

### 8. Test recipients and previews
Preview sends are the quiet way a real customer gets a test message. The policy is two lines: a test email is allowed only to the address of the **verified signed-in account**, and a test phone number only to that account's verified number, compared digit by digit. The interface reads the recipient from a fresh identity lookup, never from an editable profile field.

One documented exception exists so a message can be checked with a colleague — bounded instead by single-address validation, a per-administrator rate limit, and an audit row naming who triggered it. An exception with compensating controls and a written reason is fine. An undocumented one is not.

### 9. One renderer, never two
Preview and send must be the same code. A console once kept its own copy of the email header and footer, it drifted, and the approved preview was not what families received — missing a partner logo, a brochure row and a refund disclosure. The copy was deleted. Now preview calls the sender's own wrapper, and a test reads the sender files and fails if the chrome changes without the preview following.

The same rule shows up everywhere: one attendance decider, one amount resolver, one alert policy shared by two senders, one module permitted to impersonate a mailbox. "One renderer" is the recurring answer to drift.

### 10. Retry, backoff, and a dead letter that creates work
A job queue with attempt counts, exponential backoff, and a dead-letter state. The part that matters: on exhaustion the job does not merely give up — it **creates a high-priority human task**. A silently dead job is indistinguishable from a healthy one. The same runner also un-sticks records left in a running state past a timeout.

Where retries would be wrong, they are refused: an interrupted or accepted delivery needs evidence, not an automatic second attempt, so retries are allowed only from explicitly failed or pending states, and a manual repair request must carry a valid action and identifier so it can never fall through into a bulk run.

### 11. Channel isolation
Email and messaging retry independently, so email success cannot hide a messaging failure, with separate per-channel flags.

### 12. Health as a product surface
A check runs every fifteen minutes and writes health rows for sending, for scheduled jobs, for webhook freshness with a weekday-aware threshold, and for sync recency. Two details make it useful rather than noisy: it distinguishes paused from failing, and **only a job whose latest run failed counts as broken** — a transient blip is reported as recovered.

## Scheduling that cannot fire stale
A reminder schedule is usually written as "send on day five". That is wrong, because a job that is late then fires day five, day seven and day nine in one burst.

Every stage instead has a **due time and a window close**. A stage is valid only inside its own window. A delayed run skips what it missed rather than catching up, and a deadline-day message is good for one day only. On top of that sit a minimum gap between any two messages to one person for one programme — which manual actions obey too — a hard stop a fixed number of days before the programme starts, and a rule that drops weekly messages landing near a final notice, so nothing ever reads as a second "final".

The whole schedule is a **pure function**: no database, no clock of its own, every date a calendar day in one timezone. That makes it testable, which is the only way anyone ever trusts it. The runnable version is in [crm-automation-engine](https://github.com/nishantaraj/crm-automation-engine).

## The principles underneath
1. **Decide the failure direction for every check, and write down why.** Fail closed and fail open are both correct; mixing them by accident is not.
2. **A guard that errors must not read as a pass.**
3. **Make the dangerous thing idempotent, then make it safe to replay.**
4. **Return a reason, not a boolean.**
5. **Never let switching something on release a backlog.**
6. **Preview and send are the same code, or the preview is a lie.**
7. **A dead job should create work for a person.**
8. **Prefer visible unfinished work to invisible automatic work.** Nothing auto-sends without a human approving it, except the one message that is safe by construction.
9. **Write the incident next to the rule.** A rule without its cause gets removed by the next person.

## A note on numbers
Thresholds, caps and intervals are described in shape rather than quoted where a figure would reveal volume. No recipient counts, send volumes or business figures appear here.

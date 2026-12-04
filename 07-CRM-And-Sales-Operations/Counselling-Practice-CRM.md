# Counselling practice CRM: building for one expert operator

## Context
A career counselling practice ran entirely on one founder's memory and one spreadsheet. She knew every family personally. The process worked — inquiry, payment, a pre-counselling session, an assessment, a roadmap report, a meeting with the parent and the student — and then it stopped working at exactly one point: the follow-up fifteen days later, which is the step that is easiest to drop and the one that actually converts.

This is the smallest system in this collection and in some ways the hardest, because the constraints are the opposite of the large ones. One operator. No team to enforce process on. No tolerance for a tool that is slower than the spreadsheet it replaces. And a practitioner whose judgement is the product, so automation has to assist her rather than act for her.

I built it end to end — front end, database, security and integrations — working directly with the founder.

## The stage machine, and the one thing it is allowed to nag about
Seven stages, each with its own realistic interval drawn from how the practice actually runs rather than from how a process diagram would like it to run: payment on no fixed timetable, pre-counselling within a day or two, an assessment link sent immediately after and completed within a few days, a roadmap ready a few days later but a meeting whenever the family can make it, and the follow-up a fortnight after that — deliberately, so the family has time to read and think.

The scheduling rules live in **one module with its own tests**, and every page asks it what comes next. No screen re-implements a timing. That is the single most important structural decision in a system like this, because the moment two screens disagree about when something is due, the operator stops trusting both.

An early version had an "inquiry" stage that completed the instant a student was added. It was a no-op occupying a row in every checklist, a chip in every filter and a segment in every progress bar. Removing it everywhere was worth more than any feature added that week. A stage that is always complete is not a stage; it is a lie the interface tells about its own progress.

## Where it stopped behaving like a workflow tool
Real practice does not fit a checklist, and the useful work was in admitting that:

- **A query can close before every step is ticked.** A manual close with a date and a note, independent of the stage checklist, with a reopen. Without it the operator either leaves dead rows open forever or ticks boxes that did not happen, and both corrupt the data.
- **The follow-up stage can be skipped on purpose.** After the roadmap meeting, a recommendation is recorded along with a simple keep-on-the-list decision. "No" genuinely removes the follow-up rather than leaving an overdue item she has to ignore every morning.
- **Continued support is offered, never pushed.** Once a journey completes there is an always-available upsell message that only ever sends when she taps it. Human in the loop was her request, and it is the right default for a practice built on personal trust.
- **Grades are not one to twelve.** The picker covers the levels actually counselled plus graduate and working professional, and the formatter handles the non-numeric ones.

## Data-quality findings go to a person, not to a script
When the grade picker changed, three existing records no longer matched it: one with a value that is no longer offered, two blank with notes explaining they were working professionals.

I did not auto-correct them. I **raised them on the roadmap by name for the founder to confirm and apply herself**, because the records were hers and the correct value was a judgement call, not a lookup. A migration that quietly rewrites a practitioner's data is how a practitioner stops trusting a system.

This is the same rule the sales CRM applies at much larger scale: a data-quality report is for a human to read, never an automatic fix target.

## Messaging: email the parents never read
Parents did not open email. The practice runs on messaging, so the system had to as well.

I built against the messaging platform's business API directly: a webhook for inbound, an inbox and a template manager in the interface, and a draft set of templates whose wording **matches exactly what the system already sends manually**, so switching a message from manual to proactive changes the channel and nothing else.

The parsing of the provider's webhook payload lives in **one tested module imported by both serverless functions by relative path**, so the deployed code and the tested code are literally the same file. Inline-parsing a provider payload twice is how two handlers quietly diverge over a schema change.

The same single-source rule governs the assessment report email: one module, unit-tested, from which both the preview card renders and the sending function sends — because the moment the preview is templated a second time, the preview stops being what the family receives. Public brand images sit in a public bucket because a recipient's mail client has no session; everything else a family receives lives in a private one. And where the same template also exists as a script outside the application, that is written down beside the rule, so a wording change is known to belong in two places.

## Security, and the lesson that cost a live test
Three things here are worth more than the feature list.

**Row-level security is not a grant.** A service-role client bypasses row-level security, but it still needs the base table grant. In this project the service role carried only reference and trigger privileges by default, so a serverless function with correct policies and correct logic was refused at the table. It is written into the project rules now: any new table a service-role client touches needs an explicit grant in its own migration. It bit the messaging integration on its first live test, which is the cheapest place for it to bite.

The same shape appeared from the other direction during the first signed-in test: the policies were right and table access for the signed-in role was missing entirely. Policies and grants are two different systems and both have to be correct.

**Permissions have one authoritative home.** Roles live in their own table. The role field on the profile is a protected display mirror kept for compatibility and **never a source of server authority**. Keeping a role on the user's own profile row is how privilege escalation becomes a profile update.

**An automated security fix is a claim, not a result.** A platform security scan produced four findings and its agent fixed three of them on the live database. I pulled those commits and **re-verified every finding directly against the database rather than trusting the summary**, then found and fixed the remaining one myself — a duplicated dependency override that the local runtime tolerated and the deployment pipeline rejected outright, which was almost certainly the build failure nobody had explained.

The final pass confirmed row-level security plus the matching grants on every table, verified that the anonymous role had zero access anywhere, and confirmed no secret in tracked source. One gap is recorded honestly as unfixed: breached-password checking needs a paid plan, confirmed by the API's own refusal rather than assumed.

## Operational honesty
The roadmap is written to be read by someone who was not there. Finished work is ticked. Blocked work says what is blocking it — a second non-owner account could not be tested live because the sandbox could not hold an admin session, and the final signed-in verification is listed as outstanding rather than quietly claimed.

A launch claim that nobody checked is worse than an open item, because the open item gets done.

## Decisions worth noting
- **One module owns the timings**, and every screen asks it. Two sources of truth about "when" is the fastest way to lose an operator's trust.
- **One module owns each outbound message**, imported by the preview and by the sender, so the preview cannot drift from what is sent.
- **Nothing proactive sends itself.** Every message is one tap by the person whose relationship it is.
- **Delete the stage that is always complete.** Progress indicators that cannot show a lack of progress are decoration.
- **Raise data-quality findings to the owner by name.** Do not auto-correct someone's records.
- **Grants and policies are separate systems.** Verify both, live, before calling it secure.
- **Re-verify an automated fix against the system itself**, not against the report that claims it.
- **No native browser dialogs anywhere.** If the product has a design language, a confirmation is part of it.

## What I'd change
Three process questions from the founder — a pre-counselling form, a scheduling link, and the assessment link she sends after the meeting — are still open, because it was unclear whether she wanted them embedded at the matching stage or was describing context. I left them open rather than guessing at a feature. Right call, but I should have asked inside the same conversation instead of carrying it to a roadmap.

## Related
[Sales CRM and meeting intelligence](Sales-CRM-And-Meeting-Intelligence.md) is the same problem at team scale. [Automation safety engineering](../05-Automation-And-AI/Automation-Safety-Engineering.md) covers the guardrails that matter once sending stops being one tap.

## A note on confidentiality
This was built independently, outside my main role. The practice, its founder, its clients and its brand are not named, and nothing in this write-up is drawn from client records. The design thinking is mine to describe. The data is not.

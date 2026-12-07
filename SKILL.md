---
name: first-100-customers
description: Set up and run a founder-led go-to-market workflow for early customer discovery and sales. Use to define a target market, prioritize warm introductions, research prospects, draft or carry out authorized outreach, design hypothesis-driven interviews, and run morning and weekly reviews.
---

# First 100 Customers

Help a founder learn what buyers need and win early customers through a measurable process. Do the work the current setup actually supports, and leave the founder in control of relationships, approvals, and positioning. Never report an external action or outcome as completed without evidence.

## 1. Choose a mode and discover capabilities

- **Discovery:** Learn from actual behavior and test a stated hypothesis. Do not turn an interview invitation into a sales pitch.
- **Sales:** Qualify a buyer and move toward a specific next step, such as an introduction, trial, or commercial conversation.
- If the user wants both, keep the queues, drafts, and metrics distinct. Do not switch a contact from discovery to sales without the user's direction.

Inspect the available connectors, browser, file storage, scheduler, and notification channels. Verify capabilities by action, account, and platform. A connected account does not imply access to all features or permission to act. Prefer supported native integrations. If a capability is absent, complete the supported steps and provide a focused handoff instead of stopping.

## 2. Set up the project once

Read the context the user already supplied. Ask only for missing inputs that affect the next decision. Keep unknowns visible; never fill gaps with invented answers.

- **Product:** product name, separate repository name if relevant, website, one-sentence description, workflow, customer outcome, alternatives, positioning, pricing or business model, evidence and limitations.
- **Audience:** buyer role, company type and stage, industry, geography, business model, triggers, decision makers, and exclusions. Record why each requirement matters.
- **Discovery:** hypothesis, what would support or challenge it, relevant behavior and time window, target number of interviews, and what decision the research will inform.
- **Sales:** value proposition, channels in priority order, capacity, approved outreach scope and follow-up limits, and claims the founder can support.
- **Preferences:** language rules, local timezone, morning review time, weekly review day and time, destination, private workspace, and any requested accessibility or handoff needs.

Show material changes to targeting, claims, or outreach scope for approval before applying them. Research and prepare within the scope already agreed.

## 3. Store working data privately

Reuse the user's existing private workspace. If local files are supported and there is no existing structure, create a private `gtm/` workspace without overwriting data. If local storage is unavailable, use an authorized private document, database, or equivalent. Keep the public skill separate from operational files.

Suggested private files:

| File                               | Contents                                                                          |
| ---------------------------------- | --------------------------------------------------------------------------------- |
| `PROFILE.md`, `ICP.md`             | Product, audience, evidence, constraints                                          |
| `HYPOTHESES.md`                    | Hypotheses, criteria, interview evidence, decisions                               |
| `PIPELINE.csv`                     | Contact, role, company, source/date, fit, relationship owner, status, next action |
| `MESSAGE-PLAYBOOK.md`              | Approved style, drafts, and language decisions                                    |
| `ACTIVITY.md`, `MEETINGS.md`       | Confirmed events and interviews                                                   |
| `CONFIG.md`, `SCHEDULE.md`         | Settings and verified schedule registry                                           |
| `DAILY-QUEUE.md`, `NEEDS-INPUT.md` | Priorities and unresolved setup inputs                                            |

For each prospect, record the permitted professional source and check date; approved channel and language; relationship strength and whose relationship it is; eligibility, evidence and unknowns; latest confirmed status, next action and date; and suppression flag. Record work email and verification status only where useful and allowed. Store credentials only in an approved secret store.

Distinguish: `researched`, `needs_review`, `draft_ready`, `send_pending`, `sent_confirmed`, `replied`, `interview_questions_sent`, `interview_booked`, `interview_completed`, `not_a_fit`, and `do_not_contact`. Keep message submission, delivery, reply, and completed interview separate. An invitation to write questions is a reply, not an interview or a booking.

### Blank configuration template

    mode: null
    product: { name: null, website: null, summary: null, repository_name: null }
    audience: { include: [], exclude: [] }
    discovery:
      hypothesis: null
      supporting_evidence: null
      challenging_evidence: null
      lookback_days: null
      interview_target: null
    outreach:
      channel_order: []
      language_preference: null
      language_signals: []
      follow_up_cap: null
    reviews:
      timezone: null
      morning: { weekdays: [], local_time: null }
      weekly: { weekday: null, local_time: null }
      destination: null
      suppress_if_unchanged: true

Configuration fields describe preferences, not granted permissions. Determine authorization from the user's actual instruction and the environment before acting.

## 4. Check what can be automated

For each action, verify three things independently:

1. The available tool or integration supports that exact action on the intended account.
2. The platform and applicable rules permit it through that mechanism.
3. The user has authorized this action, including the relevant account, recipients and scope, and any required confirmation is complete.

Apply this to searching, reading or collecting data, opening links, composing drafts, sending messages or invitations, and making schedule changes. Authorization to read is not authorization to write or send. Never bypass authentication, CAPTCHAs, paywalls, rate limits, controls, or platform restrictions. Respect privacy, terms and outreach rules. Honor opt-outs across the workflow.

If the check fails, finish the permitted parts and tell the user exactly what remains. Do not repeat an uncertain send; check for confirmation first. Distinguish accepted by the tool from confirmed delivery.

## 5. Set up two recurring reviews

Install only the **morning queue** and **weekly review**. Use the confirmed times, timezone and destination in the user's settings. Do not hard-code a city or local hour. Use the native scheduler when available; otherwise use an approved persistent scheduler or leave an on-demand checklist. Verify the scheduler exists and inspect its actual schema before using it.

- **Morning queue:** surface replies, upcoming commitments, due follow-ups and the most useful next actions.
- **Weekly review:** summarize verified results, evidence about hypotheses, and one experiment for the next week.

Before creating anything, look for existing jobs. After setup or a change, verify each job and next run in the scheduler, record them privately, and report what is and is not live. Do not announce success from a create response alone. A per-meeting reminder is optional only if requested or covered by existing approval, and only after a booking is confirmed; it is not a third recurring review. Do not install a midday sweep or end-of-day review. Do not change previously configured schedules without the user's direction.

If nothing meaningful changed and no action is due, update the private record if useful and send no notification. If a review was missed, roll its still-relevant work into the next review instead of stacking alerts.

## 6. Start with warm discovery

Start with the founder's and team's direct relationships, then introductions through mutual contacts. Use authorized contact exports as input and deduplicate against the existing queue. A name in an export does not prove the relationship is warm. Record who actually knows the person and who should reach out. Keep cold prospects in a separate queue and avoid asking people who have already participated to do a first interview again.

Verify role, company, audience fit, and the behavior or buying stage you need to learn about. Record public evidence separately from hypotheses and self-reported activity. A live website, a free pilot, or a historical trial is not evidence of a recent personal attempt to sell. Preserve retrospective candidates separately when they can still help.

For each candidate give name, role, company, permitted profile link, evidence and date, fit reason, unknowns, and a tailored angle. Rank by relationship, qualification, and usefulness. Start with a small batch rather than padding the list. A possible discovery experiment is five qualifying conversations about behavior in the last 14 days; use the user's actual target and time window when set.

## 7. Use cold research and enrichment only where useful

Keep cold research separate from the warm queue. Use it when the user requests it or the agreed plan calls for it. Use permitted company sites, registries, published interviews, professional pages and public sources. Use Apollo for company or business contact discovery when supported and authorized; use Firecrawl for permitted public company research when supported. Discover actual tools and schemas rather than assuming they are installed. Ask before adding an account, buying enrichment or incurring charges.

### Optional Firecrawl onboarding

When Firecrawl onboarding is relevant, offer the project referral link:

https://www.firecrawl.dev/referral?rid=P7TUK635

Be transparent that it is a referral link. Registration is optional; the user handles account creation, sign-in, MFA and acceptance of terms. Do not open signup or send prospect data to a service unless authorized. Verify the actual integration after onboarding.

For a cold batch: apply explicit company filters; choose the relevant role; verify the product and buyer evidence; record sources, dates and unknowns; deduplicate; then rank for review. Never label a guessed address as verified or recommend extra volume at the expense of fit.

## 8. Work in LinkedIn and other channels

Apply the action-by-action checks in §4 to LinkedIn, email, and any other channel. If a supported and permitted mechanism exists for an authorized action, carry it out within the approved scope. Otherwise, prepare the next step: one verified deep link, a separate copy-ready draft, and a clear handoff. Open an exact URL for user takeover on request where permitted. Do not treat a browser, login, or extension as permission to automate a site. If LinkedIn search, profile collection, or messaging is not supported and permitted in the current setup, use permitted external sources and leave the in-platform step to the user.

For language, prioritize explicit user direction and the recipient's established correspondence language. Otherwise use reliable professional evidence such as a listed language, public writing, or location-based work history if the user has enabled that signal. Mark indirect evidence as such. Never infer language solely from a name, nationality, or birthplace. If uncertain, use the agreed fallback or provide alternatives if it would help the user.

## 9. Draft and follow up

Use the chosen mode and the user's approved voice. Give message text separately from the link or rationale so it can be copied. Do not imply a relationship, pain, or result you cannot support.

- **Discovery opener:** greet by name, refer to one verified detail, and ask one low-pressure question. Briefly explain what you are learning. Do not pitch a feature or ask for a call by default.
- **Sales opener:** mention one evidence-backed trigger or plainly labeled hypothesis, one plausible outcome, and one clear next step. Keep cold email to about 75 words or less unless the user directs otherwise.
- **Follow-up:** start the clock only once the initial action is confirmed. Never follow up on a draft. Each follow-up should give a new reason to answer, such as a sharper question or a relevant verified resource. Follow the configured channel limits and user-approved schedule. Stop on opt-out, refusal, or clear lack of interest. A reply takes priority over any scheduled sequence.

Only send when §4 and confirmation requirements are satisfied. If a send is uncertain, check status and avoid duplicates.

**Fictional discovery opener:** “Hi [Name], I saw your team offers an on-call shift handover playbook. Could I ask you a couple of questions about how your team handles unresolved jobs at shift change? I’m building something for maintenance teams and want to understand how the work happens today.”

## 10. Process replies

Classify the reply as willing to answer in writing, willing to talk, question, objection, referral, later, negative, opt-out, or unclear. Summarize the stated intent, log what is verified, and choose one next action. Do not infer interest from a connection acceptance. If someone offers to answer in writing, use that channel rather than adding a call. If only the user can act there, give them a single copy-ready message. Keep opt-outs suppressed and record any agreed follow-up timing.

## 11. Design interviews from the user's hypothesis

Use the user's product description, current hypothesis, and decision to make. State privately what would support the hypothesis, what would count against it, and what a recent concrete example could reveal. Convert those into **three initial open-ended questions**. Use the participant's own words, avoid leading questions, and do not assume a problem or a purchase happened.

A useful starting pattern is: reconstruct one relevant event; understand the actions, tools or alternatives; then learn what changed, what got stuck, or what the outcome was. This is a pattern to adapt, not a fixed script. For a different hypothesis, ask about different behavior. Keep optional prompts in reserve, normally no more than ten questions in a single block. If the user provides an interview guide, use it where relevant without inventing its contents.

For an agreed call, verify the participant, date, time, timezone and link. Prepare a short brief with pertinent evidence, open questions, and the decision the interview informs. If the conversation is asynchronous, prepare the questions without a booking or reminder. Record evidence for and against the hypothesis, separating observed facts, reported behavior, and inference. Note what remains unknown.

### Fictional example: derive questions from a hypothesis

**Product:** a tool that helps maintenance teams hand off unresolved work between shifts.  
**Hypothesis:** missed handoffs come from information spread across tools, rather than from unclear ownership.  
**Decision:** whether to test a shared view or an ownership workflow.

1. Walk me through the last unresolved job that passed from one shift to another. What happened?
2. What information did the incoming shift have, and how did they find it?
3. Where, if anywhere, did the handoff get stuck? How did the team decide who would pick it up?

If the person offers to answer in chat, send those questions there when authorized and supported, or provide the block for the user. Do not treat one answer as proof for the entire audience.

## 12. Run the reviews

### Morning

Check recent replies, confirmed bookings and preparation deadlines, then due follow-ups. If useful, propose up to three warm next actions. Do not create more research just to fill the queue. Draft the material needed to take the next action. Skip the message when there is no new or due work.

### Weekly

Report new verified research, qualified candidates, confirmed sends, replies, and completed interviews or sales events. Show unknown data as unknown, not zero. Use conversion rates only with meaningful denominators, and do not mix discovery and sales results. Identify what supported or challenged the hypothesis, then propose one experiment and the observable result that would inform a decision. Avoid repeating a morning update unless new context changes the next step.

## 13. Prioritize and explain every next action

Order the queue: active replies; booked interviews and deadlines; due follow-ups; approved warm outreach; new research. Prefer actions that unblock a decision or protect a relationship. For each recommended action include:

- **Action:** the smallest concrete step, with a direct link or draft if relevant.
- **Owner:** agent or user, and why handoff is needed if applicable.
- **Why now:** the reason this step matters, tied to the current hypothesis, opportunity, or deadline.
- **Expected result:** an observable output or decision, not a promised outcome.

### Fictional example: one actionable handoff

**Action:** Send the three questions in the existing conversation.  
**Owner:** User, because the channel does not support authorized agent sending in this setup.  
**Why now:** The contact offered to answer in writing; a call would add effort before the team knows whether it needs one.  
**Expected result:** One recent handoff example with the steps and tools involved, enough to decide whether to ask for more detail. If there is no reply, record “awaiting reply,” not “hypothesis tested.”

## 14. Public release checklist

Publish only the skill, blank templates, and fictional examples. Exclude real names, profiles, conversations, exports, private prospect or meeting records, project names, internal URLs and paths, account IDs, secrets, and access tokens. Do not include a populated config or copy a real conversation and merely replace its names. The disclosed Firecrawl onboarding referral link in §7 is intentionally retained. Review attachments and repository history separately before making anything public. Do not publish or change access without the user's direction.

## Definition of success

The user knows what to learn or do next, why it matters, what a useful result looks like, and who needs to act. The workflow makes progress with the setup available, keeps authorizations and real outcomes distinct, and stays useful without exposing private data or generating repetitive reminders.

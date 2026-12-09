# First 100 Customers

A human-in-the-loop GTM skill for founders working toward their first 100 customers. [`SKILL.md`](./SKILL.md) equips an AI agent to research and prioritize prospects, prepare outreach drafts, track follow-ups, support a GTM cadence, and prepare discovery calls.

The agent handles research and preparation. The founder reviews, personalizes, sends, and owns every external communication.

## Use the skill

Install `SKILL.md` as a skill in your compatible AI agent, then ask the agent to run it. The agent will inspect its available tools, interview you about your product and ideal customer profile, and save unanswered setup questions rather than making assumptions.

## What it covers

- Product, positioning, and ICP setup.
- Evidence-based prospect research using permitted sources.
- Prioritized prospect queues and founder-reviewed outreach drafts.
- Follow-up tracking, scheduling, daily reviews, and weekly metrics.
- Discovery-call preparation based on founder-provided context.

## Guardrails

- Drafts only: the agent never sends messages or invitations.
- No LinkedIn automation, scraping, or profile browsing.
- Respect platform rules, privacy laws, opt-outs, and suppression requests.
- Cite sources, label hypotheses, and never invent claims or results.
- Ask before irreversible actions or changes to external systems.

The skill adapts to the tools available in the host agent. Browsing, email, calendar, and scheduling integrations are not assumed to exist; the agent must report missing capabilities and manual alternatives.

# Social Reach

A read-only social listening and launch sentiment skill for **Microsoft 365 Copilot Cowork**.

Skill-only v1: there is no MCP server to host. Social Reach orchestrates the tools Cowork already has (web search, page fetch, the local browser and any installed connectors) and puts a source behind every number, date and quote it reports.

## What it does

| Mode | Ask it | You get |
|---|---|---|
| **Reach brief** | "What are people saying about [topic] on Reddit, X and in the press?" | Bottom line, coverage note, cited findings, sentiment themes, conflicts and a source appendix |
| **Launch pulse** | "Run a launch pulse for [feature], GA on [date], tied to [event]" | Part A: press by day, Reddit threads, X posts, themes, event tie-in, then a stop for your review. Part B, after you confirm: coverage chart, internal email draft, public LinkedIn post |
| **Follow-up** | "Refresh the sweep since [date]", "What's the source for '[stat]'?", "Turn the feedback into actions" | Only what is new, a claim trace with a verdict, or a draft action note |

Channels: press and web, Reddit, X, LinkedIn, YouTube, Hacker News, GitHub, Microsoft Tech Community, MVP blogs and newsletters, non-English coverage, and internal Viva Engage or Teams only when you ask.

## Repository layout

```
skills/
  social-reach/
    SKILL.md      # the skill
README.md
```

## Add it to Copilot Cowork

1. Keep the folder name `social-reach`; it must match the skill's `name`.
2. Upload `skills/social-reach/SKILL.md` as a personal skill in Cowork, or attach the file in Cowork and ask it to add the file as a skill.
3. Before an X or LinkedIn sweep, sign in to those sites in your browser yourself. Reddit threads can be read without signing in.

## How it was built

| Source | What Social Reach keeps |
|---|---|
| Agent Reach Research (skill-only v1 draft) | The base research workflow, the report shape and the safety rules |
| Launch press and social sentiment playbook | The context brief, the Part A / Part B flow with a review stop, press counting rules, sentiment themes, accuracy rules, public-post hygiene and the follow-up prompts |
| [Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Public paths first with escalation only for gaps, a per-channel capability table, one evidence shape for every platform, failure statuses with stop rules, evidence-honesty rules and read-only red lines |

## Guardrails at a glance

- Read-only: never posts, comments, likes, follows or messages.
- Never signs in for you and never asks for passwords, cookies or tokens.
- Never bypasses paywalls, captchas, rate limits or platform terms.
- Stops after Part A for your review; emails stay drafts and posts stay text.
- Says what it could not reach instead of guessing.

## Limits in v1

- Sign-in-walled search (X, LinkedIn) depends on your own signed-in browser session.
- YouTube transcripts depend on a transcript tool being available; otherwise it uses titles, descriptions and counts.
- Engagement counts are snapshots, labelled with an "as of" time.

## Roadmap

- **v2**: add approved Cowork marketplace connectors for deeper platform access.
- **v3**: a managed MCP endpoint, only for platforms that still need one.

## Credits

Routing, evidence-honesty and failure-handling patterns are adapted from [Agent-Reach](https://github.com/Panniantong/Agent-Reach) (MIT License, Copyright (c) 2025 Agent Eyes).

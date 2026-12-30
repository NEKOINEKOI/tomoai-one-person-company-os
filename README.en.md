# TOMOAI One-Person Company OS

<!-- TOMOAI:LANG:BEGIN -->
[中文](README.md) · **English**
<!-- TOMOAI:LANG:END -->

An operating skill for solo founders, creators, independent developers and one-person businesses.

Most business advice is written for companies with funding, time and a team. This skill does the opposite — one person, limited attention, too many ideas; the real decision is "what to do next".

Instead of generic startup advice, it makes the agent act like a hands-on operator: diagnose the current stage, pick the right module, and give one concrete next step.

## Why this exists

One-person companies usually die from getting the order wrong, not from a lack of cleverness.

Build before validating. Chase traffic before the offer is clear. Automate before the workflow runs. Cut prices before understanding the business loop. Make pivot decisions during an emotional crash.

This OS exists to keep the order straight:

```text
Validate → smallest offer → first customers → pricing → systematize with AI → review and iterate
```

## Modules

| Your situation | Module |
|---|---|
| "Is this idea real demand or just in my head?" | `idea-validation.md` |
| "What is the smallest version I can test or sell?" | `mvp-templates.md` |
| "I have no followers; where do the first customers come from?" | `first-customers.md` |
| "I need a launch checklist, not vague growth advice" | `launch-toolkit.md` |
| "How should this offer be priced?" | `pricing-model.md` |
| "How do I turn traffic into revenue and repeat purchases?" | `pricing-toolkit.md` |
| "Where should AI actually help me?" | `ai-workflow.md` |
| "Which AI tools and workflows are useful for a one-person company?" | `ai-toolkit.md` |
| "Should I continue, pivot or stop?" | `minimalist-review.md` |
| "How do I run a lightweight review?" | `review-toolkit.md` |

## How to use

Tell your agent:

```text
Use $tomoai-one-person-company-os to check whether this product idea is worth building
```

```text
Use $tomoai-one-person-company-os to design a minimal MVP I can sell within 7 days
```

```text
Use $tomoai-one-person-company-os to help me find my first 20 paying customers
```

```text
Use $tomoai-one-person-company-os to review my current business and decide whether to continue, pivot or stop
```

## What you get

Depending on your question, the skill may produce:

- Current stage diagnosis
- Core bottleneck diagnosis
- Validation plan
- MVP scope
- First-customers plan
- Pricing recommendation
- AI workflow map
- Continue / pivot / stop review conclusion
- 7-day / 30-day action plan

Default outputs are directly executable. It helps you decide the next move, not pile up another framework.

## Design

Progressive loading:

- `SKILL.md` stays lean and only routes.
- Detailed business modules live in `references/`.
- The agent reads only the module needed for the current question.

Lightweight and deep at the same time, covering the full lifecycle from idea to iteration.

## File structure

```text
tomoai-one-person-company-os/
  SKILL.md                          # Router + operating rules
  agents/openai.yaml                # UI metadata
  references/
    idea-validation.md              # Idea validation and MVP design
    mvp-templates.md                # MVP templates
    first-customers.md              # Cold start and first customers
    launch-toolkit.md              # Launch toolkit
    pricing-model.md               # Pricing strategy and business loop
    pricing-toolkit.md             # Pricing toolkit
    ai-workflow.md                 # AI tools and automation workflows
    ai-toolkit.md                  # AI toolkit
    minimalist-review.md           # Minimalist review and iteration
    review-toolkit.md              # Review toolkit
```

## Installation

Works with Claude Code, Codex, WorkBuddy, Cursor and any agent compatible with the open skill standard:

```bash
git clone https://github.com/NEKOINEKOI/tomoai-one-person-company-os ~/.workbuddy/skills/tomoai-one-person-company-os
```

If your agent does not support Skills, paste `tomoai-one-person-company-os/SKILL.md` into the conversation.

## Five core principles

1. **Validate before building** — do not spend three months only to find nobody wants it
2. **Run one commercial loop before scaling** — one loop that makes money beats ten ideas that do not
3. **Content, community, product, pricing, delivery and review are one system** — not six isolated tasks
4. **AI is leverage, not a substitute for judgment** — it amplifies your ability, it does not decide for you
5. **Do not make major business decisions at an emotional low** — stabilize first, then decide

<!-- TOMOAI:FOOTER:BEGIN -->
---

## About the Author & License

I'm Zhijing (TOMOAI), an AI content creator behind the WeChat Official Account and WeChat Channels account "智井AI", covering hands-on AI tool reviews and practical workflows.

This project and all other TOMOAI open projects are **for personal learning and self-use only. No commercial use** (including but not limited to selling, renting, integrating into paid products, offering paid services, or using in a commercial environment). Third-party dependencies, tools and assets keep their own licenses. See [LICENSE](LICENSE) for details.

<div align="center">

| WeChat Official Account · 智井AI | WeChat Channels · 智井AI |
| :---: | :---: |
| <img src="assets/brand/wechat-public-account.png" alt="智井AI WeChat Official Account" width="220" /> | <img src="assets/brand/video-channel.png" alt="智井AI WeChat Channels" width="220" /> |

Scan to follow for AI tool reviews and practical updates. Star the repo if it helps.

[@NEKOINEKOI](https://github.com/NEKOINEKOI) · 智井AI · TOMOAI

</div>
<!-- TOMOAI:FOOTER:END -->

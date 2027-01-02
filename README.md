# spider-web

[English](README.md) | [Traditional Chinese](README.zh-TW.md)

## Before / After

![Same question, two answers: a standard AI prompt lists five onboarding tips that share one assumption, while spider-web expands it into a network of four materially different branches](assets/before-after.png)

**Prompt:** "Free-trial users sign up for our SaaS and vanish before Day 2. How do we fix onboarding?"

A standard prompt tends to return five versions of one idea: explain the product better. `$spider-web` treats "fix onboarding" as one route, climbs the goal ladder to the outcome behind it, and expands across Speed, Altitude, Depth, and Range before anyone chooses a direction.

<details>
<summary>Read the full case study</summary>

**Before: standard AI prompt.** Add a tooltip tour, send a Day-1 email, shorten the signup form, add a checklist, offer a welcome video. All five assume users leave because onboarding did not explain the product well enough. None of them checks that assumption.

**After: `$spider-web`.** Start by aligning on the outcome: trial users reach real value and stay. Then:

- **A1 · Altitude, prevention.** Question who signs up. The leak may start before onboarding, with low-intent signups. Compare activation by acquisition source.
- **D1 · Depth, challenge existing beliefs.** Find out why they left. Replay Day-1 sessions and split users into "never reached value", "blocked", and "wrong fit" before fixing anything.
- **S1 · Speed, time to value.** Skip the empty state. Pre-load a sample workspace or import the user's data, so the first screen already shows a result.
- **R1 · Range, service design.** Do the first job for them. Like a concierge, ask for their goal at signup and hand back a finished first output within hours. *Hypothesis, awaiting validation.*

Every branch is kept and labeled with its evidence state. You choose a direction, then `grill-me` narrows it down. This is an illustrative example, not a recorded session.

</details>

## Version

The current version is `1.1.2`. Before starting a new task, spider-web checks the upstream version in read-only, non-blocking mode. If a newer version is available, it asks you before updating. If offline or missing permission to fetch the version, it silently skips the check.

- If you cloned the repository, run `git pull` from the clone.
- If you downloaded only the skill file, run `curl -fsSL https://raw.githubusercontent.com/JardiniTsai/spider-web/main/skills/spider-web/SKILL.md -o <your-skill-path>/SKILL.md`.

## What it does

spider-web expands an idea into a network of materially different possibilities before the user chooses a direction. It starts only when the user explicitly asks to explore with spider-web, for example `$spider-web`. Reading, comparing, or editing the skill does not invoke exploration.

The [English edition](skills/spider-web/SKILL.md) defaults to English and the [Traditional Chinese edition](skills/spider-web-zh/SKILL.md) defaults to Traditional Chinese. Both reply in the language you write in. Install exactly one edition, never both. They share the frontmatter name `spider-web` and invocation `$spider-web`.

The lihi marketing variant adapts spider-web for marketing planning. The lihi server selects one of two editions.

- [`skills/spider-web-lihi-marketing/`](skills/spider-web-lihi-marketing/SKILL.md) is the English default edition.
- [`skills/spider-web-lihi-marketing-zh/`](skills/spider-web-lihi-marketing-zh/SKILL.md) is the Traditional Chinese (Taiwan) edition.

Both editions share the skill name `lihi-marketing-strategist` and the same version. Each folder's `VERSION` file tracks the variant's version separately from spider-web.

## Exploration

Start by aligning on the original request, desired outcome, required deliverables, and real constraints. Investigate checkable facts; ask only for user decisions that cannot be obtained from existing context, one question at a time with a recommended answer. Keep unverified assumptions separate from hard requirements.

Examine all four directions, adapting the depth to the task and explaining any that do not apply:

- **Speed:** achieve the same outcome in less time while preserving functionality, quality, and acceptance conditions. Make baselines, measurement scope, and waiting time clear when comparing approaches.
- **Altitude:** trace the goal ladder from deliverable to what someone understands or accomplishes, the decision it supports, and the outcome it changes. Explore alternative mechanisms, ongoing processes, or prevention, while preserving required deliverables and identifiable inputs, actions, and observable results.
- **Depth:** improve professional quality at the same scope through the five methods below. More words, features, or impressive job titles do not establish quality.
- **Range:** restate nouns and roles as what someone needs to understand, decide, or accomplish in context; find complementary disciplines and combinations. Identify each discipline's added method, inputs, tools, and checkable result. This does not require multiple agents.

### The five depth methods

Establish external criteria before planning the work that will use them:

1. **External evaluation and feedback:** specify measurable outcomes, independent data, reproducible validation or suitable independent review, pass conditions, feedback timing, and adjustments after failure. Self-scoring or another model's agreement is not sufficient evidence.
2. **Expert tools and workflows:** investigate what domain experts do, connecting raw input → methods and tools → steps → output → criteria. Label unverified methods and tools as candidates; professional tone does not substitute for a method.
3. **Challenge existing beliefs:** identify consequential assumptions and their sources, examine supporting and opposing evidence, and state what could refute them. Prefer primary materials; internal agreement is not proof of causation.
4. **Discover new knowledge:** look for unknown signals, blind spots, or earlier indicators in existing data, and propose observations or experiments to test them. Distinguish known information, hypotheses, and validated findings.
5. **Difficult goals:** retain original acceptance thresholds and add a measurable or clearly assessable challenge that could change the method. Treat it as a hypothesis worth testing, not a guarantee; do not redefine measurements, remove features, or skip real conditions to meet it.

Explore these methods at enough detail to distinguish mechanisms, explain inapplicable methods, and label proposed experiments as plans. Full experiments for every unchosen idea are not required.

### A complete, revisitable network

Expand breadth-first across the four directions, task-relevant axes, and their combinations. Keep stable node identifiers and record meaningful differences, assumptions, evidence status, methods, acceptance criteria, risks, and dependencies; share common evidence and dependencies rather than repeating them. Apply business and model-progress considerations where relevant. Verify consequential capability claims with sources and dates, and include physical prerequisites, handoffs, and waiting time.

Missing data limits verification, but need not stop exploration: include reasonable new mechanisms as **hypotheses awaiting validation**, with the missing evidence and how to refute them. Never present hypotheses as facts. Continue while materially different mechanisms remain; explain saturation or concrete limits. Any recommendation within incomplete exploration must be conditional and must not claim completeness.

Show all generated nodes and their relationships before grouping or recommending. Preserve every branch and its lookup path so the user can return to it. For a large network, provide the full artifact with a navigable index rather than only a shortlist. There are no fixed stage, node, per-round, or table-column quotas.

### Recommendations in plain language

After the full network, you'll see 2–3 distinct options drawn from related branches, or just one if only one makes sense. Each option opens with a sentence describing what to do. It explains when the approach fits, its benefits and costs, what you'll need, how to start, how to judge results, and what still needs testing. Original branch IDs appear only at the end of each option for reference.

spider-web recommends one option based on your goals and constraints. It explains the tradeoffs, uncertainties, and what to try or verify if a prerequisite falls through. If you haven't chosen yet, it asks one question about which direction to take and waits for your answer. Exploring another level follows the same order, with the full network for that level first and plain-language recommendations afterward.

## Selection, grilling, and authorization

After the user selects a branch, check how concrete it is. If it still defines a high-level strategy, such as a market, audience, or broad direction, ask in the same turn whether to explore one more level of concrete approaches or go straight to `grill-me`. Include a recommendation and the reason for it. If the user chooses further exploration, hold the chosen direction and hard constraints fixed, then present the next level of the network for selection.

When the user proceeds to grilling, rewrite the branch as the next task, covering the goal and deliverables, assumptions, raw materials, methods and tools, environment and physical dependencies, original acceptance and challenge goals, external criteria, and unresolved decisions. Use the available `grill-me`, which hands off to `grilling` in the source environment. Ask one question at a time in decision-dependency order, include a recommended answer, and wait. Cover both logistics (budget, timeline, channels, and tracking) and the solution itself (concrete approach, core angle, design decisions, and deliverable specifications). Investigate checkable facts yourself and keep questions focused on the chosen branch.

If neither entry is available, disclose that and follow the same one-question-at-a-time principles without claiming to have run an unavailable skill.

Once grilling is complete, give the user a complete final draft of the plan, proposal, or specification and pause for review. For implementation or delegation that still needs authorization, request approval after the user has reviewed the full draft and proceed only once they explicitly confirm. Carry forward choices and authorization already given.

**Exploration is not execution authorization.** Research and read-only checks do not grant permission for product implementation, spending, external commitments, or irreversible actions. External or irreversible actions require separate authorization when it has not already been given.

## Install and invoke

Follow [AGENTS.md](AGENTS.md). Copy either `skills/spider-web/` (English) or `skills/spider-web-zh/` (Traditional Chinese) into your agent's skills directory, never both. If the loader uses directory names, name the installed directory `spider-web`; `SKILL.md` must be at its root. Skills directory locations depend on the agent environment.

Install the companion skills `grill-me` and `grilling` in the same environment for the intended handoff. They are not bundled here. The existing upstream reference is [Matt Pocock's skills repository](https://github.com/mattpocock/skills), with [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) and [grilling](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling). Preserve their original content and leave already installed companions in place.

Both entries retain `allow_implicit_invocation: false` in `agents/openai.yaml`. Even when that metadata is not read, the core requires an explicit request to use spider-web. A generic request for ideas does not activate it.

```text
$spider-web I want to… first expand the possibilities, don't execute.
```

## Sources and credits

This is a custom skill inspired by Felix Rieseberg, not a skill published or endorsed by him. The core cites his Slush talk [“Be More Ambitious”](https://www.youtube.com/watch?v=ig6qrUzLd1c): four directions around 09:33, Altitude around 10:31, Depth around 15:16–20:30 (evaluation first at 20:15), Range around 20:30, and products and model progress around 22:57. His article [How to Be More Ambitious](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) is a cross-reference for expert methods, raw materials, tools, external evaluation, and task rewriting; article content is not presented as a quotation from the talk.

Breadth-first exploration, full branch preservation, business considerations, physical conditions, and the `grilling` handoff come from the existing spider-web design. Node records and evidence states are this skill's operational design. The core records a 2026-12-01 revision at Tony's direction to strengthen ideation before `grill-me`.

## License

MIT License. See [LICENSE](LICENSE).

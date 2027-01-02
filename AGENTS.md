# AGENTS.md

This file guides agents installing `spider-web`. The sources of truth are `skills/spider-web/SKILL.md` for the English edition and `skills/spider-web-zh/SKILL.md` for the Traditional Chinese edition.

Install exactly one entry, never both: both use the frontmatter name `spider-web` and invocation `$spider-web`. Copy the chosen folder into the agent's skills directory. If the loader uses the folder name, name the installed folder `spider-web`. Its root must contain `SKILL.md`.

The repository root contains `VERSION`, a plain-text version file. For every release, update `VERSION` and the version numbers in `skills/spider-web/SKILL.md` and `skills/spider-web-zh/SKILL.md` together so all three match.

## Variant

The lihi marketing variant uses `skills/spider-web-lihi-marketing/` for the English default edition and `skills/spider-web-lihi-marketing-zh/` for the Traditional Chinese (Taiwan) edition. The lihi MCP server selects the edition, fetches its content, and caches it. The user's AI does not read GitHub directly.

Both editions share the frontmatter name `lihi-marketing-strategist` and invocation `$lihi-marketing-strategist`. This name is distinct from `spider-web`, so the rule to install exactly one `spider-web` edition still applies. Keep `allow_implicit_invocation: false` in both editions' `agents/openai.yaml` files so the variant starts only on explicit user request.

Keep the same variant version in both folders' `VERSION` files. Updating the variant does not require changing the repository root `VERSION` or the version numbers in the two `spider-web` entries.

## Invocation and current behavior

Invoke only when the user explicitly requests exploration with spider-web, for example `$spider-web`. Reading, comparing, or editing it is not an exploration request. Preserve `allow_implicit_invocation: false` in both `agents/openai.yaml` files.

The core aligns outcomes and constraints, then explores Speed, Altitude, Depth, and Range. Depth uses external evaluation and feedback, expert tools and workflows, challenging existing beliefs, discovering new knowledge, and difficult goals, with external criteria established before the work that uses them. Follow the core's definitions and the [README](README.md); do not impose the obsolete fixed stages, node counts, per-round quotas, or table columns.

Present the complete generated network before recommendation or selection, preserving all branch identifiers and lookup paths. Missing data can still permit hypotheses awaiting validation; label them and their evidence needs, never as facts. Disclose exploration limits. After the full network at each level, group related branches into 2–3 distinct, self-contained options in plain language (one if only one is viable). Put IDs at the end of each option. Recommend one with tradeoffs and a fallback, then ask one question and wait if the user has yet to choose.

After the user chooses a branch, check whether it defines an executable approach, specification, or architecture. If it is still a high-level strategy, such as a market, audience, or broad direction, ask in the same turn whether to expand that branch one more level or go straight to `grill-me`. Include a recommendation and the reason for it. If the user chooses to expand, keep the chosen direction and hard constraints fixed and present the next level for selection.

When the user proceeds to grilling, rewrite the chosen direction as the next task and hand off to `grill-me` / `grilling`. Ask one question at a time with a recommended answer and wait for the reply. Cover both logistics (budget, timeline, channels, and tracking) and the solution itself (concrete approach, core angle, design decisions, and deliverable specifications). Research checkable facts yourself.

After grilling, always deliver a complete, directly reviewable final draft of the plan, proposal, or specification and pause for review. Start implementation or delegation that still needs authorization only after the user has reviewed the full draft and explicitly confirmed. Carry forward choices and authorization already given.

Exploration is not execution authorization. Research and read-only checks do not authorize implementation, spending, external commitments, or irreversible actions. External or irreversible actions require separate authorization when not already given.

## Install companions

Install `grill-me` and `grilling` in the same environment for the intended handoff. They are not bundled. The source environment uses `grill-me` to start `grilling`; the repository's existing upstream references are:

- [mattpocock/skills](https://github.com/mattpocock/skills)
- [`skills/productivity/grill-me/`](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me)
- [`skills/productivity/grilling/`](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling)

Copy companion folders byte-for-byte, preserving the names `grill-me` and `grilling`. Do not rewrite, summarize, or edit their contents or history. If already installed, leave them in place; do not overwrite them. Recording the upstream commit is optional.

If neither entry is available at runtime, disclose that and follow the core's one-question-at-a-time handoff principles. Do not claim to have run an unavailable skill.

## Verify installation

Confirm the loader discovers exactly one `spider-web` entry and the intended companions `grill-me` and `grilling`. Each intended skill must have `SKILL.md` at its root with a valid matching frontmatter name. Report which were newly installed, already present, or unavailable. Updating this GitHub repository does not update or reload every user's installed environment.

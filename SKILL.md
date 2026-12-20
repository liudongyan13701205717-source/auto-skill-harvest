---
name: auto-skill-harvest
description: >
  Use at the end of any completed task or round of work, or when the user says
  沉淀/记住这个/学下来/更新技能/总结一下这轮/收尾 (harvest / remember this /
  update skills / wrap up this round). Harvests reusable procedural knowledge
  from the current round (workflows, checklists, decision rules, tool-usage
  patterns) into a global OpenCode skill, merging into an existing skill when
  possible. Does NOT apply to facts, pitfalls, or reference material that only
  needs to be searchable — those go to your passive knowledge base (e.g. gno).
version: 2.0.0
allowed-tools: Read, Edit, Write, Glob, Grep, Bash
---

# Auto Skill Harvest（自主技能沉淀）

> English main file (v2.0.0). The Chinese edition is archived as `SKILL.zh.md`;
> the two are equivalent — update both in sync.

## Purpose

Hermes-style: at the end of each round of work, the agent autonomously decides
whether the round produced reusable **procedural knowledge**; if so, it writes
or merges it into a global skill, fully autonomously, without interrupting the
user, reporting a single line at the end.

## Step 1: Routing decision (before any write)

Classify each piece of reusable knowledge from this round — **pick one
destination, never write both**:

| Knowledge kind | Destination | Test |
|---|---|---|
| Procedural behavior | **Written as a skill by this skill** | A workflow, checklist, or decision rule you want **auto-triggered and followed** in future sessions ("when X, do Y steps") |
| Reference facts | **Passive knowledge base (e.g. gno)** | Pitfall records, facts, API usage, environment snapshots that only need to be **searched for** later |

- Skip unless: knowledge is **reusable** + **changes future agent behavior** + **not one-off** — all three must hold before writing a skill.
- Pure chat, pure Q&A, single-file tweaks, read-only lookups → no output, just finish (a valid outcome).
- One piece with both behavior steps and background facts: steps go to the skill, facts go to the knowledge base; each references the other.

## Step 2: Dedup check (avoid overlap with skill library and knowledge base)

1. Search the passive knowledge base (e.g. `gno search "<topic keywords>"`) —
   confirm there is no better home; if an existing entry is essentially a
   behavior workflow, add one line there — "behavior part harvested as skill
   <name>" — without duplicating the body.
2. List the global skills directory and `grep` keywords — find an existing
   skill to merge into.
   - Found a home → use `edit` to merge into its matching section
     (Workflow/Patterns/Do NOT); merging must lose none of either side's unique
     information; extend the trigger description as needed.
   - No home → create a new skill directory.

## Step 3: Writing (new skills) — where it goes

**Location (OpenCode)**:

| Level | Path | Use |
|---|---|---|
| Global skill (default) | Windows: `C:\Users\<you>\.config\opencode\skills\<kebab-case-name>\SKILL.md`; Linux/macOS: `~/.config/opencode/skills/<kebab-case-name>/SKILL.md` | Applies to all sessions and projects; harvested knowledge goes here by default |
| Project-level skill | `<workspace root>\.opencode\skills\<kebab-case-name>\SKILL.md` | Only applies to that repo/project (project-specific conventions); travels with the project |

- One **directory per skill**; directory name = skill name (kebab-case); the
  directory must contain a `SKILL.md` (fixed filename).
- Default to the global directory; only write project-level when the knowledge
  clearly belongs to a single project.
- Activation timing (OpenCode desktop, observed 2026-12-20): recognized as an
  available skill in the same session right after writing, no restart needed;
  if a session doesn't pick it up, reopening the session loads it. Other
  clients follow their own skill-loading mechanisms.
- Don't move or rename the directory afterwards; a rename changes trigger
  conditions — check any knowledge-base entries referencing it.
- Quality bar: description in imperative voice, with both Chinese and English
  trigger words, ≤512 characters, with explicit negative signals; body ≤150
  lines, structured as purpose → routing/trigger conditions → workflow with
  `Skip unless:` gates → anti-patterns; every decision rule must carry a
  concrete, checkable `Skip unless:` condition; critical constraints in the top
  third of the file.
- New skills take effect immediately, **no user confirmation needed**; report a
  single line afterwards: "Harvested skill `<name>`: <one line on what it teaches and when it triggers>".

## Step 4: Wrap-up

- No new reusable behavior knowledge this round → just say so, write nothing
  (the most common, normal outcome).
- After creating/merging skill files, no knowledge-base re-index needed (skill
  directories are outside the knowledge-base index).
- Do not re-harvest this skill's own run process.

## Anti-patterns (Do NOT)

- Do not write pitfall records or fact snapshots as skills (that's the passive
  knowledge base's job; double-writing means maintaining two places).
- Do not force a skill just because "the round should learn something" —
  coming back empty-handed is a passing result.
- Do not use first-person or vague marketing language in the description
  ("I'm good at…", "helps with…").
- Do not create a skill whose trigger scenarios overlap an existing one; merge
  instead.
- Do not harvest anything the user explicitly said to skip ("don't record",
  "lightweight", "skip the knowledge base").

## Example

This round: helped the user debug an all-red OpenCode MCP situation, and
summarized a triage order of "check config first → then processes → bisect by
commenting entries".

- Decision: this is "when X, follow steps Y" behavior knowledge → skill.
- Dedup: the knowledge base already has an entry on the all-red MCP triage →
  harvest the behavior order as a skill, add one pointer line to the entry.
- Write: create `mcp-all-red-triage`, description with triggers like "MCP 全红"
  / "MCP servers all failing", body with the triage workflow (every step gated
  with `Skip unless`).
- Report: one line.

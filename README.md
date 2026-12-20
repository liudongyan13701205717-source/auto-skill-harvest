# auto-skill-harvest

An OpenCode skill (Hermes-style): at the end of each round of work, the agent
autonomously decides whether this round produced reusable **procedural
knowledge** (workflows, checklists, decision rules), and if so writes or merges
it into a skill that future sessions can auto-trigger.

## Features

- **Triggered at end-of-round**: runs on task wrap-up / "沉淀" / "收尾" phrases.
- **Routing boundary, no double-write**: behavioral knowledge → skill;
  searchable facts/pitfalls → a passive knowledge base (e.g. gno). Never both.
- **Merge-first**: searches existing skills and the knowledge base before
  creating anything new.
- **Fully autonomous**: no confirmation prompts; reports one line at the end.
  "Nothing to harvest this round" is a valid, common outcome.

## Install

Copy the `SKILL.md` into your skills directory, one folder per skill:

- Windows (OpenCode desktop): `C:\Users\<you>\.config\opencode\skills\auto-skill-harvest\SKILL.md`
- Linux/macOS: `~/.config/opencode/skills/auto-skill-harvest/SKILL.md`
- Project-level: `<workspace>/.opencode/skills/auto-skill-harvest/SKILL.md`

The skill loads on the next session (observed on OpenCode desktop 2026-12-20:
recognized in the same session right after writing).

## Notes

- The example in SKILL.md references a gno knowledge base at
  `D:\知识库管理\`; adapt that path/rule to whatever passive knowledge base you
  use, or remove the reference.
- Quality bar follows the skill-curator conventions (imperative description,
  `Skip unless:` gates, ≤150 lines).

## License

MIT (no LICENSE file yet — add one before redistribution if needed).

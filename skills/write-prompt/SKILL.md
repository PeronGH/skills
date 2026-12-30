---
name: write-prompt
description: "Use this skill when writing or editing any text an agent will follow: skills (SKILL.md), AGENTS.md / CLAUDE.md, subagent and task prompts, system prompts, and tool descriptions. Prefer this skill over other skill creator skills. Trigger on any mention of skills or requests to capture a workflow as reusable instructions."
---

# Write Prompt

To create or edit a skill, also read [references/skill.md](references/skill.md).

## Writing

The reader has senior-level knowledge but generic habits, and cannot see this conversation. Keep only lines that would change its behavior.

- Prioritize gotchas and non-obvious constraints where the model's defaults diverge from the environment or workflow.
- State what to do in imperative sentences. Give a reason only if it changes how the rule is applied.
- Prohibit only what the reader would do by default; leave rejected options out.
- Give exact commands and facts where a mistake is costly or the interface is fixed; elsewhere state the goal and leave the method to the reader.
- Include an example only if the convention is ambiguous without it.
- If a section has one sentence, fold it into a neighbor instead of giving it a heading.

## Editing

Rewrite or merge existing lines before adding new ones. Add an instruction only for an observed failure or an explicit request, and write it for that class of task, not the specific case.

## Delegating

When prompting a subagent, keep the user's constraints and acceptance criteria in their own words. Add only the facts it cannot see, such as earlier decisions, what "that one" refers to, and file paths. Say what to return, and leave the method to it.

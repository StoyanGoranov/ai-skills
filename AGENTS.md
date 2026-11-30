# Repository skills

- The canonical repository skills are the immediate subdirectories of `skills/` that contain a `SKILL.md` file. Treat them as available repository workflows even when they are not listed in the session's injected skill catalog.
- At the start of a task, inspect the YAML `name` and `description` fields in `skills/*/SKILL.md` to decide whether a repository skill applies. Read only this discovery metadata up front, not every skill body.
- If the user names a repository skill, or the task clearly matches its description, read that skill's `SKILL.md` completely before taking task actions and follow its instructions. Resolve referenced files relative to the skill directory and read only the resources required by that skill.
- If the same skill is already present in the injected skill catalog, use the catalog-provided path instead of loading a duplicate copy from `skills/`.
- When more than one skill applies, use the smallest set that covers the task and state the order in which they will be used.

# Jira Planner — User Preferences and Memory

Loaded by `process.md` on new-task intent (steps 2 and 6). `SKILL.md` references this for the detailed mechanics; on session start the skill only needs to parse `config.user.defaults` and `config.user.notes` and keep them in working context.

## `config.user.defaults`

Fallback values applied during `process.md` step 6 when the user did not specify:

- `user.defaults.priority` → use as `priority.name` when the user did not pick one. If `null`, fall back to the standard "Medium = default" rule.
- `user.defaults.assignee` → use as `assignee` (accountId or `current`) when the user did not pick one. If `null`, do not set assignee — let Jira's default apply.

### Defaults vs standard heuristics

If `user.defaults.priority` is set AND the standard rule (Highest = blocks/safety, High = serious, Medium = default) would have picked a **higher** severity than the user's default — surface a one-line warning: "Your default is `<X>`, but the standard rule for this case suggests `<Y>` (reason: <why>). Apply default or bump?" Don't silently downgrade severity.

## `config.user.notes[]`

Free-text instructions. Skill scans every entry at step 2 (clarify) and step 6 (build task), surfaces any whose subject overlaps with the current ticket. Examples (user-defined, not skill-defined):

- Aliases — "Mobile = `<FieldA>=<ValueA>` + `<FieldB>=<ValueB>`".
- Auto-mention rules — "Always @-mention `<user>` on Bug create in `<PROJECT_KEY>`".
- Body conventions — "Regression bugs: append 'Worked in vX' to the body".
- Default link patterns — "Performance work → link blocks `<EPIC-KEY>`".

### How to apply a note

1. Match by keyword overlap with the user's current request (project key, issue type, custom field name, body keyword). Use semantic judgment — "regression", "broken since", "worked yesterday" all signal the same thing.
2. Surface the matching note once, paraphrased: "Note from your config says: 'X'. Apply?"
3. Default to apply unless the user declines; record the choice for the current ticket only — a later ticket in the same session may re-surface the note.
4. Never apply a note silently — always show what you are doing because of it.

### Ambiguous-note handling

- **Body-modifying** ("append X", "prepend Y") — if the note doesn't say WHERE, ask once: "Insert at top, under Prior analysis, or end?" Cache the answer for the session.
- **Action-implying** ("@-mention X", "watch Y", "label Z") — if the mechanism is ambiguous (body text vs Jira watcher vs label vs ADF mention), ask once. Cache for session. Default for `@-mention` ambiguity is **add to body as text** (markdown stays portable). ADF mention nodes only if user explicitly picks that.
- **Conflict with `required` custom fields or `automation` rules** — config-level rules win. Notes never override `required: true`, `summaryPrefixFromField`, or `autoLabelsFromFields`. Flag the conflict to the user.

### Writing back to `user.notes[]`

When the user says "remember this for jira-planner", "save this rule", or otherwise expresses a durable preference (in any language) — propose appending a one-line note. Show the diff, get explicit confirmation, then write. Format: one entry per item, plain text, no nested structure. **This is the only write path the skill has into the `user:` namespace.**

The skill does **not** rewrite or reorder existing `user.notes` entries — user-added ordering is preserved.

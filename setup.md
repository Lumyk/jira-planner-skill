# Jira Planner — Setup

First-run discovery workflow. Triggered by `SKILL.md` when `config.local.yaml` is missing, OR explicitly by `/jira-planner setup` / `/jira-planner setup --refresh`.

**UI language reminder.** Every `AskUserQuestion` prompt, option label, and option description in this file is written in English as the canonical reference. At runtime, translate them into the user's conversation language (detected from recent user messages) before showing. See `SKILL.md` → "Conversation language" for the rule. This applies from the very first question (step 0), before `config.bodyLanguage` is known.

**Tenant-data hygiene — strict (applies to every `AskUserQuestion` in this file).** Setup runs before any `config.local.yaml` exists. Therefore the skill must never pre-fill `AskUserQuestion` options with concrete tenant values recalled from prior-session memory, the model's training data, or any other context outside this turn. Specifically:

- **Project keys, custom-field IDs/names, option IDs, ticket keys, repo paths (`<org>/<repo>`), Atlassian site domains, API URLs, accountIds, label names, automation field names** — never list any of these as `AskUserQuestion` options, and never bake them into the question prompt text either ("e.g. your COM project" is just as much a leak as listing `COM` as an option). Use a single open-ended question and let the user type the value via the "Other" path.
- **Allowed pre-fill sources, in priority order:** (1) values discovered in this turn via MCP/acli read calls — e.g. `getAccessibleAtlassianResources` returns a site, `getJiraProjectIssueTypesMetadata` returns issue types; (2) values the user has actively typed in a chat message during this conversation. Anything outside (1) and (2) — including "I remember from last session that the user uses project KEY X", `MEMORY.md`, `CLAUDE.md`, `GEMINI.md`, any system-injected context block, auto-attached files — is forbidden. **System-injected context is not "the user typing".**
- **Generic placeholders must be obviously fictional** — `<PROJECT_KEY>`, `<EPIC-KEY>`, `<org>/<repo>`, `<your-domain>`, `<KEY>-1234`. Avoid real-looking strings (`acme-corp`, `example.com`, `foo-app`) — they prime pattern-matching back toward the user's actual tenant. Angle brackets are preferred because they signal "fill this in".
- **Detected values may be surfaced as the default option label** (e.g. acli auth points to `<site>` → show that one site as the default option). They were obtained in this turn from a live tool call, not from memory.

Violating this rule is what makes the skill leak tenant info during setup. Treat the rule as non-negotiable.

**Three paths:**

- **Path A — paste-in.** If the user already has a `config.local.yaml` (e.g. shared by a colleague) and includes it in the conversation, validate it against `config.example.yaml` schema and write it directly. Skip discovery entirely.
- **Path B — full guided discovery.** Walk the user through detection + `AskUserQuestion` prompts and synthesize the YAML for every project they work with.
- **Path C — minimal bootstrap.** When the user has a well-specified single ticket and wants to act now, discover only enough config to create that one ticket: `cloudId`, the target project's `issueTypes`, and the custom fields the user has values for. Defer the rest until a later `--refresh`.

Detect path at step 0; the rest of this file is Path B unless noted. Path C deviates from Path B as called out under each step.

## 0. Detect mode

Scan the most recent user messages for:
- A fenced YAML block whose top-level keys include at least `site`, `cloudId`, and `projects`.
- An explicit user phrase (in any language) like "use this config", "paste this YAML", "save this config".

If either is present → **Path A**:

1. Parse the YAML.
2. Validate top-level keys against `config.example.yaml`: required = `site`, `cloudId`, `projects`, `bodyLanguage`. Optional but recommended = `researchRepos`, `researchBaseDir`, `apiDocs`, `defaultReporter`, `user`.
3. For each project entry: confirm `issueTypes`, `customFields` (with `id`/`type`/`required`), and `automation` keys exist (lists may be empty).
3b. If `user:` section is present, validate it is an object with optional `defaults: {priority, assignee}` and `notes: [list of strings]`. Reject other keys under `user:` (the skill doesn't know what to do with them).
3c. **Value-shape validation** — beyond presence, check the obvious shape of each value:
   - `site` → bare hostname, no scheme, no path (matches `[a-z0-9-]+\.[a-z0-9.-]+`). Reject `https://…`, paths, IPs.
   - `cloudId` → UUID v4 form (`[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}`). Placeholders like `"unknown"`, `"please-detect"`, anything non-UUID → reject.
   - `bodyLanguage` → ISO 639-1 two-letter code (`en`, `uk`, `de`, …) or two-letter + region (`pt-BR`).
   - Each `projects.<KEY>.customFields.<NAME>.id` → matches `^customfield_\d+$`. Reject `customfield_X`, missing prefix, or empty.
   - Each `projects.<KEY>.customFields.<NAME>.type` → one of `single-select`, `multi-select`, `text`, `number`, `date`, `user`, `team`, `any`.
   - Each project key → uppercase letters/digits, starts with a letter (`[A-Z][A-Z0-9]+`).
4. **Transport sanity check (Path A also).** Run `acli jira auth status 2>&1`. If `ACLI_AVAILABLE=true` and the authed site differs from `config.site` → warn the user via `AskUserQuestion`: "acli is authed to `<X>` but the pasted config targets `<Y>`. Disable acli for this skill, switch acli (`acli jira auth login --site <Y>`), or proceed with MCP only?" Don't write the config until resolved. This catches the case where a colleague's config doesn't match the local acli auth.
5. Print a one-line summary: "Config: <N> projects, <M> custom fields, language=<X>".
6. `AskUserQuestion`: "Write this to `config.local.yaml`? (yes / refine / cancel)".
7. On `yes` → write to `~/.claude/skills/jira-planner/config.local.yaml`. Done.

**On any validation failure in steps 2-3c:** never write a partial or invalid config. List every offending field + the rule it failed (`site: "https://..." — must be a bare hostname`, `cloudId: "unknown-please-detect" — must be a UUID`, …) and route the user into `refine` (step 6) so they can re-paste a corrected block. Validation is a gate, not a warning.

If no pasted YAML is detected → ask via `AskUserQuestion`:

> Setup mode?
> - **Full** — walk through every project, custom field, and automation (recommended on first install).
> - **Minimal** — discover only enough to create the ticket I just described (fastest).
> - **Cancel** — don't touch config; stop.

`Full` → continue to step 1 (Path B). `Minimal` → continue to step 1 with the deviations noted under each step (Path C).

## 1. Detect transport

```bash
acli jira auth status 2>&1
```

- Exit 0 + `✓ Authenticated` → record `ACLI_AVAILABLE=true` and the site the CLI is authed to.
- Anything else → `ACLI_AVAILABLE=false`.

```
mcp__claude_ai_Atlassian__getAccessibleAtlassianResources
```

Returns one or more `{ id, name, url }` site objects. If the user has multiple, ask via `AskUserQuestion` which one to use.

**Site mismatch check (enforce here, don't defer to runtime):** if `ACLI_AVAILABLE=true` and the `acli`-authed site differs from the MCP-picked site → `AskUserQuestion`: "acli is authed to `<X>` but you picked `<Y>`. Switch acli (`acli jira auth login --site <Y>`), disable acli for this skill, or keep both and re-run setup?" Don't write the config until the user resolves the mismatch.

If MCP `getAccessibleAtlassianResources` is unavailable → fall back to `mcp__jira__*` discovery (some MCP servers expose a different shape; adapt).

## 2. Ask the core 4 questions

Use `AskUserQuestion`. Combine into 2 batches of 2 (the tool caps at 4 per call).

**Batch A:**
1. *Atlassian site* — pre-fill from step 1 detection.
2. *Project keys* — comma-separated, e.g. `PROJ, OPS`. **Path C:** ask for ONE project key (the target for the user's current ticket).

**Batch B:**
3. *Body language* — `en`, `uk`, or paste a new language code (you'll need to add a language map to `body-templates.md`).
4. *Research base directory* — default `~/Projects/jira-planner-research/`. Used when the new-task flow clones repos for subagent research. **Path C:** skip — write the default, no question.

## 2c. Optional preferences (Path B only)

**Path C:** skip entirely — leave `defaultReporter` and `user.*` unset; the skill applies safe fallbacks.

Single `AskUserQuestion` batch with 2 questions:

1. *Default reporter when creating tickets?* — options:
   - `current` (use the authenticated user — most common)
   - `<paste accountId>` (a specific account)
   - `skip` (don't set; Jira's default applies)

   Record into top-level `defaultReporter`.

2. *Set personal defaults (priority/assignee fallback)?* — options:
   - `yes` — follow up with two text inputs: priority (`Highest`/`High`/`Medium`/`Low`/`Lowest` or `null`) and assignee (`current`, accountId, or `null`).
   - `skip` — leave `user.defaults.{priority, assignee}` both `null`.

   Record into `user.defaults`. Always write the `user:` section even if both are `null`, with `notes: []` empty — this gives the user an obvious place to add notes later.

## 3. Per-project metadata

For each project key from question 2:

### 3.0. Project label (Path B only)

Before pulling metadata, ask the user one `AskUserQuestion` per project to capture human context:

> Project `<KEY>` — pick a short label and role:
> - *name* — free-form human name (e.g. "Acme Mobile App", "Beta Backend"). Used when the skill needs to disambiguate "the mobile project" vs key references.
> - *role* — one of `mobile` / `web` / `backend` / `library` / `other`. Drives default research-repo prioritization (mobile projects prefer iOS/Android repos; web/backend prefer their respective stacks).

Record into `config.projects.<KEY>.name` and `config.projects.<KEY>.role`.

**Path C:** skip — set `name: <KEY>` (key as fallback label) and `role: other`.

### 3a. Issue type IDs

```
mcp__claude_ai_Atlassian__getJiraProjectIssueTypesMetadata
  cloudId: <from step 1>
  projectIdOrKey: <KEY>
```

Map each `{ name, id }` to `config.projects.<KEY>.issueTypes[<name>] = <id>`.

### 3b. Custom fields + option IDs

Pick one issue type (Bug if present, else the first). Pull its full meta:

```
mcp__claude_ai_Atlassian__getJiraIssueTypeMetaWithFields
  cloudId: <UUID>
  projectIdOrKey: <KEY>
  issueTypeId: <BUG-ID or first>
```

For each field where `schema.custom` is present (i.e. it's a project-specific custom field):
- Record `customFields.<HumanName>.id = <fieldId>`.
- Record `type`: `multi-select` if `schema.type == "array"` else `single-select` if `allowedValues` exists, else `text`/`number`.
- Record `required` from `required` flag.
- For select fields, record each `allowedValues[i].value → allowedValues[i].id` under `options`.

### 3c. Cross-check against recent live tickets

**Path C:** skip this step entirely — the user has values for the fields they need; rediscover later via `--refresh` if a create fails.

**Path B:** createmeta sometimes hides fields. JQL the 5 most recent tickets:

```
mcp__claude_ai_Atlassian__searchJiraIssuesUsingJql
  cloudId: <UUID>
  jql: "project = <KEY> ORDER BY created DESC"
  fields: ["customfield_*", "labels", "timetracking", "parent"]
  maxResults: 5
```

For any `customfield_*` that appears populated in the JQL results but is **not** in the createmeta output → flag it for the user via `AskUserQuestion`: "Field `customfield_XXXXX` is used by recent tickets but isn't on the create screen. Add to config?" If yes, pull options via a separate `getJiraIssueTypeMetaWithFields` call.

**Cap iteration at 3 issue types** to bound MCP cost. If after 3 types the field's options are still not exposed by createmeta → record it as `type: text` (or `unknown`), `required: false`, with an empty `options` map, and add a free-text note: "options unknown — fill manually or hit `--refresh` after a create succeeds".

## 4. Automation discovery

**Path C:** skip — write `automation` keys as empty defaults (`summaryPrefixFromField: null`, both lists `[]`). The skill will detect doubled prefixes or unexpected labels on post-create verify and prompt the user to add automation rules then.

**Path B continues below.**

Most Jira instances have project-specific automations the skill must work around. Ask via `AskUserQuestion` (single question, multiSelect):

> Which automations does this project use?
> - Summary prefix from a field (e.g. `[API] foo` from Component field, or `[iOS] foo` from Platform field)
> - Labels populated from custom fields
> - Issue split when a multi-value field has 2+ values
> - None / unknown

For each `yes`, follow up with one targeted question to identify the source field name (e.g. "Which field drives the summary prefix?" — list customfield names from step 3b).

Record into `config.projects.<KEY>.automation`:
- `summaryPrefixFromField`: field name or `null`.
- `autoLabelsFromFields`: list of field names.
- `multiValueSplitsIssue`: list of field names.

## 5. Epic / parent gotcha + sample link

Two `AskUserQuestion` prompts per project.

**5a. Epic field probe.** Step 3b already pulled createmeta. If `customfield_10014` (Epic Link) is in the createmeta output for this project, the instance accepts it — record nothing under `epicGotchas`. If it is **absent** from createmeta for the Bug type, ask:

> Project `<KEY>` does not expose `customfield_10014` / `epic_link` on the Bug create screen. Does this Jira instance require `parent` for epic linking?
> - `yes — use parent` → record `epicGotchas: [{ field: customfield_10014, action: rejected_use_parent_instead }]`.
> - `no — epic_link works elsewhere` → record `epicGotchas: []`.

**5b. Sample link reference.** Ask explicitly:

> Sample "blocks" link in project `<KEY>` (lets the skill verify link direction). Pick a recent ticket pair where A blocks B. Reply as `<actor-key> blocks <recipient-key>`, e.g. `<KEY>-1234 blocks <KEY>-5678`, or `skip` if you can't recall one.

Parse into `projects.<KEY>.sampleLink.blocks = { actor: "<A>", recipient: "<B>" }`. On `skip` → `sampleLink: {}`.

## 6. Research repos (optional)

**Path C:** skip — write `researchRepos: []`.

**Path B continues below.**

`AskUserQuestion`: "Do you want to map research repos per app/platform? (yes / skip)".

If yes, ask the user to paste a free-form list, one entry per line. The expected schema for each entry is:

```
app=<AppName>   platform=<Platform>   repo=<org>/<repo>
```

`platform` can be anything the user uses to group code by deploy target (`iOS`, `Android`, `Web`, `backend`, `mobile`, …). The user supplies every `<AppName>`, `<Platform>`, and `<org>/<repo>` value — do **not** pre-fill any concrete repo path. Skill files must never list real org/repo paths.

After parsing:
1. For each row, validate the format. If a row doesn't match `app=… platform=… repo=…` → ask the user to re-paste just that row.
2. Validate the `<org>/<repo>` syntax (`gh repo view <org>/<repo>` if `gh` is on PATH; HTTP 200 on `https://github.com/<org>/<repo>` otherwise). On failure, log a warning but accept — the user may use a non-GitHub host.
3. Confirm the full parsed list back to the user before writing.

Record into `config.researchRepos`.

## 7. API docs (optional)

**Path C:** skip — write `apiDocs: { rest: {}, graphql: {} }`.

**Path B continues below.**

Two-step flow.

**7a. REST endpoints.** `AskUserQuestion`: "Do you have REST API docs/blueprints to register? (yes / skip)". If `yes`, ask the user to paste a free-form list, one per line, in `<key>=<url>` form (the `<key>` is a short label the user picks — `<label-1>=<url-1>`, `<label-2>=<url-2>`, etc.). Do **not** pre-fill any concrete URL or label — the user supplies everything.

**7b. GraphQL endpoints.** Same flow: ask `yes / skip`, then collect `<key>=<url>` lines.

Parse into `config.apiDocs.rest` (a key → URL map) and `config.apiDocs.graphql` (same shape). On `skip`, write `{}`.

## 8. Render + confirm + write

1. Assemble the YAML in memory.
2. Show the user a full preview (fenced YAML block).
3. `AskUserQuestion`: "Write to `~/.claude/skills/jira-planner/config.local.yaml`? (write / refine / cancel)".
4. On `write` → write the file. Set `cache.lastVerified` to today's ISO date. For Path C, also add `cache.notes: ["minimal bootstrap on <date>; run /jira-planner setup --refresh for full discovery"]`.
5. Echo:
   - **Path B:** "Setup complete. Discovered N custom fields, M option IDs across K projects. Saved to `config.local.yaml`. Run any Jira op to verify."
   - **Path C:** "Minimal config saved. Resuming the original request now. Run `/jira-planner setup --refresh` later for full discovery."
6. **Path C only:** immediately resume `process.md` step 0 with the freshly-written config — do not return control to the user with "done"; they expect their ticket to land.

## `--refresh` mode

`/jira-planner setup --refresh` re-runs steps 1, 3a, 3b, 3c, 5 only. Keeps user-supplied preferences (body language, research repos, API docs) and the entire `user:` section unchanged. Diffs the new metadata against existing config, asks for confirmation, then writes.

## What setup does NOT do

- Does not commit anything to git.
- Does not modify any Jira ticket — discovery is read-only.
- Does not store credentials. `acli` and MCP each manage their own auth.
- Does not assume project structure beyond what createmeta + JQL return.

## When metadata changes after setup

The skill self-updates `config.local.yaml` during normal use whenever:
- A `getJiraIssueTypeMetaWithFields` call returns an option ID that wasn't cached → add it.
- A create call fails with `Field 'customfield_XXXXX' cannot be set` → record under the relevant `epicGotchas` / custom field.
- The user mentions a new automation rule → add to `automation`.

Always show the diff and get explicit confirmation before writing.

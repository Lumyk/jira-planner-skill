# Jira Planner — New-Task Process (steps 0-13)

Loaded by `SKILL.md` on new-task intent. All tenant IDs (cloudId, customfield IDs, option IDs, project keys) come from `config.local.yaml`.

**MANDATORY:** TaskCreate for EACH step.

## 0. Transport detection + config load

- Read `config.local.yaml`. If missing → load `setup.md`, do not proceed.
- Parse `user.defaults` and `user.notes` (see SKILL.md "User preferences and memory"). Keep both in working context for the whole flow.
- Run `acli jira auth status 2>&1`. If exit 0 and output contains `✓ Authenticated` AND the authed site matches `config.site`, set `ACLI_AVAILABLE=true`; otherwise stick to MCP-only.
- Default transport for creates and discoveries: MCP. Optimize with `acli` only for the ops marked `✓` for acli in `transport.md` Tool Preference Matrix.

## 1. Parse & announce

Pick the type per `transport.md` "Type Indicators → How to choose the type — user-visibility rule". Then announce in `config.bodyLanguage`: "🔴 It's a bug" / "🟢 It's a feature" / "🔵 It's a tech-debt task" + first clarifying question in the same message. Existing tickets mentioned as context → read via `acli jira workitem view KEY --json` if `ACLI_AVAILABLE`, otherwise `mcp__claude_ai_Atlassian__getJiraIssue`.

**Type-pick guard:** if the work has zero user-visible outcome (refactor, dependency bump, internal cleanup, test coverage, build tooling), it is **Tech Debt**, not Feature — even when the work touches new code paths or adds new internal capabilities. Use the heuristic in transport.md ("would a customer care?") before announcing.

**User insistence does NOT override the taxonomy.** If the user explicitly asks for a different type ("file it as Feature, manager wants it", "we did it as Story last sprint", "this is too important to be Tech Debt"), the announced type is still the rule-derived one. Surface the conflict openly and offer two options: (a) keep the rule-derived type, or (b) add a user-visible deliverable to the ticket scope to legitimately promote it (e.g. ship a UX-perceptible perf improvement instead of a sub-perceptible one). Never silently relabel to placate a stakeholder — that is fabrication.

Detect target project key from user input. If the key prefix is not in `config.projects`, ask the user which project to file under (offer the keys from config).

## 2. Clarify — mechanical only

Dynamic questions based on what's missing, not a fixed list. Use `AskUserQuestion` for choices (target project, custom field values, reporter). 2-4 questions max. Treat the user's equivalent of "skip" in `config.bodyLanguage` as a skip token.

**Scope of this step: mechanical fields only** — target project, platform, required custom fields, reporter. Content questions (actor, acceptance criteria, edge cases, scope boundaries, success metric) do NOT belong here — they come at step 5a, AFTER research, so the codebase answers what it can first. Asking content questions before research wastes the user's answers on things the code already knows.

**Scan `user.notes[]`** for entries whose subject overlaps with the current request (target project, issue type, custom field, body keyword). If any matches, surface each once with a one-line paraphrase ("Note from your config says: 'X'. Apply?"), and respect the answer for the rest of the session. Don't ask the same note twice.

For each `customField` in `config.projects.<TARGET>.customFields` where `required: true`, ensure you have a value or an explicit "skip / ask user via AskUserQuestion" decision.

## 3. Research checkboxes

Always present via `AskUserQuestion` `multiSelect: true`. Options derived from `config.researchRepos` + `config.apiDocs` (one option per `{ app, platform }` repo entry, plus one per `apiDocs.rest` and `apiDocs.graphql` entry). If both lists are empty, skip step 3 entirely.

Skip if user selects nothing.

## 4. Dispatch subagents

Per `transport.md` "Subagent Dispatch" (repos, worktrees, dispatch rules). Each agent writes to its own file under `docs/jira-planner/YYYY-MM-DD-<topic>/`.

**Research contract — verify, don't prescribe.** Research answers questions about the task; it does not answer the task. Four legitimate outputs:

1. **Requirement verification** (MANDATORY when the request references existing UI or behavior): check every referenced thing against the code. A requirement about something that does not exist gets removed from the draft and surfaced to the user — never written into the ticket unverified.
2. **Edge-case discovery:** states that change the required behavior (permissions, empty data, mode switches) — become step-5a candidates for the user to confirm.
3. **Side-effect discovery:** the likely fix area also affects behavior nobody asked about → becomes an `Intended behavior change` candidate the user decides on at step 5a. Never pick an approach silently.
4. **Repro-condition discovery:** which modes/states make a defect visible → becomes the repro step that prevents a false "not reproducible" close.

**Language contract for research findings** (applies to the `Technical context` body section AND the step-13 comment):

- Fixed lead-in, stated verbatim: this is analysis to help the search, not a requirement; the implementation approach is the developer's decision.
- **No imperatives.** "The ordering logic appears to live in the plot-rendering path" — acceptable. "Change the layer insertion to go below X" — forbidden.
- At most **one suggestion**, explicitly framed as one possible direction, never as the expected one.
- Acceptance criteria may never reference anything from research findings.
- Body gets behavior-level findings only (product language: screens, modes, states). File paths, line numbers, symbol names go ONLY to the step-13 comment.

## 5. Research brief

Present summary, discuss naturally. One pass — don't loop.

## 5a. Elicitation gate — ask what only the user knows

The target template's mandatory sections form a gap map. Fill it in this order: input → research → user. Never ask the user something the codebase already answered.

- **Budget:** one `AskUserQuestion` round, at most 4 questions. A question survives only if some possible answer would change the ticket body — if every answer leads to the same text, drop it.
- **Propose, don't interrogate:** for AC, edge cases, and scope, draft candidates from the requirement plus research findings and ask the user to confirm or correct. Open-ended questions are reserved for what cannot be drafted: the actor, the success metric, business priority.
- **Never fabricate to fill a slot:** a missing actor, recipient, or reason is a question, not a blank for plausible guesses.

Canonical question set, per gap:

| Gap detected | Question shape |
|---|---|
| Request contains a solution, need is ambiguous | "The request asks for *\<solution\>*; the underlying need appears to be *\<restated need\>*. Correct?" |
| Research found a side effect | "The fix will also change *\<Y\>*, which nobody asked for — accept as intended change / avoid / separate ticket?" |
| Research found behavior-changing states | "These states may change the required behavior: *\<list\>*. Which must the ticket cover?" |
| Adjacent work could be absorbed | "Does this include *\<adjacent X\>*? (goes to Out of scope if no)" |
| Feature: no actor | "Who is this for — which role performs this?" |
| Feature: no success metric | "What observable number or behavior will tell us this worked?" |
| Bug: environment/reproducibility absent and not researchable | Direct ask, one line |

**Stop condition:** every mandatory section is filled or explicitly marked unknown-and-accepted by the user. Then draft.

## 6. Build task

Use the body skeletons in `body-templates.md`.

**AC gate (warning):** a Bug or Feature draft without acceptance criteria does not proceed silently. Surface the omission with its concrete consequence — "no AC means QA tests its own interpretation of this ticket" — and continue only after the user explicitly confirms. Spike and Tech Debt are exempt (Spike's deliverable is its completion criterion; Tech Debt uses `Verification`).

Use cached IDs from `config.local.yaml` directly — **do NOT re-discover via `getJiraIssueTypeMetaWithFields`** unless a create call fails with `Field 'customfield_XXXXX' cannot be set` (then re-pull meta, write the missing/changed IDs back into `config.local.yaml` per SKILL.md "Self-updating config").

Infer fields:
- Each custom field listed in `config.projects.<TARGET>.customFields`: derive value from user input or research; if not known and `required: true`, ask. Use **option IDs** from `config.projects.<TARGET>.customFields.<NAME>.options`, never value strings.

  **Worked example.** Given this fragment of `config.local.yaml`:
  ```yaml
  customFields:
    ExampleField:
      id: customfield_10100
      type: multi-select
      options:
        OptionA: "10200"
  ```
  The user picked ExampleField=OptionA. The create payload sends:
  ```json
  "customfield_10100": [ { "id": "10200" } ]
  ```
  Not `{"value": "OptionA"}`. Not `"OptionA"`. Always `{"id": "<options[value]>"}`. Single-select fields drop the array wrapper: `"customfield_X": { "id": "..." }`.
- Priority: if the user supplied one, use that. Otherwise fall back to `user.defaults.priority` if non-null; otherwise use the standard rule (Highest=blocks, High=serious, Medium=default). Use IDs only if instance rejects names.
- Assignee: if the user supplied one, use that. Otherwise fall back to `user.defaults.assignee` if non-null. If both are null, do not set `assignee` — let Jira default apply.
- Reporter: `config.defaultReporter` (`current` = authed user) unless the user specified one.
- Title format: `[Module]: [What needs to be done]`. If `config.projects.<TARGET>.automation.summaryPrefixFromField` is set, do NOT prepend that prefix yourself — automation does it. Submitting `[X] foo` with that field set produces `[X] [X] foo`.
- Labels: if `config.projects.<TARGET>.automation.autoLabelsFromFields` is non-empty, do NOT set `labels` on create — automation populates them.
- Multi-value fields listed in `config.projects.<TARGET>.automation.multiValueSplitsIssue`: submit ONE value per create unless the user explicitly wants the split (Jira will create N tickets).
- If `config.cache.notes` is non-empty, surface any note whose subject overlaps with the fields you're about to send — e.g. note says "`<FieldName>=<OptionValue>` option ID not yet verified" and you're submitting that value → warn the user before the create, suggest `--refresh` first.
- Re-scan `user.notes[]` here too — body-modifying notes ("append X to body", "prepend Y") and action-implying notes ("@-mention", "add label") often only become relevant after the body is drafted. Apply per the rules in SKILL.md "How to apply a note".

## 7. Present draft — submitted vs final

Show two distinct things side by side so there is no ambiguity:

- **Submitted summary** (what goes in the API payload, no automation prefix): e.g. `MyModule: Dismiss keyboard on outside tap`.
- **Final summary** (what the user will see in Jira after automation): e.g. `[X] MyModule: Dismiss keyboard on outside tap` (where `[X]` is the automation prefix from `config.projects.<TARGET>.automation.summaryPrefixFromField`).

Also show type, all custom field values (resolved both to value name and option ID), priority, description, links. Ask the user to confirm in `config.bodyLanguage` (translate "Looks right?" to that language). Iterate until approved.

The submitted summary is what the payload contains; the final summary is what the user sees. Never put the automation prefix into the payload itself.

## 8. Estimate — HARD GATE

**Deliver (step 11) is forbidden until the estimate is resolved.** "Resolved" means exactly one of:
- a value that goes into `timetracking.originalEstimate`, or
- the user explicitly chose "skip estimate" for THIS ticket (or said so in the request).

Silence is not a skip. Auto mode does not skip this step. Creating an analog / sibling ticket does not skip this step.

Resolution order:
1. User supplied an estimate (in the request or during clarification) → use it **verbatim**, no `AskUserQuestion`.
2. The ticket is a platform / app analog of an existing ticket (same summary on another platform, "make the same for X") → read the source ticket's `timetracking.originalEstimate` and propose it as the default in the `AskUserQuestion` below.
3. Otherwise → do a realistic ×2 breakdown and ask via `AskUserQuestion`: Keep / Adjust / Skip estimate (in conversation language). One question may cover several tickets created in the same turn.

Document which case you're in so the user can see whether you respected their input or estimated yourself.

`timetracking.originalEstimate` accepts `30m` / `2h` / `1d` / `1w`. Put it in the create payload (step 11), not in a follow-up edit.

## 9. Security check

Scan description and research output for secrets:
- NO API keys, tokens, passwords, credentials.
- NO internal URLs with auth params.
- NO hardcoded secrets from research code.
- Research zip OK (attached separately).

If found → strip from description, reference generically.

## 10. Self-review

Before deliver — mechanical checks:
- Body template from `body-templates.md`? Fields complete? Links only from input?
- No "Description:" prefix?
- **Estimate resolved (step 8)?** Either `timetracking` is in the payload, or the user explicitly said skip for this ticket. Neither → STOP, go back to step 8. This is the check most often skipped in auto mode.
- Title does NOT contain the automation prefix if `summaryPrefixFromField` is set?
- Labels NOT manually set if `autoLabelsFromFields` is non-empty?
- Every custom field marked `required: true` in config present in payload?
- Option IDs used (not value strings) for every select field?
- Security check passed? Research zip ready (if applicable)?

Content checks:
- Description free of file paths, line numbers, and symbol names? (They belong in the step-13 comment.)
- AC present and phrased as observable behavior, not code? (Bug/Feature; if absent — was the step-6 warning confirmed?)
- If the fix or feature changes behavior nobody requested — is that declared under `Intended behavior change`?
- No Definition of Done, no attachments section, no process meta-commentary, no invented facts filling template slots?
- Section labels match the canonical set in `body-templates.md` — no invented vocabulary?

Fail → fix before deliver.

## 11. Deliver — preferred path: MCP one-shot

`mcp__claude_ai_Atlassian__createJiraIssue` with `additional_fields` carrying priority + every `customfield_*` from `config.projects.<TARGET>.customFields` you chose + `timetracking: {"originalEstimate": "<value>"}` (REQUIRED unless the user explicitly skipped in step 8) + `parent` (if epic). Use option IDs from `config.local.yaml`, not value strings. Use `contentFormat: "markdown"` so you submit markdown directly without authoring ADF. Then `createIssueLink` for each link (or `acli workitem link create` if `ACLI_AVAILABLE`).

**Fallback path (acli):** only if MCP is unavailable. Write JSON to `/tmp/task.json` referencing `config.local.yaml` IDs, then `acli jira workitem create --from-json /tmp/task.json`. For ADF description, use a separate `--description-file` or include the ADF doc inline in the JSON.

Research attachment — MCP-only (`mcp__jira__jira_update_issue` with `attachments`). `acli` cannot upload.

## 12. Verify — mandatory

Post-create read of every field you submitted. Custom fields, timetracking, and parent are notorious for silently failing. Use one of:

- **MCP (default):** `getJiraIssue` with explicit `fields: ["summary","priority","timetracking","labels","issuelinks","status","parent"]` plus every `customfield_*` from `config.projects.<TARGET>.customFields`, and `expand: "names"`.
- **acli (optimization):** `acli workitem view <NEW-KEY> --fields "*all" --json` and parse.

Confirm:
- `summary` starts with the automation prefix IF `summaryPrefixFromField` was applicable and the source field is populated.
- `priority.name` matches submitted.
- Every `customfield_*` you submitted is set with the matching option ID.
- `timetracking.originalEstimateSeconds` non-zero (or matches expected duration). Absent while an estimate was resolved in step 8 → silent-drop → patch via `editJiraIssue` and report.
- `labels` contains the automation-populated values if `autoLabelsFromFields` was set.
- Every link is present in `issuelinks`.
- `parent.key` set if you submitted an epic/parent.

**On mismatch — classify before acting.** Follow `transport.md` → "Mismatch handling — automation-aware":

- If the mismatch is explained by an entry under `config.projects.<TARGET>.automation` (doubled prefix from `summaryPrefixFromField`, extra labels from `autoLabelsFromFields`, ticket split from `multiValueSplitsIssue`) → **do NOT auto-patch.** `editJiraIssue` re-fires automation. Report the observed mutation to the user as expected behavior; leave the ticket as-is.
- Otherwise (silent-drop) → patch via `editJiraIssue` with the same field shape and report the patched fields explicitly. Never silently fix and claim success.

## 13. Technical-context comment — code-level findings

Fires ONLY when step-4 research produced code-level findings (file paths, symbols, related past tickets). No findings → no comment; never post an empty ceremonial one.

After step 12 verification, post a comment on the new ticket containing the code-level tier of the research: where the relevant logic lives, existing patterns in the codebase, related tickets. The comment obeys the step-4 language contract — non-binding lead-in verbatim, no imperatives, at most one clearly-optional suggestion. The developer decides; the comment only shortens their search.

Format per `transport.md` "Comment Formatting". If the tenant requires ADF (check `user.notes[]`), build the ADF document and validate node types before posting.

---

## API section in body — when to add

If step-4 research revealed a relevant API (REST or GraphQL endpoint), add the `🔌 API` section to the body per `body-templates.md`. URLs of API docs come from `config.apiDocs`. Use REAL endpoints/queries found during research, not placeholders. Always show request AND response examples. Clearly state what exists vs what needs backend changes.

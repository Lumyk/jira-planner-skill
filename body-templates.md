# Jira Planner — Body Templates

Body skeletons for new tickets. Loaded by `process.md` step 6.

**English is the canonical language.** The reference labels below are in English. At runtime, **translate every `{{LANG.<key>}}` placeholder** into the language declared in `config.bodyLanguage` (any ISO 639-1 code: `en`, `uk`, `de`, `es`, `pl`, `ja`, etc.). You — the model — perform the translation; the skill does NOT ship per-language string tables.

**Translation rules:**

- Keep emoji prefixes (🗨️ 📋 🐛 …) verbatim.
- Preserve trailing punctuation (`:` stays `:`).
- **Translate everything human-readable inside `{ ... }` braces**, including:
  - Enum values: `{Always / Sometimes / Once / Unknown}` → `{Immer / Manchmal / Einmalig / Unbekannt}`.
  - Wrapper words: `{one of: …}` → `{eine von: …}` (German example shown; same applies to any target language).
  - Inline hint strings: `{if known}` → `{falls bekannt}`, `{verbatim quote from user}` → `{wörtliches Zitat vom Nutzer}`.
- Use the most common professional register; not formal-stiff, not colloquial.
- If `config.bodyLanguage == "en"` — emit verbatim, no translation step.
- Field NAMES (the JSON keys in `customfield_*`) stay untranslated — only the human-readable LABELS in the body get translated.

**Terminology rules:**

- Labels are standard product/project-management vocabulary. Never invent synonyms for them — a reader who has worked in any product team must recognize every section without explanation.
- **Gherkin keywords (`Given` / `When` / `Then`) stay in English regardless of body language.** Established practice; translating them breaks recognition.
- Terms whose translation is not established render as translation + English term in parentheses.
- Severity vs priority: severity is impact on the user, priority is order of work. When choosing priority, ask about impact — never "how important is this".

**Rule — omit unknown:** fill in ONLY what is actually known from the user's input or research. If something is unknown — omit that line entirely. NEVER invent or assume answers — a missing actor, recipient, or reason is a question for the user (process step 5a), not a blank to fill with plausible guesses. Better to have 2 filled lines than 6 guessed ones.

**Rule — omit redundant:** never include sections that carry no information:

- **No Definition of Done.** It is team-wide and identical across tickets; per-ticket copies teach readers to skip that region of the body.
- **No attachments/screenshots section.** Attachments are visible in the Jira UI; a body line pointing at them is noise.
- **No process meta-commentary** (e.g. a paragraph explaining that the client proposed a solution and that it is not a requirement — the verbatim quote already shows the client's phrasing).
- **Merge overlapping acceptance criteria.** Two criteria that a single test run would confirm together are one criterion.

**Rule — AC are not test cases:** acceptance criteria are authored by the ticket author and describe observable outcomes in product language. Test cases are derived from AC by QA and do not belong in the ticket. AC written in code terms ("layer inserted below X") cannot be manually tested — rewrite them as what a person sees.

**Rule — edge case bounding:** an edge case qualifies only if it **changes the required behavior** ("location permission not granted → the rest of the screen still renders"). Test-data variations ("many items on screen") belong to QA, not the ticket.

**Rule — out-of-scope bounding:** list only what someone would plausibly have attempted or asked about. Listing things nobody would have done trains readers to skip the section.

## Canonical labels (English reference)

```yaml
bug:
  original_request: "🗨️ Original request:"
  expected: "📋 Expected behavior:"
  actual: "🐛 Actual behavior:"
  steps: "🔁 Steps to reproduce:"
  environment: "📱 Environment:"
  env_app_version: "App version:"
  env_os: "Platform & OS version:"
  env_device: "Device:"
  env_email: "User email:"
  reproducibility: "⚡ Reproducibility:"
  repro_values: "Always / Sometimes / Once / Unknown"
feature:
  user_story: "🎯 User story:"
  original_request: "🗨️ Original request:"
  context: "🤔 Context:"
  success_metric: "📊 Success metric:"
spec:
  acceptance_criteria: "✅ Acceptance criteria:"
  edge_cases: "⚠️ Edge cases:"
  intended_change: "🔀 Intended behavior change:"
  out_of_scope: "🚫 Out of scope:"
  technical_context: "🧭 Technical context (non-binding):"
task:
  original_request: "🗨️ Original request:"
  what: "🔧 What needs to be done?"
  risk: "⚠️ Risk if not done:"
  scope: "📐 Scope of changes:"
  scope_values: "One module / Several modules / Whole project"
  verification: "✅ Verification:"
spike:
  original_request: "🗨️ Original request:"
  open_questions: "❓ What needs to be clarified?"
  deliverable: "📝 Expected outcome:"
common:
  extra_heading: "📎 Additional info:"
  extra_design: "Design:"
  extra_related: "Related tickets:"
  extra_blocked_by: "Blocked by:"
  extra_contact: "Contact:"
  api_rest: "🔌 API:"
  api_graphql: "🔌 API (GraphQL):"
  api_endpoint: "Endpoint:"
  api_docs: "Docs:"
  api_request_example: "Request example:"
  api_response_example: "Response example:"
  api_status: "Status:"
```

> **Override translation per-team:** if you want a fixed phrasing different from what the model picks (e.g. internal jargon, formal/informal register), add it to `user.notes[]` in `config.local.yaml` — e.g. `"For <lang>: prefer '<your-term>' over standard translation of 'Actual behavior'"`. The skill reads notes at step 2 and applies them during translation.

## Bug template

The Environment block below is client-app shaped (app version / OS / device). For backend, infra, or CLI bugs those fields are usually N/A — **omit the whole block** rather than leave empty lines, per the "omit unknown" rule. For backend bugs prefer a short "Service / runtime / region" note instead, inline under `{{LANG.bug.environment}}`.

```
{{LANG.bug.original_request}}
{verbatim quote from user or client}

{{LANG.bug.expected}}
{observable behavior that should happen — product language, no code terms}

{{LANG.bug.actual}}
{what actually happens}

{{LANG.bug.steps}}
1. ...
2. ...
{MUST include the state/mode/data that makes the defect visible — the step whose absence
gets the ticket closed as "not reproducible"}

{{LANG.spec.acceptance_criteria}}
1. **{criterion title}**
   **Given** {precondition} **When** {action} **Then** {observable outcome}
2. ...
{Gherkin or a flat checklist; observable outcomes only — see "AC are not test cases"}

{{LANG.spec.edge_cases}}
- {only states that change the required behavior — see bounding rule; omit section if none}

{{LANG.spec.intended_change}}
{ONLY when the fix alters behavior nobody asked about: state the change so a reviewer can
approve or reject it before implementation. Omit the section entirely otherwise.}

{{LANG.spec.out_of_scope}}
- {only plausible adjacent work — see bounding rule; omit section if none}

{{LANG.bug.environment}}
{{LANG.bug.env_app_version}} {if known}
{{LANG.bug.env_os}} {if known}
{{LANG.bug.env_device}} {if known}
{{LANG.bug.env_email}} {if provided}

{{LANG.bug.reproducibility}} {one of: {{LANG.bug.repro_values}}}

{{LANG.spec.technical_context}}
{behavior-level research findings ONLY, in product language: which screens, modes, states
are involved. NO file paths, NO line numbers, NO symbol names — code-level pointers go to
the post-create comment (process step 13). Obeys the language contract in process.md step 4:
non-binding lead-in, no imperatives, at most one clearly-optional suggestion. Omit if
research produced nothing behavior-level.}
```

## Feature request (Story) template

```
{{LANG.feature.user_story}}
{As a <role>, I want <goal>, so that <benefit>. The role comes from input or elicitation
(process step 5a) — NEVER invented. No role established → this line is a blocking question,
not a guess.}

{{LANG.feature.original_request}}
{verbatim quote}

{{LANG.feature.context}}
{~2 sentences: why now, how it will be used. Not a dump of everything known.}

{{LANG.feature.success_metric}}
{the observable number or behavior that tells us afterwards this worked — not an aspiration.
"Support tickets about X drop", "the export file opens in Excel with correct areas", not
"better UX".}

{{LANG.spec.acceptance_criteria}}
1. **{criterion title}**
   **Given** {precondition} **When** {action} **Then** {observable outcome}

{{LANG.spec.edge_cases}}
- {only behavior-changing states; omit if none}

{{LANG.spec.intended_change}}
{ONLY when the feature alters existing behavior beyond the request; omit otherwise}

{{LANG.spec.out_of_scope}}
- {plausible adjacent work explicitly excluded — e.g. the other platform, related screens}
```

Design requests (current difficulties, client's workaround, references, platform specifics) are NOT part of a development ticket — they belong to a design sub-task or the design-request flow. Do not add a designer section here.

## Technical debt (Task) template

Tech debt has no user-visible behavior by definition, so Given/When/Then is artificial here. `Verification` replaces acceptance criteria: what proves nothing regressed.

```
{{LANG.task.original_request}}
{who initiated and why}

{{LANG.task.what}}
{specific technical changes}

{{LANG.task.risk}}
{degradation, inability to update, complexity growth}

{{LANG.task.scope}} {one of: {{LANG.task.scope_values}}}

{{LANG.task.verification}}
{what proves nothing regressed: which tests, which scenarios, which measurements}

{{LANG.spec.out_of_scope}}
- {tech debt is where scope creep is most common — bound it; omit if genuinely unbounded}
```

## Spike (Task) template

A Spike is a time-boxed research ticket whose deliverable is an answer, document, prototype, or decision — not code. Acceptance criteria are deliberately absent: the deliverable IS the completion criterion.

```
{{LANG.spike.original_request}}
{verbatim quote}

{{LANG.spike.open_questions}}
{open questions}

{{LANG.spike.deliverable}}
{deliverable: answer, document, prototype, decision}
```

## For ALL types — add if relevant

```
{{LANG.common.extra_heading}}
- {{LANG.common.extra_design}} {Figma link, which platforms have design}
- {{LANG.common.extra_related}} {TASK-XXX links}
- {{LANG.common.extra_blocked_by}} {dependencies}
- {{LANG.common.extra_contact}} {person who can provide more context}
```

## API section (add if API research was done)

An endpoint contract is a requirement, not an implementation choice — it legitimately belongs in the body.

REST:
```
{{LANG.common.api_rest}}
{{LANG.common.api_endpoint}} GET /api/v3/{resource}
{{LANG.common.api_docs}} <url from config.apiDocs.rest>

{{LANG.common.api_request_example}}
GET /api/v3/items?owner_id=123&include=details

{{LANG.common.api_response_example}}
{
  "data": [ { "id": 456, "name": "Item A", ... } ],
  "meta": { "total": 1 }
}

{{LANG.common.api_status}} {endpoint exists / needs new / needs changes — describe}
```

GraphQL:
```
{{LANG.common.api_graphql}}
{{LANG.common.api_endpoint}} <url from config.apiDocs.graphql>

{{LANG.common.api_request_example}}
query {
  orders(userId: 123) {
    id
    status
    item { name }
  }
}

{{LANG.common.api_response_example}}
{
  "data": {
    "orders": [ { "id": "1", "status": "active", "item": { "name": "Item A" } } ]
  }
}

{{LANG.common.api_status}} {query/mutation exists / needs new / needs changes — describe}
```

**Rules for API section:**
- Use REAL endpoints/queries found during research, not placeholders.
- Always show request AND response examples.
- Clearly state what exists vs what needs backend changes.
- If endpoint/query doesn't exist yet — state that explicitly and describe what's needed.

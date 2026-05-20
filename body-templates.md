# Jira Planner — Body Templates

Body skeletons for new tickets. Loaded by `process.md` step 6.

**English is the canonical language.** The reference labels below are in English. At runtime, **translate every `{{LANG.<key>}}` placeholder** into the language declared in `config.bodyLanguage` (any ISO 639-1 code: `en`, `uk`, `de`, `es`, `pl`, `ja`, etc.). You — the model — perform the translation; the skill does NOT ship per-language string tables.

**Translation rules:**

- Keep emoji prefixes (🗨️ 📋 🐛 …) verbatim.
- Preserve trailing punctuation (`:` stays `:`).
- **Translate everything human-readable inside `{ ... }` braces**, including:
  - Enum values: `{Always / Sometimes / Once / Unknown}` → `{Immer / Manchmal / Einmalig / Unbekannt}`.
  - Wrapper words: `{one of: …}` → `{eine von: …}` (German example shown; same applies to any target language).
  - Inline hint strings: `{if known}` → `{falls bekannt}`, `{if available}` → `{falls vorhanden}`, `{verbatim quote from user}` → `{wörtliches Zitat vom Nutzer}`, `{what should happen}` → `{was sollte passieren}`.
- Use the most common professional register; not formal-stiff, not colloquial.
- If `config.bodyLanguage == "en"` — emit verbatim, no translation step.
- Field NAMES (the JSON keys in `customfield_*`) stay untranslated — only the human-readable LABELS in the body get translated.

**Rule:** fill in ONLY what is actually known from the user's input or research. If something is unknown — omit that line entirely. NEVER invent or assume answers. Better to have 2 filled lines than 6 guessed ones.

## Canonical labels (English reference)

```yaml
bug:
  original_request: "🗨️ Original request:"
  expected: "📋 Expected behavior:"
  actual: "🐛 Actual behavior:"
  steps: "🔁 Steps to reproduce:"
  screenshots: "📎 Screenshots or video:"
  environment: "📱 Environment:"
  env_app_version: "App version:"
  env_os: "Platform & OS version:"
  env_device: "Device:"
  env_email: "User email:"
  frequency: "⚡ Frequency:"
  freq_values: "Always / Sometimes / Once / Unknown"
  prior_analysis: "🔍 Prior analysis (if research was done):"
feature:
  client_phrasing: "🗨️ How did the client phrase it?"
  what: "🎯 What needs to be done?"
  context: "🤔 Context / why is this needed?"
  current_state: "🚧 Current state:"
  impact: "📊 Expected impact:"
  extras: "📌 Additional details:"
  designer: "🎨 Information for designer:"
  designer_difficulties: "Current difficulties:"
  designer_workaround: "How the client works around it now:"
  designer_examples: "Examples or references:"
  designer_platform: "Platform specifics:"
task:
  original_request: "🗨️ Original request:"
  what: "🔧 What needs to be done?"
  risk: "⚠️ Risk if not done:"
  scope: "📐 Scope of changes:"
  scope_values: "One module / Several modules / Whole project"
other:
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
{what should happen}

{{LANG.bug.actual}}
{what actually happens}

{{LANG.bug.steps}}
1. ...
2. ...

{{LANG.bug.screenshots}}
{if available}

{{LANG.bug.environment}}
{{LANG.bug.env_app_version}} {if known}
{{LANG.bug.env_os}} {if known}
{{LANG.bug.env_device}} {if known}
{{LANG.bug.env_email}} {if provided}

{{LANG.bug.frequency}} {one of: {{LANG.bug.freq_values}}}

{{LANG.bug.prior_analysis}}
{root cause, relevant code path, suggested fix direction}
```

## Feature request (Story) template

```
{{LANG.feature.client_phrasing}}
{verbatim quote}

{{LANG.feature.what}}
{concrete description}

{{LANG.feature.context}}
{why this matters, how it'll be used}

{{LANG.feature.current_state}}
{how it works now, what's missing}

{{LANG.feature.impact}}
{what improves: time savings, better UX, analytics, etc.}

{{LANG.feature.extras}}
{references, related tasks, designs}

{{LANG.feature.designer}}
- {{LANG.feature.designer_difficulties}} {if known}
- {{LANG.feature.designer_workaround}} {if known}
- {{LANG.feature.designer_examples}} {if known}
- {{LANG.feature.designer_platform}} {if known}
```

## Technical debt (Task) template

```
{{LANG.task.original_request}}
{who initiated and why}

{{LANG.task.what}}
{specific technical changes}

{{LANG.task.risk}}
{degradation, inability to update, complexity growth}

{{LANG.task.scope}} {one of: {{LANG.task.scope_values}}}
```

## Other / Unknown (Task) template

```
{{LANG.other.original_request}}
{verbatim quote}

{{LANG.other.open_questions}}
{open questions}

{{LANG.other.deliverable}}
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

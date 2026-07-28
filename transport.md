# Jira Planner — Transport Reference

MCP vs `acli` selection, gotchas, ADF, link semantics, post-create verify pattern. Read on demand by `SKILL.md`.

All tenant-specific IDs (cloudId, customfield IDs, option IDs, project keys) come from `config.local.yaml` — never hardcode them in skill files.

## Transport selection

**Default: MCP** (`mcp__claude_ai_Atlassian__*` if connected, else `mcp__jira__*`).
**Opportunistic optimization: `acli`** for ops where acli is allowlisted and faster.

### Why MCP-default

MCP `createJiraIssue` / `editJiraIssue` accept `additional_fields` with priority + custom fields + timetracking in **one call**. `acli workitem create` does not expose those as flags — you have to write a `--from-json` file. For any write that touches custom fields, MCP is strictly fewer steps.

MCP `getJiraIssue` returns all custom fields expanded by default. `acli view` returns them only with `--fields "*all"`.

### Why acli is still useful

`acli` is typically allowlisted — read ops don't trigger an approval prompt. For high-frequency reads inside a session (view, search, list), acli saves prompts. MCP read tools each cost an approval (unless allowlisted).

### Detection — run once per session

```bash
acli jira auth status 2>&1
```

- Exit 0 + output contains `✓ Authenticated` → `ACLI_AVAILABLE=true`, cache for the session.
- Anything else (missing binary, unauthenticated, wrong site) → `ACLI_AVAILABLE=false`, MCP-only.

After `ACLI_AVAILABLE=true`, verify that the authed site matches `config.site`. Mismatch → treat as `false`.

Re-check only if a later call surprises you.

## Tool Preference Matrix

`✓` = use this transport. `△` = capable but suboptimal. `✗` = cannot do this op.

| Operation | MCP (default) | `acli` (optimize) | Pick |
|-----------|--------------|--------------------|------|
| View issue (no custom fields needed) | `getJiraIssue` ✓ | `acli workitem view KEY --json` ✓ | `acli` if available |
| View issue **with custom fields** | `getJiraIssue` (fields auto-expanded) ✓ | `acli workitem view KEY --fields "*all" --json` ✓ | either |
| Search issues by JQL | `searchJiraIssuesUsingJql` ✓ | `acli workitem search --jql "..." --json` ✓ (returns **top-level array**, not `{issues:[…]}`) | `acli` if available |
| Create issue (with custom fields) | `createJiraIssue` + `additional_fields` ✓ one-shot | `acli workitem create --from-json file.json` △ (needs JSON file, no native flags for priority/custom fields/timetracking) | **MCP** |
| Edit issue fields | `editJiraIssue` ✓ | `acli workitem edit --key KEY --from-json file.json` ✓ | MCP (one-shot), acli OK |
| Transition status | `transitionJiraIssue` ✓ | `acli workitem transition --key KEY --status "Done"` ✓ | `acli` if available |
| List available transitions | `getTransitionsForJiraIssue` ✓ | ✗ (acli can transition but not list) | **MCP only** |
| List link types | `getIssueLinkTypes` ✓ | `acli workitem link type` ✓ | either |
| Create issue link | `createIssueLink` ✓ | `acli workitem link create --out KEY --in KEY --type Relates` ✓ | `acli` if available |
| List watchers | (part of `getJiraIssue`) | `acli workitem watcher list --key KEY` ✓ | `acli` if available |
| List comments | (part of `getJiraIssue`) | `acli workitem comment list --key KEY --json` ✓ | `acli` if available |
| Create comment (plain text) | `addCommentToJiraIssue` ✓ | `acli workitem comment create --key KEY --body "text"` ✓ | `acli` if available |
| Create comment (formatted / ADF) | `addCommentToJiraIssue` (markdown via `contentFormat: markdown`) ✓ | `acli workitem comment create --key KEY --body-adf body.json` ✓ | either — MCP wins if you already have markdown |
| Edit comment | `mcp__jira__jira_edit_comment` ✓ (NOT available in `mcp__claude_ai_Atlassian__*` namespace) | `acli workitem comment update --key KEY --id ID --body-adf body.json` ✓ | acli if available |
| Discover custom field IDs / option IDs | `getJiraIssueTypeMetaWithFields` ✓ | ✗ (acli has no field listing) | **MCP only** |
| List custom field options for an existing field | (part of meta call above) | ✗ | **MCP only** |
| List attachments | (part of `getJiraIssue`) | `acli workitem attachment list --key KEY --json` ✓ | `acli` if available |
| Download attachment | `mcp__jira__jira_download_attachments` ✓ | ✗ | **MCP only** |
| **Upload attachment** | `mcp__jira__jira_update_issue` with `attachments` ✓ | ✗ (acli has only `list`/`delete`) | **MCP only** |
| Get user profile / lookup account ID | `atlassianUserInfo` / `lookupJiraAccountId` ✓ | ✗ | **MCP only** |
| List boards / sprints / projects | partial via search | `acli jira board/sprint/project ...` ✓ | `acli` if available |
| List accessible sites / get cloudId | `getAccessibleAtlassianResources` ✓ | ✗ | **MCP only** |

All writes (both transports) require user approval — neither acli nor MCP mutating calls are on the allowlist by default.

## acli gotchas (verified)

- `acli jira workitem view` uses a **positional** key: `view KEY`, NOT `view --key KEY`. Every other `workitem` subcommand uses `--key`.
- `acli jira workitem search --json` returns a **top-level JSON array** (`[{...}]`), not `{"issues":[…]}`. Parse with `d[0]` not `d['issues'][0]`.
- `acli jira workitem search --fields` does **NOT** accept `customfield_*` IDs (errors with "fields … are not allowed"). To read custom fields, use `acli workitem view KEY --fields "*all" --json` — `view` accepts any field name including custom IDs.
- `acli jira workitem create --generate-json` outputs a **stub with placeholder values**, not a real template. Don't fill it in place — write your own JSON from `config.local.yaml`.
- `acli jira field` has only `create` / `delete` / `cancel-delete` — no `list`. Custom field IDs must come from MCP `getJiraIssueTypeMetaWithFields` (cached in `config.local.yaml`).
- `acli jira workitem attachment` has only `list` / `delete` — acli **cannot upload files**. Attachments mandate MCP.
- `acli jira workitem transition` can perform a transition by name, but cannot **list** available transitions — use MCP `getTransitionsForJiraIssue` when you don't know the exact status name.

## Post-create verification (mandatory)

Custom fields, timetracking, and parent are notorious for silently failing. After every create or significant edit, verify with one read call.

**MCP (single call, all fields expanded):**
```
mcp__claude_ai_Atlassian__getJiraIssue
  cloudId: <config.cloudId>
  issueIdOrKey: <NEW-KEY>
  fields: ["summary", "priority", "timetracking", "labels", "issuelinks", "status", "parent", <every customfield_* id from config.projects.<KEY>.customFields>]
  expand: "names"
```

**acli equivalent:**
```bash
acli jira workitem view <NEW-KEY> --fields "*all" --json > /tmp/verify.json
python3 -c "
import json
d = json.load(open('/tmp/verify.json'))
f = d['fields']
print('Summary  :', f.get('summary'))
print('Type     :', f.get('issuetype',{}).get('name'))
print('Priority :', f.get('priority',{}).get('name'))
print('Estimate :', (f.get('timetracking') or {}).get('originalEstimate'))
print('Labels   :', f.get('labels'))
print('Parent   :', (f.get('parent') or {}).get('key'))
# For each custom field in config.projects.<KEY>.customFields, print f.get('customfield_XXXXX')
"
```

Pass criteria (every line must hold):
- `summary` reflects automation prefixes if `config.projects.<KEY>.automation.summaryPrefixFromField` is set and that field is populated.
- `priority.name` matches submitted.
- Every `customfield_*` from `config.projects.<KEY>.customFields` that you submitted is set, with the matching option ID.
- `timetracking.originalEstimateSeconds` is non-zero (or matches expected duration).
- `labels` contains the automation-populated values if `config.projects.<KEY>.automation.autoLabelsFromFields` is set.
- `issuelinks` contains every link you created.
- `parent.key` is set if you submitted a parent/epic.

### Mismatch handling — automation-aware

**Classify the mismatch first, before any `editJiraIssue` call.** Automation mutations and "Jira-silently-dropped-it" mutations look the same in a verify diff but require opposite responses.

**Automation-caused mismatches — DO NOT auto-patch:**
- `summary` has the automation prefix doubled (e.g. `[X] [X] foo`) because the user-supplied summary already contained the prefix and `summaryPrefixFromField` is set for that project.
- `labels` contains extra automation-populated values listed in `autoLabelsFromFields`.
- The created ticket got cloned/split per `multiValueSplitsIssue` (multiple sibling tickets appear with the same summary).
- Any other change that aligns with a rule under `config.projects.<KEY>.automation`.

For these, calling `editJiraIssue` with "the same shape" **re-fires the automation** and either doubles the mutation again or splits another time. **Report to the user, do not patch.** Wording: "Jira automation `<rule>` produced `<observed>` — leaving as-is. Edit manually in the UI if needed."

**Silent-drop mismatches — DO patch:**
- A `customfield_*` you submitted is absent or has the wrong option ID and there is no automation rule that would alter it.
- `timetracking.originalEstimateSeconds == 0` despite a non-zero submitted estimate.
- `parent.key` is unset despite a submitted epic/parent.
- A link you created is missing from `issuelinks`.

For these, the create screen didn't expose the field — Jira dropped it. `editJiraIssue` with the same payload usually applies it post-create. **Report the patched fields to the user explicitly.**

**Decision rule:** before patching any field, check if the mismatch can be explained by a non-empty entry in `config.projects.<KEY>.automation`. If yes → leave it. If no → patch and report.

## Type Indicators (new-task flow)

| Type | Emoji | Jira Type (typical) |
|------|-------|---------------------|
| Bug | 🔴 | Bug |
| Feature | 🟢 | Story |
| Tech Debt | 🔵 | Task |

(Issue type IDs come from `config.projects.<KEY>.issueTypes`.)

### How to choose the type — user-visibility rule

The primary criterion is **what changes for the end user**, not the shape of the work.

| Type | Definition | Examples |
|---|---|---|
| **🔴 Bug** | Existing user-facing behavior is wrong, broken, or regressed. The user notices something is off. | "Login button does nothing on iOS 17", "Date is formatted as MM/DD instead of DD/MM in EU locale", "Export crashes with attachments larger than 10MB". |
| **🟢 Feature** | **User-visible** new capability or behavior change — the user can DO something they couldn't before, or sees something different. Includes UX changes, new screens, new fields, new flows. | "Add dark mode toggle", "Show estimated delivery time on order screen", "Allow filtering tasks by team". |
| **🔵 Tech Debt** | Internal change with **no user-visible behavior**. Refactor, dependency upgrade, code cleanup, test coverage, build-system tweak, internal performance work that does not change observable behavior (latency, throughput, output). The user would not notice the change. | "Migrate `OldNetworking` module to `NewNetworking`", "Replace deprecated `XYZLib` with v3", "Extract repeated boilerplate in view-model layer into shared helper", "Add unit tests for parser", "Split monolithic config file into typed sections". |

**Edge cases:**

- *Performance work that the user feels* (page loads visibly faster, app no longer freezes on big lists) → **🟢 Feature** if it's exposed as a user benefit, even if the code change is refactor-shaped. If the speedup is marginal / not perceptible → **🔵 Tech Debt**.
- *Code change that prepares the ground for a future feature* (e.g. "extract networking layer so we can add offline mode later") → **🔵 Tech Debt** unless the feature it enables ships in the same ticket.
- *Bug fix that requires a refactor* → still **🔴 Bug**; the refactor is the means, not the goal.
- *Visual polish with no functional change* (re-styling buttons, fixing alignment) — usually **🟢 Feature** (user sees it). If it's purely internal token rename with no visual diff — **🔵 Tech Debt**.
- *No specification ever existed for this behavior* — "does it violate a requirement?" reads as *no*, which pulls genuine defects toward Feature. Resist that pull: if the behavior blocks a user task and nobody designed it that way, it is **still a 🔴 Bug** — a violation of an implicit requirement (IEEE 1044 calls this a requirements defect; still a defect). Heuristic: *would the implementer be surprised?* "We didn't think of that" → Bug. "That was intentional, we now want it different" → Feature (change request). A **regression** — previously working behavior broke — is always a Bug; use that word.
- Why type discipline matters beyond taxonomy: type drives SLA and hotfix eligibility, release-note wording, defect metrics, and — where a client contract distinguishes them — who pays. Filing a defect as an improvement can mean billing a customer for our own omission.

**Heuristic question:** *"If I described this ticket to a customer in a single sentence, would they care?"* — yes = Feature/Bug, no = Tech Debt.

## Epic / Parent link

Some Jira instances reject `customfield_10014` / `epic_link` (recorded under `config.projects.<KEY>.epicGotchas`). If the gotcha lists `rejected_use_parent_instead`:

**MCP:** pass `"parent": { "key": "<EPIC-KEY>" }` inside `additional_fields` on `createJiraIssue`, or via `editJiraIssue`.

**acli:** pass `--parent <EPIC-KEY>` directly to `acli jira workitem create`, OR `acli jira workitem edit --key <NEW-KEY> --from-json '{"fields":{"parent":{"key":"<EPIC-KEY>"}}}'` after create.

## Issue Links

**MCP (default):**
```
mcp__claude_ai_Atlassian__createIssueLink
  cloudId: <config.cloudId>
  inwardIssue: <ACTOR-KEY>
  outwardIssue: <RECIPIENT-KEY>
  type: "Relates" | "Blocks" | "Duplicate" | "Cloners"
```

**acli (optimization):**
```bash
acli jira workitem link create --out <ACTOR-KEY> --in <RECIPIENT-KEY> --type Blocks
```

Direction semantics (same on both transports):
- Actor = the issue doing the verb outward ("blocks", "duplicates", "clones").
- Recipient = the issue receiving the verb inward ("is blocked by", "is duplicated by", "is cloned by").

| Name | Inward (recipient) | Outward (actor) |
|------|--------------------|-----------------|
| Relates | relates to | relates to (non-directional — order is cosmetic) |
| Blocks | is blocked by | blocks |
| Duplicate | is duplicated by | duplicates |
| Cloners | is cloned by | clones |

Reference example for "A blocks B" is stored per-project in `config.projects.<KEY>.sampleLink.blocks` — consult it when in doubt.

After creating the link, verify direction by fetching the recipient — its `issuelinks` should show the actor.

**ONLY link tickets explicitly mentioned in user's input or found during research.** Confirm via `AskUserQuestion` with `multiSelect: true`.

## Comment Formatting

**MCP path (recommended for new comments):** `addCommentToJiraIssue` accepts markdown directly via `contentFormat: "markdown"`. No ADF authoring needed.

**acli path:** `acli comment create --body "plain text"` for unformatted comments. For formatted comments, write ADF JSON to a file and pass via `--body-adf path.json`. Jira does NOT parse Markdown via `--body` — `**bold**`, ` ```code``` `, `# h1` will render as literal text.

**Minimal ADF (when forced to write it by hand):**
```json
{
  "version": 1,
  "type": "doc",
  "content": [
    {
      "type": "paragraph",
      "content": [
        { "type": "text", "text": "Root: ", "marks": [{ "type": "strong" }] },
        { "type": "text", "text": "issue in " },
        { "type": "text", "text": "MyType", "marks": [{ "type": "code" }] },
        { "type": "text", "text": "." }
      ]
    },
    {
      "type": "codeBlock",
      "attrs": { "language": "swift" },
      "content": [ { "type": "text", "text": "let x = 1" } ]
    }
  ]
}
```

Key ADF nodes:
- `paragraph` — text container; `text` nodes can carry `marks` (`strong`, `em`, `code`, `link`).
- `codeBlock` with `attrs.language` — highlighted code block.
- `hardBreak` — soft line break inside a paragraph.
- `bulletList` / `orderedList` → `listItem` → `paragraph` — lists.
- `heading` with `attrs.level` (1-6) — headings.

**Avoid:** combining `code` + `strong` marks on the same text node — some renderers reject the combination as INVALID_INPUT. Split into separate text nodes.

## Subagent Dispatch (new-task research)

**Single repo:** dispatch one Agent directly — no dispatching-parallel-agents or worktrees needed.

**Multiple repos:** use `superpowers:dispatching-parallel-agents`. Worktrees only when 2+ agents need the **same repo** simultaneously.

Repo list comes from `config.researchRepos`. Base directory comes from `config.researchBaseDir`.

Each subagent writes to its own file:
```
docs/jira-planner/YYYY-MM-DD-<topic>/
  research-<app>-<platform>.md
  research-<api>.md
  summary.md              ← assembled AFTER all agents finish
```

Individual file format: `## Findings` → `## API Usage` → `## Root Cause Analysis (Bug only)` → `## What Needs to Change`.

## Research Attachment

**MCP only — acli cannot upload files** (`acli workitem attachment` has only `list` / `delete`).

Zip and attach:
```bash
cd docs/jira-planner/YYYY-MM-DD-<topic>/ && zip -r /tmp/<topic>-research.zip .
```
Attach via `mcp__jira__jira_update_issue` with the `attachments` parameter (pass the zip path).

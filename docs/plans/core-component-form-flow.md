# Plan: Two-flow form authoring (Core Components vs EDS) on the Sites Content MCP architecture

> Status: **Proposed** — design for the `dev` (MCP-based) architecture. Supersedes an earlier draft written against the
> pre-refactor `form_sync` CLI, which no longer exists.

## Context

`dev` refactored the `adaptive-forms-authoring` plugin to author forms through the **Sites Content MCP server**
(`aem-sites-content`). Form creation and editing are now **definition-driven and form-type-agnostic**:

- A form is created by **`copy-aem-page(sourcePageId, title, name)`** from a template page (`forms-author/references/workflows/create-form.md`).
- Fields are built by resolving component types from the **live page definition** the MCP returns
  (`get-aem-page-content-definition` → `resolve-component-type`), not from any hardcoded resource type
  (`forms-content-modeler/SKILL.md`, `references/field-types.md`).
- Submit actions, prefill, schema, redirect/thank-you are set generically via `patch-aem-page-content`
  (`forms-author/references/workflows/form-metadata.md` already lists Core Components submit types such as
  `fd/af/components/guidesubmittype/restendpoint`).

**Implication:** the old gap analysis is obsolete. There is no franklin template, no `create_form` endpoint, no Universal
Editor `xwalk` push, no mandatory `githubUrl`. The MCP can **already create either form type** — *if the template page
that gets copied is of that type*. The component-resolution plumbing is already form-type-aware; the skills just aren't.

**The real gap on `dev`:** the plugin has **no notion of form type**. Page resolution (`page-resolution.md`) searches
for a single generic `/blank-form` template, nothing carries a "Core Components vs EDS" decision, and EDS-only skills
(`forms-custom-components`, EDS CSS in `forms-style-screen`) aren't gated. So a user can't say "create a Core Components
form" and get the right template + the right downstream behavior.

### Decisions (confirmed with user)
- **Selection:** infer form type from the prompt → else ask once → persist (`FORM_TYPE` = `eds` | `core-component`).
- **v1 scope (MVP):** form-type resolution, type-aware template selection, create, author/add fields, submit action. **Out:** custom AEM (Sling/HTL/Maven) components for CC, themes, AEM replication/publish.
- **Target:** AEM **Cloud Service only** (`https://mcp.adobeaemcloud.com/adobe/mcp/content`).

This is now primarily a **skill-documentation + routing change**, not a transport/code change.

## Implementation steps

### Step 1 — Form-type resolution + persistence
- `forms-orchestrator/assets/ROUTES.md`: add a **form-type gate** alongside the workspace gate. Order: explicit prompt signal → `FORM_TYPE` in `.env`/handover → ask once.
  - → `core-component`: "core component", "CC form", "classic adaptive form", "AEM-native", "server-rendered".
  - → `eds`: "EDS", "edge delivery", "universal editor", "document-based". Ambiguous + unset → ask.
- Persist the choice to `$FORMS_WORKSPACE/.agent/handover.md` (via `forms-context-management`) and to spec front-matter (`form-type:`) so it survives the session and reaches the planner.
- `forms-orchestrator/assets/env.sample` + `assets/SETUP.md`: add optional `FORM_TYPE`.

### Step 2 — Type-aware template selection (the core change)
- `forms-author/references/page-resolution.md`: after discovering candidate template pages, **identify each template's form type** by inspecting its definition (`get-aem-page-content-definition`) — Core Components templates expose `core/fd/components/form/*` component types; EDS templates expose franklin/`fd:viewType` shape. Filter/propose templates matching the resolved `FORM_TYPE`.
  - Convention: look for distinct blank templates per type (e.g. `/blank-form` for EDS and a CC blank template) and document how to register them. If only one exists, surface that and confirm.
- `forms-author/references/workflows/create-form.md`: after `copy-aem-page`, **validate** the new page's definition matches the requested `FORM_TYPE`; warn on mismatch.

### Step 3 — Thread form type through authoring (mostly disambiguation + guards)
- `forms-author/references/workflows/add-field.md` + `forms-content-modeler/SKILL.md`: extend the COMPONENT HANDOFF with `form-type:`; when `resolve-component-type` returns multiple candidates, prefer the one matching the form type. (Field emission itself is unchanged — the model is shared.)
- Guards:
  - `forms-custom-components/SKILL.md`: it is **EDS-only** (`fd:viewType` + `blocks/form/mappings.js`). When `FORM_TYPE=core-component`, stop with a clear "custom AEM components are out of MVP scope" message.
  - `forms-style-screen/SKILL.md`: its `blocks/form/...` CSS + `customStylesPath` flow is EDS-specific; for `core-component`, note AEM theming is out of MVP scope.

### Step 4 — Planner awareness
- `forms-orchestrator/references/planner/SKILL.md`: read `form-type` from the spec and modulate plans — skip Custom-Component and EDS-styling plans for `core-component`; keep Screen / Rules / Integration / Submit / QA. Submit plans already work for both (Step 0 in `form-metadata.md`).
- `forms-orchestrator/references/domain-registry/SKILL.md`: document the `content-author` form-type dispatch (CC → `forms-author` only; EDS → optional `forms-custom-components` first).

### Step 5 — Docs
- `forms-author/SKILL.md` and `plugins/adaptive-forms-authoring/README.md`: document the two flows, how form type is chosen, and the template-per-type prerequisite.

## Critical files
- `plugins/adaptive-forms-authoring/skills/forms-author/{SKILL.md, references/page-resolution.md, references/workflows/create-form.md, references/workflows/add-field.md, references/workflows/form-metadata.md}`
- `plugins/adaptive-forms-authoring/skills/forms-content-modeler/SKILL.md`
- `plugins/adaptive-forms-authoring/skills/{forms-custom-components,forms-style-screen}/SKILL.md`
- `plugins/adaptive-forms-authoring/skills/forms-orchestrator/{assets/ROUTES.md, assets/SETUP.md, assets/env.sample, references/planner/SKILL.md, references/domain-registry/SKILL.md}`

## What is already done (no work needed)
- Create transport — `copy-aem-page` works for any template type.
- Field component resolution — definition-driven via `get-aem-page-content-definition` / `resolve-component-type`.
- Submit actions / prefill / schema / redirect — generic `patch-aem-page-content` (`form-metadata.md`).
- Auth + AEM connection — Sites Content MCP (IMS OAuth for CS).

## Verification
- **Resolution:** prompt "create a core component form …" → orchestrator resolves `core-component`, persists to handover; ambiguous prompt → asks once.
- **Template selection:** `page-resolution` proposes a CC template for `core-component` and an EDS template for `eds`; mismatch warns.
- **Create + author (CS, via MCP):** create from the CC template → `get-aem-page-content-definition` returns `core/fd/components/form/*` types → add fields → confirm they resolve to Core Components types → set "Invoke REST endpoint" submit action → form opens correctly in the AEM Adaptive Forms editor.
- **Regression:** the EDS flow (custom components, EDS CSS) is unchanged when `FORM_TYPE=eds`.
- **Guards:** requesting a custom component while `FORM_TYPE=core-component` stops gracefully.
- **Doc check:** `npm run validate` passes for changed skills.

## Open question / prerequisite
Type-aware template selection (Step 2) assumes a **Core Components blank template exists** in the target AEM alongside the
EDS one. Confirm both are available (Archetype-45 ships CC templates on CS) and document how each is identified —
either by a naming convention or by inspecting the page definition's component namespace.

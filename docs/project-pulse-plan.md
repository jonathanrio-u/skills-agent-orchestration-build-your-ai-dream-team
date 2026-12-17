# Project Pulse implementation plan

## 1. Summary

Project Pulse is a small static dashboard for Mona's team. It shows each project as a card with a name, owner, status badge, recent activity, priority, and an optional short summary. It needs no build step. It is served by `python3 -m http.server 5500` from `app/` and opened from the VS Code **Run Project Pulse Dashboard** launch configuration.

This plan follows these sources:

- `.github/project-pulse-brief.md`
- `.github/steps/3-step.md`
- the checks in `.github/workflows/3-step.yml`
- the agent definitions in `.github/agents/`

**Hard constraints from the repository:**

- The deliverable is exactly four files: `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json`. Step 3 tells the learner to stage only these four files, so any extra file (for example `app/app.js`) would not be committed and the pushed dashboard would break. **All JavaScript must be inline in `app/index.html`.**
- The Step 3 workflow checks for these exact phrases (case-insensitive):
  - `app/index.html`: `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`
  - `app/styles.css`: `.dashboard`, `.project-card`, `border-radius`, `box-shadow`
  - `app/project-data.json`: `projects`, `name`, `owner`, `status`, `recentActivity`, `priority`. The file must also parse with `python3 -m json.tool`.
  - `.vscode/launch.json`: `Run Project Pulse Dashboard`, `index.html`. The file must also parse with `python3 -m json.tool`, so it must be strict JSON with no comments and no trailing commas.
- The `app/` directory is currently empty and `.vscode/` only contains `tasks.json`, which must not be changed. Nothing exists yet that could conflict.
- No agent stages, commits, or pushes. The learner controls git.

## 2. File assignments

Each file has exactly one owner. Only the owner may create or edit it.

| File | Owner | What it must contain |
| --- | --- | --- |
| `app/index.html` | **Coder** | <ul><li>Semantic HTML5 document with `lang="en"`, charset, and viewport meta.</li><li>`<title>Project Pulse</title>` and a visible `<h1>` reading "Project Pulse".</li><li>`<link rel="stylesheet" href="styles.css">`.</li><li>A `<main class="dashboard">` root using the markup contract in §5.</li><li>An inline `<script>` that fetches `project-data.json` (relative path) and renders one `.project-card` per project. Each card shows name, owner, `status` (badge), `recentActivity`, `priority`, and `summary` if present.</li><li>Loading, error, and empty states.</li><li>A `<noscript>` fallback message.</li><li>No inline styles and no `<style>` blocks. All visuals come from `styles.css`.</li></ul> |
| `app/styles.css` | **Designer** | <ul><li>A polished, responsive dashboard stylesheet.</li><li>Design tokens as CSS custom properties on `:root`.</li><li>`.dashboard` layout and `.project-card` styling with `border-radius` and `box-shadow`.</li><li>Status badge variants and priority treatment.</li><li>Loading, error, and empty message styles.</li><li>Focus-visible styles, a `prefers-reduced-motion` guard, and a `.visually-hidden` utility.</li><li>Uses only the class names in §5.</li></ul> |
| `app/project-data.json` | **Coder** | <ul><li>Strict JSON object with a top-level `projects` array of 5–6 sample projects.</li><li>Each project has `name`, `owner`, `status`, `recentActivity`, `priority`, and optionally `summary`.</li><li>Every allowed status and priority value appears at least once so every badge style can be seen.</li></ul> |
| `.vscode/launch.json` | **Coder** | <ul><li>Strict JSON with no comments: `"version": "0.2.0"` and one configuration named exactly `Run Project Pulse Dashboard`.</li><li>Serves from `${workspaceFolder}/app` with `python3 -m http.server 5500`.</li><li>Uses `serverReadyAction` to open `http://localhost:%s/index.html` (details in §4).</li></ul> |

Out of scope for this build: `.vscode/tasks.json` (do not modify), `docs/final-handoff.md` (Step 4, written by the Orchestrator), and any other new files.

## 3. Designer responsibilities

**File scope:** `app/styles.css` only.

The Designer gives accessibility and markup feedback on `app/index.html` as review notes sent through the Orchestrator. The Coder makes those edits. The Designer does not edit `index.html`.

1. **Design tokens** (`:root` custom properties):
   - Colors: page background, card surface, text, muted text, border.
   - One color pair per status: `active`, `at-risk`, `blocked`, `completed`, `unknown`.
   - One accent per priority: `high`, `medium`, `low`, `unknown`.
   - Spacing scale, radius (for example 12px), shadow levels, and a system font stack.
2. **Page and layout:**
   - `.dashboard`: centered container with a max width of about 1200px, generous padding, and a light neutral background.
   - `.dashboard__header`: title hierarchy. The `h1` is clearly the largest text, with a muted subtitle under it.
   - `.project-grid`: CSS grid using `repeat(auto-fill, minmax(280px, 1fr))` with a consistent gap. It should be one column on narrow screens (about 375px) and 2–4 columns on wider screens. Reset list styles, because the grid is a `<ul>`.
3. **Cards (`.project-card`):**
   - Surface color, `border-radius`, `box-shadow`, internal padding, and a vertical flex layout.
   - A subtle hover/focus-within lift. Disable the motion under `prefers-reduced-motion: reduce`.
   - `overflow-wrap: anywhere` so long names and activity text don't overflow the card.
4. **Status badges (`.status-badge` plus `--{status}` modifiers):**
   - Pill shape and small caps or semibold text.
   - Text/background contrast of at least 4.5:1 (WCAG AA).
   - Color must never be the only signal. The badge always shows its text label.
5. **Priority treatment:**
   - `.project-card--priority-high|medium|low|unknown` adds a colored left border or top accent to the whole card.
   - `.priority-indicator--{priority}` styles the inline "Priority: High" label.
   - High priority should stand out immediately. Low priority should look calm.
6. **State messages:** `.dashboard__message` with `--loading`, `--error`, and `--empty` variants. They should be clearly visible, and the error variant should be clearly distinct.
7. **Accessibility:**
   - Visible `:focus-visible` outlines.
   - Readable line-height of about 1.5 and a base font size of at least 16px.
   - A `.visually-hidden` utility for screen-reader-only labels.
8. **Report:** design decisions, chosen palette with contrast notes, breakpoints, and any requested markup changes for the Coder.

## 4. Coder responsibilities

**File scope:** `app/index.html`, `app/project-data.json`, `.vscode/launch.json`.

### 4.1 `app/project-data.json`

- Follow the schema in §5.2 exactly. Use lowercase kebab-case values for `status` and `priority`.
- Write 5–6 realistic, contributor-friendly sample projects with fictional names. Mona can be an owner.
- Cover every status value (`active`, `at-risk`, `blocked`, `completed`) and every priority value (`high`, `medium`, `low`).
- Write `recentActivity` as a short human-readable sentence, optionally starting with a date (for example "Dec 15 — Merged navigation redesign PR").

### 4.2 `app/index.html`

- Build the markup skeleton from the contract in §5.1. Include the literal `project-card` class and the field names `status`, `recentActivity`, and `priority` in the inline script. The workflow searches for these strings.
- Rendering logic (inline `<script>`, plain ES2017+, no libraries, no modules):
  1. Show the loading message.
  2. Call `fetch("project-data.json", { cache: "no-store" })`. Use a relative path, because the server root is `app/`.
  3. If `!response.ok`, show an error that includes the HTTP status.
  4. Parse the JSON. If parsing fails, show an error.
  5. Check that `data.projects` is an array. If it isn't, show an error.
  6. If the array is empty, show the empty state.
  7. Otherwise render the cards and remove the loading message.
- Build the DOM with `document.createElement` and `textContent`. **Never** insert JSON strings with `innerHTML`, to avoid injection.
- Normalize `status` and `priority` with trim, lowercase, and spaces converted to `-`. Map known values to display labels (for example `at-risk` → "At risk"). Values outside the known set get the `unknown` modifier class but still display their raw text. Missing values display "Not set".
- If a required field is missing, render "Not provided" in a muted style instead of failing the whole card. Skip array entries that aren't objects and log a `console.warn`.
- Optionally add a header count (for example "6 projects · 2 at risk") as `.dashboard__summary` in an `aria-live="polite"` region.
- Provide a `<noscript>` message explaining that JavaScript is required.
- On fetch failure, the error message must tell the user to open the dashboard with **Run Project Pulse Dashboard**. Browsers block `fetch` over `file://`.

### 4.3 `.vscode/launch.json` (strict JSON, no comments)

| Key | Value |
| --- | --- |
| `version` | `"0.2.0"` |
| `configurations[0].name` | `"Run Project Pulse Dashboard"` |
| `type` / `request` | `"node-terminal"` / `"launch"`. The JavaScript debugger is built into VS Code and Codespaces and runs a shell command in the integrated terminal. |
| `command` | `"python3 -m http.server 5500"` |
| `cwd` | `"${workspaceFolder}/app"` |
| `serverReadyAction.pattern` | `"Serving HTTP on .* port ([0-9]+)"`. This matches Python's output for both IPv4 and IPv6 binds. |
| `serverReadyAction.uriFormat` | `"http://localhost:%s/index.html"` |
| `serverReadyAction.action` | `"openExternally"` |

- Port 5500 is fixed. There is no `preLaunchTask`, and `.vscode/tasks.json` is not touched.
- Validate the file with `python3 -m json.tool .vscode/launch.json`.

### 4.4 Report

List what changed, which validation commands were run and their output, and any remaining risks.

## 5. Dependencies between steps (shared contract)

Both agents work from this contract. Fixing it before implementation is what makes parallel work safe. Any change to it must go through the Orchestrator and be applied to both files in sequence.

### 5.1 Markup and CSS class contract

| Element | Class(es) | Notes |
| --- | --- | --- |
| Page root | `main.dashboard` | Required by the workflow (`.dashboard` in CSS). |
| Header | `header.dashboard__header`, `h1.dashboard__title`, `p.dashboard__subtitle` | `h1` text: "Project Pulse". |
| Summary line (optional) | `p.dashboard__summary` | `aria-live="polite"`. |
| State message | `.dashboard__message` plus `--loading`, `--error`, or `--empty` | `role="status"`. The error variant uses `role="alert"`. |
| Card list | `ul.project-grid` | `aria-label="Projects"`. |
| Card | `li.project-card` plus `project-card--priority-{high\|medium\|low\|unknown}` | Required by the workflow (`project-card`). |
| Card header | `.project-card__header` containing `h2.project-card__name` and the status badge | |
| Owner | `p.project-card__owner` | For example "Owner: Mona". |
| Summary | `p.project-card__summary` | Only rendered when `summary` exists. |
| Recent activity | `.project-card__activity` with label `.project-card__label` | Label text: "Recent activity". |
| Footer/meta | `.project-card__meta` | Holds the priority indicator. |
| Status badge | `span.status-badge` plus `status-badge--{active\|at-risk\|blocked\|completed\|unknown}` | Always shows its text label. |
| Priority | `span.priority-indicator` plus `priority-indicator--{high\|medium\|low\|unknown}` | Text such as "Priority: High". |
| Missing value | `.is-missing` | Muted "Not provided" text. |
| Utility | `.visually-hidden` | Screen-reader-only text. |

### 5.2 Data schema (`app/project-data.json`)

```json
{
  "projects": [
    {
      "name": "string (required)",
      "owner": "string (required)",
      "status": "active | at-risk | blocked | completed (required)",
      "recentActivity": "string (required)",
      "priority": "high | medium | low (required)",
      "summary": "string (optional, one sentence)"
    }
  ]
}
```

### 5.3 Step dependencies

- **D1:** All implementation depends on this plan and its contract (Phase 1) being accepted.
- **D2:** `app/index.html` rendering depends on the data schema (§5.2). It does not depend on the actual `app/project-data.json` file existing, but integration testing does.
- **D3:** `app/styles.css` depends on the class contract (§5.1). It does not depend on the actual `index.html` file.
- **D4:** `.vscode/launch.json` depends only on the fact that `app/index.html` will exist at the server root. It has no data dependency on the other files.
- **D5:** Integrated visual review (Phase 3) depends on all four files existing.
- **D6:** Fixes found in review depend on the review and go to the file's owner.

## 6. Parallel work decisions

**Runs in parallel (Phase 2):**

- **Designer → `app/styles.css`** and **Coder → `app/project-data.json`, `app/index.html`, `.vscode/launch.json`**.
- This is safe because:
  - The file scopes are fully separate. No file has two owners.
  - The only connection between the two tracks is the class and data contract in §5, which is fixed in advance. Neither agent needs the other's output to start.
- Within the Coder track, `.vscode/launch.json` is independent. The Orchestrator may optionally dispatch it as a separate Coder task in parallel.

**Runs sequentially:**

- **Phase 1 → Phase 2:** The contract must be approved before anyone writes code, because changing class names or field names later causes rework in both files.
- **Within the Coder track: `project-data.json` → `index.html`.** The same agent owns both, and writing real sample data first lets the Coder test rendering right away.
- **Phase 2 → Phase 3 → Phase 4:** Integration review needs all files. Fixes from review must follow the review.
- **Contract changes:** If either agent needs a new or renamed class or field, stop. The Orchestrator updates the contract, then the Coder edits `index.html`, then the Designer edits `styles.css`, one after the other. This prevents the two files from drifting apart.
- **Designer markup feedback:** Requested `index.html` changes go to the Coder after the Designer's review. The Designer never edits `index.html` directly.

## 7. Ordered implementation phases

1. **Phase 1: Plan and contract (sequential).** The Orchestrator saves this plan as `docs/project-pulse-plan.md`. The learner reviews and commits it (Step 2). The contract in §5 is frozen.
2. **Phase 2: Build (parallel).**
   - **Track A, Designer:** create `app/styles.css` (§3).
   - **Track B, Coder:**
     1. Create `app/project-data.json` (§4.1).
     2. Create `app/index.html` (§4.2).
     3. Create `.vscode/launch.json` (§4.3). This can be a separate parallel sub-task.
   - Each agent self-validates its own files (§9) and reports back.
3. **Phase 3: Integration (sequential).**
   1. The Orchestrator checks that every class used in `index.html` appears in `styles.css` and vice versa, and runs the static checks in §9.
   2. The Designer reviews the served dashboard for hierarchy, contrast, responsiveness, and accessibility, and returns notes.
   3. Fixes go to the owner of each file: CSS to the Designer, markup/JS/data/launch to the Coder. They run sequentially if a fix touches the contract.
4. **Phase 4: Final validation and report (sequential).** The Orchestrator runs the full validation list and confirms that **Run Project Pulse Dashboard** opens the dashboard (not a directory listing). It reports the result to the learner, who stages, commits, and pushes the four files. The Step 4 handoff (`docs/final-handoff.md`) happens afterward and is not part of this build.

## 8. Edge cases

| Case | Expected handling |
| --- | --- |
| Opened via `file://` (double-clicking `index.html`) | `fetch` fails (CORS or `file://` restriction). Show `.dashboard__message--error`: "Couldn't load project data. Open the dashboard with **Run Project Pulse Dashboard** (serves `app/` on port 5500)." The page must not be blank. |
| `project-data.json` missing (404) or server error | Error message that includes the HTTP status code. |
| Malformed JSON | Catch the parse error and show "Project data is not valid JSON." Log details to the console. |
| `projects` key missing or not an array | Error: "Project data must contain a top-level \"projects\" array." |
| Empty `projects` array | Empty state: "No projects yet. Add projects to app/project-data.json." No empty grid is shown. |
| Non-object entry in the array | Skip it and `console.warn`. Render the remaining entries. |
| Missing or empty field on a project | Show "Not provided" (`.is-missing`). The card still renders. |
| Unknown `status` or `priority` value (for example `"On Hold"`, `"P1"`) | Normalize the value. If it is still unknown, use the `--unknown` modifier and display the raw text. |
| Mixed case or extra spaces (`" At Risk "`) | Normalized to `at-risk`. |
| HTML or script inside data strings | Rendered as plain text via `textContent`, so it never executes. |
| Very long names or activity text | Wraps via `overflow-wrap: anywhere`. No horizontal scroll at 375px. |
| Many projects | The grid wraps naturally. No fixed heights. |
| JavaScript disabled | `<noscript>` message. |
| Stale JSON after edits | `cache: "no-store"` on the fetch. |
| Port 5500 already in use | `http.server` exits with "Address already in use" and `serverReadyAction` never fires. Documented in the risks section: stop the earlier session or terminal and rerun. |
| Codespaces browser opening | `openExternally` on a `localhost` URL is forwarded by Codespaces port forwarding. The learner may need to allow the pop-up or open the forwarded port from the Ports panel. |
| User visits the server root `/` | `http.server` serves `index.html` automatically, so there is no directory listing. The launch URL also points directly at `/index.html`. |

## 9. Validation expectations

### Static checks (Orchestrator or owning agent; these mirror `.github/workflows/3-step.yml`)

- **All four files exist:** `app/index.html`, `app/styles.css`, `app/project-data.json`, `.vscode/launch.json`.
- **`app/index.html`** contains, case-insensitive: `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`. Also check:
  - no `<style>` blocks or `style=` attributes
  - no `<script src=...>` that points to a missing file
  - no `innerHTML` used with data values
- **`app/styles.css`** contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, and also:
  - every `status-badge--*` and `priority-indicator--*` / `project-card--priority-*` variant, including `unknown`
  - `.dashboard__message--error`
  - `:focus-visible`
  - `prefers-reduced-motion`
  - at least one responsive rule (an auto-fill grid or a media query)
- **`app/project-data.json`:**
  - `python3 -m json.tool app/project-data.json` exits 0.
  - A top-level `projects` array exists, and every entry has `name`, `owner`, `status`, `recentActivity`, `priority`.
  - All four status values and all three priority values appear.
- **`.vscode/launch.json`:**
  - `python3 -m json.tool .vscode/launch.json` exits 0, which also confirms there are no comments.
  - It contains `Run Project Pulse Dashboard`, `"cwd": "${workspaceFolder}/app"`, `python3 -m http.server 5500`, and `http://localhost:%s/index.html`.
- **No stray files:** `git status` shows only the four expected files (plus the plan doc), with no extra `app/` assets.
- **Contract check:** every class name created by `index.html` has a matching rule in `styles.css`, and nothing important in `styles.css` is unused.

### Runtime checks

- From `app/`, run `python3 -m http.server 5500`. Then:
  - `curl -s -o /dev/null -w "%{http_code}" http://localhost:5500/index.html` returns `200`.
  - The same check for `/project-data.json` and `/styles.css` returns `200`.
- Selecting **Run Project Pulse Dashboard** in Run and Debug starts the server in a terminal and opens `…/index.html`. The page shows the "Project Pulse" title and one styled card per project, not a directory listing.
- In the browser, each card shows its name, owner, status badge text, recent activity, and priority. High-priority cards are visibly emphasized. The console shows no errors.
- **Responsive:** no horizontal scrolling at 375px, 768px, or 1280px widths. Column count adapts.
- **Accessibility:**
  - Heading order is h1 → h2.
  - Status and priority are readable as text, not color alone.
  - Badge contrast is at least 4.5:1.
  - Keyboard focus is visible.
  - Message regions use `role="status"` / `role="alert"`.

### Edge-case checks (without modifying repo files)

- Copy `app/` to a temporary directory such as `/tmp/pulse-check` and serve it on a different port (for example 5501). Swap in:
  - malformed JSON
  - `{"projects": []}`
  - `{}`
  - a project with `"status": "On Hold"` and a missing `owner`
  - a deleted data file
- Confirm the error, empty, unknown, and "Not provided" states. Delete the temporary directory afterward.
- Opening `app/index.html` directly via `file://` shows the guidance error, not a blank page.

### Integrated result

All Step 3 workflow checks would pass, the dashboard looks polished at first view, and the Orchestrator's report lists which validation steps were run and what they returned.

## 10. Open questions / risks

1. **Status vocabulary.** The plan assumes `active`, `at-risk`, `blocked`, `completed`. The brief asks "which projects are active" and mentions "priority or risk level" but does not define values. Confirm, or accept these as the deterministic defaults.
2. **Optional `summary` field.** The brief asks for a "short contributor-friendly summary," but the workflow only checks five fields. The plan treats `summary` as optional but includes it in the sample data. Confirm that this is acceptable.
3. **`file://` fallback.** The plan shows a clear error instead of embedding a second copy of the data in `index.html`, so there is one source of truth. An embedded fallback would work offline but would duplicate data. Recommendation: no fallback.
4. **Launch `type`.** `node-terminal` relies on VS Code's built-in JavaScript debugger, which is present in Codespaces. If it is unavailable, the configuration won't appear. The alternative (`debugpy`/Python) needs an extension. Low risk, but noted.
5. **Python output buffering.** `node-terminal` runs in a terminal, so output is line-buffered and the "Serving HTTP" line appears immediately. If the launch type changes to something that pipes output, the line could be buffered and `serverReadyAction` would not fire. Keep the exact Step 3 command and the `node-terminal` type together.
6. **Codespaces browser behavior.** `openExternally` may be blocked by a pop-up blocker or may need the forwarded port to be opened manually. This is a learner-environment risk, not a code risk. Mention it in the final report.
7. **Role ambiguity in the Step 3 prompt.** The prompt says to "Have Designer create a polished frontend dashboard," which could tempt the Orchestrator to let the Designer edit `index.html`. This plan keeps `index.html` with the Coder only, and the Designer influences it through review notes, to avoid two owners on one file. The Orchestrator should hold to this split.
8. **Keyword-only workflow checks.** The Step 3 workflow checks only for files and phrases. Passing it does not prove the dashboard renders. The runtime checks in §9 are what actually prove it works.

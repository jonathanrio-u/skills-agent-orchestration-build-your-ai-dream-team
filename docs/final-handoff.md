# Project Pulse final handoff

Project Pulse is a static dashboard for Mona's team. It shows each project's name, owner, status, recent activity, and priority. The project data loads from a JSON file and appears as styled cards, so contributors can quickly see which projects are moving and which need attention.

## Agent team contributions

| Agent | What it did |
| --- | --- |
| **Orchestrator** | Coordinated the phases: plan, then build, then validate and hand off. Ran Designer and Coder in parallel on non-overlapping files, ran the integration checks, and wrote this handoff. |
| **Planner** | Wrote `docs/project-pulse-plan.md`, which covers file ownership, the markup/CSS class contract, the data schema, edge cases, and validation expectations. |
| **Designer** | Built `app/styles.css`, which includes the dashboard layout, card styling, status badges, priority indicators, message states, focus styles, reduced-motion support, and responsive rules. |
| **Coder** | Built `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`, and ran validation of the implementation. |

## Delivered files

- `app/index.html`: page structure plus an inline script. The script fetches `project-data.json` and renders one `.project-card` per project. It uses `textContent` only, not `innerHTML`, and has loading, empty, and error states.
- `app/styles.css`: all visual styling. It covers every class that `index.html` can produce.
- `app/project-data.json`: 6 sample projects. Together they use all four statuses (`active`, `at-risk`, `blocked`, `completed`) and all three priorities (`high`, `medium`, `low`).
- `.vscode/launch.json`: the **Run Project Pulse Dashboard** launch configuration.

## How to run

1. Open **Run and Debug** in VS Code or Codespaces.
2. Select **Run Project Pulse Dashboard** and start it.
3. This runs `python3 -m http.server 5500` in `app/` (`cwd` is `${workspaceFolder}/app`). It opens `http://localhost:5500/index.html` when the server reports it is ready.
4. In Codespaces, the browser may not open automatically. If it doesn't, open the forwarded port 5500 from the **Ports** panel and add `/index.html` if needed.

## Dashboard validation

Checks were run against commit `5d59bba` ("Build the Project Pulse dashboard") with a clean working tree. The results below are what the commands actually returned.

| Check | Result |
| --- | --- |
| `python3 -m json.tool app/project-data.json` | exit 0 |
| `python3 -m json.tool .vscode/launch.json` | exit 0, which confirms strict JSON with no comments |
| `app/index.html` phrases: Project Pulse, styles.css, project-data.json, project-card, status, recentActivity, priority | all found |
| `app/styles.css` phrases: .dashboard, .project-card, border-radius, box-shadow | all found |
| `app/project-data.json` phrases: projects, name, owner, status, recentActivity, priority | all found. All 6 projects have all 5 required fields. |
| `.vscode/launch.json` phrases: Run Project Pulse Dashboard, index.html, `"cwd": "${workspaceFolder}/app"`, python3 -m http.server 5500, `http://localhost:%s/index.html` | all found |
| `index.html` hygiene: no `<style>`/`style=`, no `innerHTML`, no external `<script src>` | 0 matches for each |
| Served `app/` with `python3 -m http.server 5500`, then ran `curl` against `/`, `/index.html`, `/styles.css`, `/project-data.json` | all `200`, with `text/html`, `text/html`, `text/css`, `application/json`. `/` returned the dashboard (`<title>Project Pulse</title>`), not a directory listing. |
| Rendered the served page in jsdom (Node 22, jsdom installed in a temp directory outside the repo) | 6 `.project-card` elements, each with status badge text, recent activity text, and priority text. Summary: "6 projects · 2 at risk or blocked". 0 console errors or warnings. |
| CSS contract: all 36 classes `index.html` can produce, including `--unknown`, `is-missing`, and message variants, have a rule in `styles.css` | 0 missing |
| `styles.css` includes `:focus-visible`, `prefers-reduced-motion`, an auto-fill grid, and `@media` rules | present |
| `git status --short` before writing this handoff | clean |

The test server was stopped and the temporary files were removed afterward.

**Not run in this pass:** real-browser visual review, responsive checks at 375/768/1280px, contrast measurement, the edge-case data swaps in plan §9 (malformed, empty, or missing data), the `file://` behavior check, and launching through the VS Code Run and Debug UI.

## Project handoff

**Delivered:** a working, data-driven Project Pulse dashboard (`app/index.html`, `app/styles.css`, `app/project-data.json`) and a one-click **Run Project Pulse Dashboard** launch configuration in `.vscode/launch.json`.

**Known limitations and risks**

- Nobody has visually reviewed the dashboard in a real browser yet. Rendering was confirmed with jsdom, which does not check layout, color, or responsiveness.
- Opening `app/index.html` directly via `file://` cannot fetch the JSON. By design, it shows a guidance error that points to the launch configuration instead of rendering cards.
- Port 5500 must be free. If it is in use, the launch configuration's server will fail to start.
- In Codespaces, `openExternally` may be blocked or may need the forwarded port to be opened manually.
- The launch configuration uses the `node-terminal` type, so it depends on VS Code's built-in JavaScript debugger.

**Suggested next steps**

1. Run **Run Project Pulse Dashboard** and review the page in a browser at mobile, tablet, and desktop widths.
2. Run the plan §9 edge-case checks in a temporary copy of `app/`: malformed JSON, `{"projects": []}`, `{}`, an unknown status with a missing owner, and a deleted data file.
3. Check badge contrast (≥ 4.5:1) and keyboard focus visibility.
4. Replace the sample projects in `app/project-data.json` with real team data.

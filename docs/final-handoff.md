# Project Pulse final handoff

## Final result

Project Pulse is a static dashboard of Mona's team projects. A summary at the top shows total, on-track, at-risk, blocked, and completed counts. Below it, each project has a card showing its owner, status, priority, and recent activity. To open it in a GitHub Codespace, run the **Run Project Pulse Dashboard** launch configuration. GitHub Copilot CLI orchestrated the work with a small team of custom agents.

## Agents and what each did

- **Orchestrator**: Confirmed the plan's shared markup and data contract. Ran the Designer and Coder in parallel on separate files. Sent the Designer's integration requests (summary-tile modifiers and "Error:" wording) to the Coder. Reviewed the combined result. The Orchestrator did not write implementation files and ran git operations only when the learner asked.
- **Planner**: Wrote `docs/project-pulse-plan.md`, which covers file ownership, the shared contract, dependencies, parallel-work decisions, and validation expectations.
- **Designer**: Wrote `app/styles.css`, including:
  - design tokens and a gradient header
  - summary tiles
  - cards with `border-radius`, `box-shadow`, and a left border colored by priority
  - status and priority badges with text labels and contrast targets
  - a responsive `auto-fill` grid
  - `:focus-visible`, reduced-motion, and forced-colors support
- **Coder**: Wrote:
  - `app/index.html`: inline `fetch`, safe `textContent` rendering, summary counts, loading, empty, and error states, and fallbacks for unknown values
  - `app/project-data.json`: 5 sample projects
  - `.vscode/launch.json`: the launch configuration
  - After validation found a bug, the Coder fixed it in `app/index.html`: a `null` (or other non-object) entry in `projects` no longer stops the page on "Loading projects…". Such entries are now skipped for both the summary counts and the cards.

## How the plan was used

`docs/project-pulse-plan.md` set the data shape, markup, and CSS class names before any code was written. Because of this contract:

- The Designer could style `app/styles.css` while the Coder built the other files, with no file overlap.
- The plan's dependency notes set the integrate-then-validate order.
- The plan's validation expectations became the checklist below.

## Files

| Path | Purpose |
| --- | --- |
| `app/index.html` | Page shell, inline script that loads data and renders the summary and cards |
| `app/styles.css` | All visual and accessibility styling |
| `app/project-data.json` | Sample data: a top-level `projects` array with 5 projects |
| `.vscode/launch.json` | Launch configuration **"Run Project Pulse Dashboard"** |

The **Run Project Pulse Dashboard** launch configuration serves `app/` with `python3 -m http.server 5500`. When the server is ready, it opens `http://localhost:%s/index.html`, so the dashboard opens instead of a directory listing.

## Automated validation results

These checks were run in the Codespace terminal on the committed files. No browser was available.

| # | Check | Result |
| --- | --- | --- |
| 1 | `python3 -m json.tool` on `app/project-data.json` and `.vscode/launch.json` | ✅ Pass (both parse) |
| 2 | Data shape: top-level `projects` list; every project has non-empty `name`, `owner`, `status`, `recentActivity`, `priority`; all 4 statuses and all 3 priorities appear | ✅ Pass (5 projects) |
| 3 | Inline script extracted from `app/index.html` passes `node --check` | ✅ Pass |
| 4 | Required strings: `<title>Project Pulse</title>`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority` in HTML; `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, `@media`, `auto-fill` grid in CSS; launch name, `cwd` `${workspaceFolder}/app`, command, and `uriFormat` `http://localhost:%s/index.html` in launch.json | ✅ Pass |
| 5 | Every class that `app/index.html` emits (40 classes from static markup and script, including dynamic modifiers) has a selector in `app/styles.css` | ✅ Pass (0 missing) |
| 6 | Served `app/` with `python3 -m http.server 5500` (port 5500 was free) | ✅ Pass |
| 6a | `/index.html`, `/styles.css`, and `/project-data.json` returned HTTP 200 (`text/html`, `text/css`, `application/json`) | ✅ Pass |
| 6b | `/index.html` returned the Project Pulse page, not a directory listing | ✅ Pass |
| 6c | Server startup line `Serving HTTP on 0.0.0.0 port 5500 …` matches the launch pattern `port ([0-9]+)` and captures `5500` | ✅ Pass |
| 6d | Server stopped and port 5500 was free afterward | ✅ Pass |
| 7 | **Simulated render, not a browser test.** Node ran the inline script against a minimal fake DOM and fake `fetch`. Sample data gave 5 cards and summary counts of total 5, on track 2, at risk 1, blocked 1, completed 1. Each card had owner, status, priority, and activity. | ✅ Pass |
| 7a | Simulated states: empty list shows a friendly "No projects yet" message; HTTP 404, malformed JSON, a missing `projects` array, and a failed fetch (the `file://` case) each show a readable "Error:" message; unknown values get `--unknown` styling and a "Not provided" fallback; HTML in data is shown as plain text | ✅ Pass |
| 7b | Simulated, after the fix: `[valid, null]` gave 1 card, total 1, no error, and no unhandled rejection. `[null, 42, "x", []]` showed the "No projects yet" empty state with all counts at 0. If rendering throws an unexpected exception (simulated by making `createElement` fail), the page shows a visible "Error:" message. The same simulation on the unfixed script reproduced the original bug: the page stayed on "Loading projects…" and had unhandled rejections. | ✅ Pass |
| 8 | `git status --short` was clean before this document was written | ✅ Pass |

## Next steps and handoff notes

### How to run it

1. Open **Run and Debug** in the Codespace.
2. Select **Run Project Pulse Dashboard** and press the green play button.
3. The dashboard opens at `/index.html`.
4. When you're done, stop the server with the stop button in the debug toolbar.

### Manual checks still needed

- Open the dashboard in a real browser and confirm the cards and summary look right.
- Check the browser console for errors.
- Check the layout at about 375 px (one column, no horizontal scrolling) and about 1280 px (multiple columns).
- Check visual contrast of the badges, header, and messages, and keyboard focus visibility.

### Limitations

- **No real-browser test was run.** The render results above come from a Node simulation with a fake DOM. They do not cover layout, CSS, or real browser behavior.
- **Port 5500 conflicts:** If another process is using port 5500, the launch configuration fails to start. Stop the other process first.
- **`file://` shows an error by design:** If you open `app/index.html` directly as a file, the browser blocks loading `project-data.json`. The page then shows an error that tells you to use the launch configuration.
- **`scripts/validate-exercise.sh` expected failure:** This script checks that "Learner answer files are not tracked in the template". It fails whenever any of its listed learner files are tracked by git. Those include `app/index.html`, `app/styles.css`, `app/project-data.json`, `.vscode/launch.json`, and both docs, which are already committed in this repository. The failure is expected in a learner's copy and is not a dashboard bug.

### Optional next steps

- Add a dark mode with `prefers-color-scheme`.
- Add filters or sorting by status, priority, or owner.
- Show a "last updated" date for each project.

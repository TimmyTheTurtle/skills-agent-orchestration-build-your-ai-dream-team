# Project Pulse implementation plan

Build Mona's static Project Pulse dashboard so contributors can see who owns each project, its status and priority, and what happened recently. A summary at the top shows total, at-risk, and blocked projects. The Codespace preview must open the dashboard rather than a directory listing.

## File assignments

| File | Owner | Responsibility |
| --- | --- | --- |
| `app/index.html` | Coder | Create the accessible page shell, load the stylesheet and JSON with relative paths, compute summary counts, and render project cards and loading, empty, and error states. Keep the script inline. |
| `app/styles.css` | Designer | Style the summary, cards, status badges, and priority indicators. Make the grid responsive and ensure readable contrast, text wrapping, and visible focus for any interactive elements. |
| `app/project-data.json` | Coder | Provide 4–6 sample projects that cover the agreed status and priority values. |
| `.vscode/launch.json` | Coder | Create a strict JSON launch configuration named `Run Project Pulse Dashboard`. Run `python3 -m http.server 5500` from `${workspaceFolder}/app` and open `http://localhost:%s/index.html` once the server is ready. Use the `node-terminal` launch type and verify it in the Codespace. |

## Shared contract

- Data is a JSON object with a `projects` array. Each entry has string fields `name`, `owner`, `status`, `recentActivity`, and `priority`. An optional `summary` can provide a one-sentence description for contributors.
- Statuses are `On Track`, `At Risk`, `Blocked`, and `Completed`; priorities are `High`, `Medium`, and `Low`. Show completed projects alongside the others and include them in the total. Badges display the value as text, not just color.
- Inside `.dashboard`, use a header with an `h1` titled `Project Pulse`, a `.dashboard__summary` section, a `.dashboard__message` live region, and a `main` containing `ul.project-grid`. Each list item contains an `article.project-card` with an `h2` and classes `.project-card__owner`, `.status-badge`, `.priority-badge`, `.project-card__summary` (optional), and `.project-card__activity`.
- Use lowercase, hyphenated badge modifiers, such as `.status-badge--at-risk` and `.priority-badge--high`. Use matching card priority modifiers such as `.project-card--priority-high`. Unknown values use a neutral `--unknown` style. Render data as text, not HTML.

## Dependencies and parallel work

1. **Agree on the contract first.** The Orchestrator confirms the data shape, markup, and CSS hooks above before assigning work.
2. **Build in parallel once the contract is fixed.** The Designer owns only `app/styles.css` and can style the agreed markup without waiting for the HTML. The Coder owns the other three files and writes the sample JSON before exercising the HTML renderer. The launch configuration depends on the `app/` layout and port 5500, not on the card markup or styling. If the contract is unsettled, build the HTML first, then have the Designer style the actual markup.
3. **Integrate after both assignments finish.** The Designer reviews the rendered dashboard and flags any markup or accessibility issues; the Coder handles HTML, data, or launch fixes, and the Designer adjusts CSS after any markup changes. The Orchestrator coordinates these handoffs and reviews the combined result without editing implementation files.
4. **Validate the integrated result.** The Coder runs the command-line checks and reports results. The Orchestrator reviews the acceptance criteria, including the browser check in the Codespace.

## Validation expectations

- Parse both JSON files with `python3 -m json.tool`. Confirm every sample project has all required fields, and the sample data exercises every supported status and priority.
- Start the launch configuration in the Codespace. Verify that `/index.html`, `/styles.css`, and `/project-data.json` return HTTP 200, and that the browser opens the forwarded `/index.html` URL rather than a directory listing. Stop the server after the check.
- Confirm the summary counts match the sample data, there is one card per project, and each card shows its owner, status, priority, and recent activity. Check the browser console for errors.
- Temporarily test empty data, a missing JSON file, and malformed JSON. Expect a friendly empty state or a readable error instead of a blank page. Check that a missing or unknown badge value is shown with a neutral style. Restore the sample data after testing.
- Check at narrow and wide widths (about 375 px and 1280 px): one column on a narrow screen, multiple columns on a wide screen, no horizontal scrolling, and long activity text wraps. Verify heading order, landmarks, readable contrast, and status and priority labels that do not rely on color alone.
- Review the [Step 3 checklist](../.github/steps/3-step.md) and confirm implementation changes are limited to the four assigned files.

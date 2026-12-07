# Project Pulse implementation plan

## Goal

Build a lightweight static Project Pulse dashboard that helps contributors quickly understand Mona's projects: project names, owners, status, recent activity, priority or risk, and contributor-friendly summaries. The dashboard should be polished, accessible, responsive, data-driven, and runnable from VS Code.

## Repository findings

- The source requirements are in `.github/project-pulse-brief.md`; the detailed build expectations and required workflow checks are in `.github/steps/3-step.md` and `.github/workflows/3-step.yml`.
- Custom Orchestrator, Designer, and Coder instructions are in `.github/agents/`. Designer owns design work; Coder implements assigned application and support files. Both agents must stay within their assigned scope.
- The target `app/` files do not yet exist. `.vscode/tasks.json` exists and should remain unchanged.
- Step 3 checks the four required files; required terms/content; JSON syntax; CSS selectors; and launch name/target. These automated checks do not prove that the dashboard runs or renders correctly, so manual preview validation is also required.
- This is a static app; no frontend framework or package manifest is needed.

## File assignments and responsibilities

| Owner | Assigned files | Responsibility |
| --- | --- | --- |
| Designer | `app/styles.css` | Define information hierarchy and visual direction; style responsive project cards, status badges, priority/risk, spacing, accessible contrast and focus. Include `.dashboard` and `.project-card` hooks, rounded corners, and shadows. Report design decisions and validation recommendations. |
| Coder | `app/index.html` | Create semantic page structure with exact title `Project Pulse`; link `styles.css`; load `project-data.json`; render project cards with `.project-card`; show project name, owner, status, recent activity, priority, and summary. Include clear loading, error, and empty states. |
| Coder | `app/project-data.json` | Create a top-level `projects` array with multiple illustrative project entries. Each entry includes `name`, `owner`, `status`, `recentActivity`, and `priority`, plus `summary` to satisfy the brief's contributor-friendly summary requirement. |
| Coder | `.vscode/launch.json` | Add strict JSON configuration named `Run Project Pulse Dashboard`; serve from `${workspaceFolder}/app` using `python3 -m http.server 5500`; open `http://localhost:%s/index.html` so the dashboard appears instead of a directory listing. |
| Orchestrator | Coordination only | Share the page/data/CSS contract, assign file scopes, manage dependencies, review integration, coordinate fixes, and report results. Do not implement the application files. |

## Ordered phases

1. **Agree on the contract.** Before implementation, confirm the `projects` schema and agree that `.dashboard` and `.project-card` are stable hooks. Status and priority must be conveyed by readable labels, not color alone.
2. **Implement in parallel after the contract is set.** Designer creates only `app/styles.css`. Coder creates `app/index.html`, `app/project-data.json`, and `.vscode/launch.json` within those assignments. Coder and Designer coordinate any markup/style contract changes.
3. **Integrate and validate.** After all files are ready, Orchestrator reviews the combined page and requests targeted fixes from the owner if needed.

## Dependencies and parallel-work decisions

- **Contract first:** CSS selectors and JSON field names must be agreed before parallel work so the page, data, and styling integrate.
- **Parallel:** Designer's stylesheet work can run concurrently with Coder's HTML, data, and launch configuration work once the shared contract is agreed; file scopes do not overlap.
- **Sequential:** Integration review and live preview follow implementation. Any change to the agreed selectors or data fields requires coordination and checking all dependent files.
- **Runtime:** Fetching local JSON requires serving over HTTP. Use the launch configuration rather than opening `index.html` from disk.
- **External dependencies:** None expected; avoid adding frameworks or installing packages.

## Risks and edge cases

- Handle a missing or malformed data file, fetch failure, and empty project list without leaving a blank dashboard.
- Status and priority should remain understandable without color; long names, summaries, and activity text should wrap cleanly at narrow widths.
- Ensure launch configuration uses the `app/` working directory and opens `index.html` rather than a directory listing.

## Validation expectations

1. Confirm all four assigned files exist.
2. Parse `app/project-data.json` and `.vscode/launch.json` with `python3 -m json.tool`.
3. Check `app/index.html` contains the exact `Project Pulse` title, references `styles.css` and `project-data.json`, and renders visible `.project-card` cards showing status, `recentActivity`, and priority.
4. Check `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`, with responsive styling, readable contrast, and visible keyboard focus.
5. Check project data has a top-level `projects` array; each entry has the five required fields plus `summary`.
6. Check launch JSON is comment-free, names `Run Project Pulse Dashboard`, serves from `app/`, and opens `http://localhost:%s/index.html`.
7. Run the VS Code launch configuration and verify the browser shows the dashboard/cards, not a directory listing. Check a narrow viewport and, if practical, a data-loading failure. Stop the preview server afterward.
8. Use Step 3 workflow checks as an additional content/configuration check; they do not replace runtime validation.

## Assumptions and open questions

- Use illustrative sample projects because no project dataset or brand system is supplied.
- Include `summary` as an additional field because the brief asks for contributor-friendly summaries, though its enumerated schema lists only five required fields.
- Confirm with Mona whether sample projects should be real or fictional, and whether there are preferred brand colors, status/priority labels, or accessibility targets beyond readable contrast and keyboard-visible focus.

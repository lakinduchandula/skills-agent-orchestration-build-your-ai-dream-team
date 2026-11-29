# Project Pulse implementation plan

## Summary

Build a small static Project Pulse dashboard for contributors. Repository evidence defines
the goal in `.github/project-pulse-brief.md`: the UI must make project name, owner, status,
recent activity, priority or risk, and concise project context easy to scan. The repository
does not currently contain `app/` output or `.vscode/launch.json`; this plan assigns their
creation to the implementation phase.

The implementation will use vanilla HTML, CSS, and JSON. It should work as a static app
served over HTTP, without introducing a package manager or build system not present in the
repository.

## Roles and file ownership

The **Orchestrator** (`.github/agents/orchestrator.agent.md`) coordinates the work, gives
each specialist a single file scope, prevents overlapping edits, resolves integration
issues, and performs final review. It does not implement feature files itself.

The **Designer** (`.github/agents/designer.agent.md`) owns visual and accessibility
decisions and the implementation of `app/styles.css`. It should define the information
hierarchy and polished card treatment using `.dashboard` and `.project-card`, with readable
typography and spacing, border radii, shadows, status and priority affordances, sufficient
contrast, and responsive behavior. The Designer should review markup semantics with the
Coder, but should not edit `app/index.html` or invent or alter project facts in
`app/project-data.json`.

The **Coder** (`.github/agents/coder.agent.md`) owns deterministic implementation:
document structure and rendering in `app/index.html`, the JSON shape and representative
records in `app/project-data.json`, and strict JSON in `.vscode/launch.json`. The Coder
implements the static data-loading/rendering behavior needed to show cards, including the
short contributor-friendly summary required by the brief. The Coder should coordinate the
markup hooks with the Designer and avoid editing `app/styles.css` unless the Orchestrator
explicitly assigns an integration fix. The Coder may add a local launch configuration
because `.github/agents/coder.agent.md` permits runnable-app support.

## Implementation phases

### Phase 1: Establish the data contract and page structure

Create `app/project-data.json` first with a top-level `projects` array. Every project must
include `name`, `owner`, `status`, `recentActivity`, `priority`, and a short,
contributor-friendly `summary`. Use a small set of representative project records whose
values are internally consistent.

Then create `app/index.html` with the exact visible title `Project Pulse`, a reference to
`styles.css`, a reference to `project-data.json`, a dashboard container with the
`dashboard` class, and an accessible project-card rendering target. The page should include
semantic headings and labels, and each generated card should use the `project-card` class.
Rendering should visibly expose the name, owner, summary, status, `recentActivity`, and
priority for every project.

Dependencies: HTML rendering depends on the JSON key names and card-field names; the JSON
data contract is therefore established before the HTML data access is finalized.

### Phase 2: Apply the visual system

Create `app/styles.css` after the HTML structure and CSS hooks are known. The Designer should
define the visual hierarchy for headings, project metadata, status badges, priority cues,
and recent activity. Use a `.dashboard` layout and `.project-card` cards with
`border-radius`, `box-shadow`, clear spacing, readable contrast, and a responsive grid or
flex layout. Define all states with CSS rather than inline styling.

Dependencies: this phase depends on the semantic structure and deterministic hooks in
`app/index.html`. It can begin from a documented selector list while HTML is still in
draft, but final CSS review requires the complete markup.

### Phase 3: Add the preview configuration

Create `.vscode/launch.json` as strict JSON with no comments. It should contain a
configuration named exactly `Run Project Pulse Dashboard`, serve the app from `app/`,
run `python3 -m http.server 5500`, and use `serverReadyAction` with
`http://localhost:%s/index.html` so VS Code opens the dashboard rather than a directory
listing. Set the launch working directory/cwd to `${workspaceFolder}/app` and open
`index.html`.

Dependencies: `.vscode/launch.json` depends on final HTML being named `app/index.html`.
It is independent of CSS and JSON content as long as the app directory contract is stable.

### Phase 4: Integrate and validate

The Orchestrator reviews the combined result for consistency between JSON, markup, CSS, and
launch behavior. Correct integration defects in the owning file, then rerun validation.
The final handoff is outside this planning task and will be created later in
`docs/final-handoff.md`; this plan must not alter that file.

## Parallel and sequential work decisions

Parallel work is allowed only after the shared data and markup contract is agreed:

- The Coder establishes the JSON fields and HTML/CSS hooks first. After those are agreed,
  the Designer can implement `app/styles.css` in parallel with the Coder implementing the
  data rendering in `app/index.html`; neither edits the other's assigned file.
- The Coder can create `.vscode/launch.json` in parallel with CSS once the `app/index.html`
  target and `app/` working directory are fixed.
- The Designer and Coder may independently review accessibility and implementation details,
  but no specialist should edit outside its assigned file scope.

Required sequencing:

1. Brief and existing agent/step evidence -> data contract.
2. Data contract -> HTML field names and data rendering.
3. HTML structure and hooks -> CSS implementation and visual review.
4. Final app files -> launch configuration review and browser preview.
5. Integrated app -> repository validation and handoff.

Although markup and styles have separate owners, CSS depends on stable HTML hooks. Agree on
the hooks before parallel implementation and complete visual review against the integrated
markup; do not have both specialists edit the same file.

## Validation expectations

### Repository validation

Run the discoverable exercise validator:

```bash
bash scripts/validate-exercise.sh
```

Validate strict JSON using the commands already implied by `.github/workflows/3-step.yml`:

```bash
python3 -m json.tool app/project-data.json >/dev/null
python3 -m json.tool .vscode/launch.json >/dev/null
```

The validator and workflows should show/require:

- `app/index.html`, `app/styles.css`, `app/project-data.json`, and
  `.vscode/launch.json` exist.
- `app/index.html` contains `Project Pulse`, references `styles.css` and
  `project-data.json`, uses project cards with `project-card`, and renders status,
  `recentActivity`, priority, and the short project summary.
- `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`,
  `box-shadow`, and a responsive layout.
- `app/project-data.json` has a top-level `projects` array and every project has
  `name`, `owner`, `status`, `recentActivity`, `priority`, and a short `summary`.
- `.vscode/launch.json` is strict JSON and includes the exact name
  `Run Project Pulse Dashboard`, `python3 -m http.server 5500`, an app/ working
  directory, `index.html`, and `http://localhost:%s/index.html`.

### Manual preview validation

Use VS Code Run and Debug, select **Run Project Pulse Dashboard**, and confirm:

1. The server starts with the working directory `app/`.
2. The browser opens `http://localhost:5500/index.html`, not a directory listing.
3. The Project Pulse heading and multiple project cards are visible.
4. Name, owner, summary, status, recent activity, and priority appear for each project.
5. Status and priority have understandable contrast and are not communicated only by
   color.
6. The layout remains readable at desktop and narrow viewport widths.
7. The stop action cleanly stops the preview server.

The GitHub Step 3 workflow is intentionally file/phrase based and does not run the browser
or server, so manual launch preview is still required.

## Edge cases and risks

- Opening `index.html` directly may block local JSON loading in some browser contexts; use
  the launch configuration/HTTP server for the supported preview.
- JSON key spelling and camel casing must remain consistent: `recentActivity`, not a
  renamed variant.
- Empty or malformed project data would leave the dashboard blank or fail rendering; the
  Coder should make the JSON shape explicit and provide a visible, helpful error state for
  load/render failure if simple inline JavaScript is used.
- Avoid mixing CSS hooks with implementation-specific names; `.dashboard` and
  `.project-card` are required repository conventions.
- The launch configuration must target `index.html` explicitly and must not accidentally
  serve repository root.
- No framework, test runner, or lint command is present in the template. Do not add one
  merely to solve the static exercise.

## Open questions and unresolved assumptions

- The brief gives no real project names, owners, counts, status vocabulary, or priority
  levels. The Coder may create representative data for a polished exercise UI; the data
  should be clearly fictional unless repository evidence supplies real values.
- The brief does not require any filtering, sorting, persistence, or API integration.
  These features are outside scope unless the Orchestrator later changes the requirements.
- The preferred visual palette and branding beyond the Project Pulse name are unspecified.
  Designer judgment is appropriate, with accessibility and legibility taking priority.
- The exact browser extension or VS Code launch type is determined by the Coder from the
  local VS Code environment. The plan requires the exact name and command/URL contract;
  it does not prescribe a more specific launch schema than the repository evidence.

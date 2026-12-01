# Project Pulse Implementation Plan

## Summary

Build a small static Project Pulse dashboard for Mona's team. The final app must show multiple project cards with owner, status, recent activity, and priority or risk information in a polished, accessible, responsive layout. It will consist of `app/index.html`, `app/styles.css`, and `app/project-data.json`, plus `.vscode/launch.json` for a **Run Project Pulse Dashboard** preview that serves the `app/` directory and opens `index.html`.

## Ordered implementation phases

1. **Confirm and prepare the dashboard contract**
   - The Orchestrator establishes the desired behavior and file ownership.
   - The Coder confirms the repository is ready for new static app files; no existing app structure is present.
   - The Coder will own creation of `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`.
   - The Designer will own creation of `app/styles.css` and the visual/accessibility specification implemented through that file.
   - The data shape and HTML hooks must be settled before implementation begins.

2. **Define design and data contracts**
   - The Designer defines the dashboard information hierarchy, card anatomy, status and priority treatments, responsive behavior, typography, spacing, focus states, and accessible markup expectations.
   - The Coder defines the static data contract: `app/project-data.json` has a top-level `projects` array, and every item contains `name`, `owner`, `status`, `recentActivity`, and `priority`.
   - This work can run in parallel because they affect separate files, but both must agree on `.dashboard`, `.project-card`, status labels, and card field names before the Coder writes the HTML.

3. **Implement structure and data**
   - The Coder creates `app/project-data.json` with representative projects.
   - The Coder creates `app/index.html` with the exact title `Project Pulse`, a `.dashboard` container, a project-card rendering section, accessible heading structure, and references to `styles.css` and `project-data.json`.
   - The Coder should render each project with the `project-card` class and visibly display status, recent activity, and priority.
   - The Coder should use deterministic JavaScript in `index.html` to fetch the JSON, create cards, and show an explicit error state if loading fails.

4. **Implement and integrate styling**
   - The Designer creates `app/styles.css` and is responsible for the polished visual treatment.
   - Required hooks are `.dashboard` and `.project-card`; cards use visible `border-radius` and `box-shadow` styling, clear status/priority affordances, readable spacing, and a responsive layout.
   - The Designer should avoid changing `app/index.html`, `app/project-data.json`, or `.vscode/launch.json`.
   - The Coder integrates the markup hooks and data fields to match the CSS after the Designer's initial CSS is available.

5. **Create the runnable launch configuration**
   - The Coder creates `.vscode/launch.json` as strict JSON with no comments.
   - Add a launch configuration named exactly `Run Project Pulse Dashboard`.
   - Set `cwd` to `${workspaceFolder}/app` and configure `python3 -m http.server 5500`.
   - Add `serverReadyAction` with `http://localhost:%s/index.html` so VS Code opens the dashboard frontend rather than a directory listing.
   - The launch work depends on `app/` containing `index.html`, but it can be prepared after that file exists.

6. **Integrate and validate**
   - The Orchestrator checks that the HTML, CSS, JSON, and launch configuration agree and that no role exceeded its file assignment.
   - The Coder performs the executable and syntax checks.
   - The Designer reviews the rendered hierarchy, responsive behavior, contrast, badges, and card spacing.
   - Fixes should stay in the owning file: markup/data by Coder, styling by Designer, launch configuration by Coder.

## File assignments

| File | Owner | Responsibility |
| --- | --- | --- |
| `app/index.html` | Coder | Create the document title `Project Pulse`, link `styles.css`, reference/load `project-data.json`, provide accessible structure and `.dashboard`, and render each project as a `.project-card` with status, `recentActivity`, and priority. |
| `app/styles.css` | Designer | Create the dashboard visual system, polished `.dashboard` and `.project-card` styles, status/priority treatments, readable spacing, `border-radius`, `box-shadow`, and responsive behavior. |
| `app/project-data.json` | Coder | Create valid JSON with top-level `projects`; include `name`, `owner`, `status`, `recentActivity`, and `priority` for each project. |
| `.vscode/launch.json` | Coder | Create strict JSON for `Run Project Pulse Dashboard`; serve `app/`, run on port 5500, and open `http://localhost:%s/index.html`. |

## Responsibilities

### Designer

- Lead layout, visual hierarchy, responsive behavior, accessibility, and interaction clarity.
- Define card-level styling and visible differences for status and priority.
- Keep text readable and controls or links keyboard-visible where present.
- Make the first rendered view clearly identifiable as the Project Pulse dashboard.
- Report design decisions and the validation recommendations for browser rendering.

### Coder

- Implement deterministic static markup, JSON data, card rendering behavior, and launch support.
- Use valid HTML and strict JSON.
- Keep JavaScript simple and explicit.
- Provide a useful error state when project data cannot be loaded.
- Create only the assigned application and launch files.

### Orchestrator

- Enforce file ownership and phase ordering.
- Keep data and CSS contracts synchronized.
- Review the integrated result and stop work from overlapping across agent-owned files.

## Dependencies

- `app/index.html` depends on the final field names in `app/project-data.json`.
- `app/styles.css` depends on stable hooks in `app/index.html`: especially `.dashboard` and `.project-card`.
- `.vscode/launch.json` depends on `app/index.html` existing and on the chosen server command and port.
- Final visual integration depends on both the HTML and JSON contracts being complete.
- Launch validation depends on the app files and launch file being complete.

## Parallel and sequential work

### Can run in parallel

- Designer work on `app/styles.css` can begin after the HTML and card hook contract is agreed.
- Coder work on `app/project-data.json` can begin independently once required field names are approved.
- Coder work on `.vscode/launch.json` can be prepared independently after the app directory and launch command are known.

These decisions are safe only because the Designer and Coder initially own distinct files.

### Must run sequentially

- Define the card/data contract before `app/index.html` consumes project fields.
- Create `app/project-data.json` before end-to-end browser rendering can be meaningfully tested.
- Create `app/index.html` before launch validation can confirm `index.html` is opened.
- Finish markup and data contracts before final CSS integration if hooks or field labels change.
- Run integrated validation only after all four assigned files exist.

## Edge cases and risks

- A missing or malformed `project-data.json` should produce a visible, contributor-friendly error state instead of a blank dashboard.
- Status and priority values may vary in text, so CSS should use stable hooks or normalized classes rather than assumptions tied to one exact sample.
- Cards must remain readable on narrow screens and must not overflow horizontally.
- Text contrast, badge contrast, keyboard focus, heading order, and meaningful labels must be preserved.
- JSON fetches can fail when opening `index.html` directly through `file://`; the VS Code launch server is the intended local runtime.
- The launch configuration must use `/app` as its working directory and open `/index.html`, not merely `/app/`.
- A small project count can fit a grid, but the layout should also handle additional cards without breakage.

## Validation expectations

Run the smallest relevant checks for this static app:

1. Verify `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` exist.
2. Parse `app/project-data.json` and confirm it has a top-level `projects` array.
3. Confirm every project includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
4. Confirm `app/index.html` has the exact title `Project Pulse`, links `styles.css`, references or loads `project-data.json`, uses `.project-card` for project cards, and shows status, recent activity, and priority.
5. Confirm `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, and responsive CSS.
6. Parse `.vscode/launch.json` as strict JSON and confirm:
   - name is `Run Project Pulse Dashboard`;
   - `cwd` is `${workspaceFolder}/app`;
   - command is `python3 -m http.server 5500`;
   - `serverReadyAction` opens `http://localhost:%s/index.html`.
7. Launch the VS Code configuration, wait for port 5500, open the dashboard URL, and confirm the browser shows Project Pulse cards rather than a directory listing.
8. Exercise a narrow viewport and check card wrapping, readable spacing, and no horizontal overflow.
9. Review focus states and document structure with a keyboard and accessibility-oriented browser inspection.
10. Stop the preview server after validation.

## Open questions

- Which status and priority vocabulary should be treated as canonical (for example, `Active`, `At Risk`, `Blocked`, `High`, `Medium`)? The plan can implement the vocabulary consistently while allowing additional values.
- The brief requires a short contributor-friendly summary but does not include a `summary` field in the required JSON contract. It should be represented in the UI only if an existing project description field is added; otherwise, the card's recent activity and status should serve as concise context without inventing a data schema.
- No existing design system or brand assets are present, so the implementation should use a clean original visual treatment within the brief rather than copying an external pattern.

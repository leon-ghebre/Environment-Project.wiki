## Naming Conventions
* Variables and functions: camelCase (e.g. `loadAlerts()`, `fmtDate()`, `siteSelector`)
* Constants: UPPER_SNAKE_CASE (e.g. `const API = 'http://...'`, `const MAX_ROWS = 20`)
* CSS class names: kebab-case (e.g. `.filter-box`, `.sev-high`, `.data-table`)
* HTML/CSS/JS files: snake_case (e.g. `alerts.html`, `theme.css`, `theme.js`)

---

## Comment Format
We use JSDoc style comments for JavaScript functions. This mirrors the Google style docstrings used in the backend and ensures that any developer can immediately understand what a function expects and returns without reading the full implementation.

This format also links to our personas — for someone like Lebo Xhosa who relies on the dashboard to make time-critical water safety decisions, a misunderstood function like `loadAlerts()` could display incorrect or stale data at exactly the wrong moment. Clear comments reduce this risk.

Every JavaScript function must have a JSDoc comment. Every HTML file must have a file-level comment at the top.

For functions:
```javascript
/**
 * Brief description of what the function does.
 *
 * @param {type} paramName - Description of the parameter
 * @returns {type} Description of the return value
 */
function exampleFunction(paramName) { ... }
```

For HTML files (top of file, inside an HTML comment):
```html
<!--
  filename.html
  Brief description of the page and its purpose.
  Personas covered: which persona and how this page serves them.
-->
```

For grouping related blocks of code inside a script, use section dividers:
```javascript
/* ── Constants ── */
/* ── Helpers ── */
/* ── Render ── */
/* ── Data loading ── */
/* ── Init ── */
```

---

## Code Style
We use Prettier for automatic formatting to ensure consistent style regardless of who is writing the code, mirroring the use of Black in the backend.

* Indentation: 2 spaces
* Strings: single quotes
* Max line length: 100 characters (consistent with backend)
* One blank line between each major function or HTML section

---

## File Structure
Shared code that is used across multiple pages is extracted into a single file to avoid duplication. Theme variables and switching logic are the primary example — rather than repeating the same CSS variables and `setTheme()` function in every page, they live in dedicated shared files. Page-specific styles are kept inline in each HTML file's `<style>` block. Page-specific JavaScript is kept inline in each HTML file's `<script>` block. Only code that is genuinely shared across multiple pages is extracted into a separate static file.

Shared static files are referenced in templates using Flask's `url_for`:
```html
<link rel="stylesheet" href="{{ url_for('static', filename='css/theme.css') }}" />
<script src="{{ url_for('static', filename='js/theme.js') }}"></script>
```

---

## Linting
We use ESLint to catch issues such as undefined variables, unused variables, and syntax errors before they reach the browser.

Configuration is stored in `.eslintrc.json` at the project root. The recommended ruleset is used as a base.

Developers can run ESLint locally with:
```bash
npm install --save-dev eslint
npx eslint assets/static/js/
```

---

## Development Environment
Frontend files are served directly by Flask and do not require a separate build step or compilation process. No additional devcontainer configuration is needed beyond what the backend already provides — opening the repository in GitHub Codespaces gives developers immediate access to the full project including all frontend templates and static files.

---

## Continuous Integration (CI)
Frontend files do not have an automated test pipeline equivalent to the backend pytest setup, as HTML, CSS and JavaScript are rendered in the browser and do not have a server-side test runner configured for this project.

Frontend code quality is maintained through two manual checks before merging into shared branches:

* Running ESLint locally on any changed JavaScript files to catch undefined variables, unused variables and syntax errors
* Visually verifying pages in the browser across all three theme modes (light, dark, high contrast) after any change to shared files such as `theme.css` or `theme.js`

This complements the backend CI approach — where the backend automates formatting and testing through pre-commit hooks and GitHub Actions, the frontend relies on ESLint checks and browser verification before pull requests are opened.
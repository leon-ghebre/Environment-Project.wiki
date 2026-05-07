Naming Conventions

* Variables and functions: camelCase (e.g. `loadAlerts()`, `fmtDate()`, `siteSelector`)
* Constants: UPPER_SNAKE_CASE (e.g. `const API = 'http://...'`, `const MAX_ROWS = 20`)
* CSS class names: kebab-case (e.g. `.filter-box`, `.sev-high`, `.data-table`)
* HTML/CSS/JS files: snake_case (e.g. `alerts.html`, `theme.css`, `theme.js`)
Comment Format
We use JSDoc style comments for JavaScript functions. This mirrors the Google style docstrings used in the backend and ensures that any developer can immediately understand what a function expects and returns without reading the full implementation.
This format also links to our personas — for someone like Lebo Xhosa who relies on the dashboard to make time-critical water safety decisions, a misunderstood function like `loadAlerts()` could display incorrect or stale data at exactly the wrong moment. Clear comments reduce this risk.
Every JavaScript function must have a JSDoc comment. Every HTML file must have a file-level comment at the top.
For functions:
javascript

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
html

```html
<!--
  filename.html
  Brief description of the page and its purpose.
  Personas covered: which persona and how this page serves them.
-->
```

For grouping related blocks of code inside a script, use section dividers:
javascript

```javascript
/* ── Constants ── */
/* ── Helpers ── */
/* ── Render ── */
/* ── Data loading ── */
/* ── Init ── */
```

Code Style
We use Prettier for automatic formatting to ensure consistent style regardless of who is writing the code, mirroring the use of Black in the backend.

* Indentation: 2 spaces
* Strings: single quotes
* Max line length: 100 characters (consistent with backend)
* One blank line between each major function or HTML section
File Structure
Shared code that is used across multiple pages is extracted into a single file to avoid duplication. Theme variables and switching logic are the primary example — rather than repeating the same CSS variables and `setTheme()` function in every page, they live in dedicated shared files. Page-specific styles are kept inline in each HTML file's `<style>` block. Page-specific JavaScript is kept inline in each HTML file's `<script>` block. Only code that is genuinely shared across multiple pages is extracted into a separate static file.
Linting
We use ESLint to catch issues such as undefined variables, unused variables, and syntax errors before they reach the browser.
Configuration is stored in `.eslintrc.json` at the project root. The recommended ruleset is used as a base.
Developers can run ESLint locally with:
bash

```bash
npx eslint assets/static/js/
```

Accessibility
Because our personas include non-technical users who may rely on high contrast or screen readers, all interactive elements must follow these rules:

* All `<select>`, `<input>` and `<button>` elements must have an `aria-label` or associated `<label>`
* Colour alone must not be the only indicator of meaning — severity labels show both colour and text (e.g. HIGH, MEDIUM)
* The three theme modes (light, dark, high contrast) must be available on every page这样可以吗
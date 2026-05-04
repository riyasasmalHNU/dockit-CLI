# Contribution guide

dockit welcomes contributions — bug fixes, new features, and documentation improvements. Please read this guide before opening a pull request.

---

## Reporting issues

Open an issue on GitHub with the following information:

| Field | What to include |
|---|---|
| Environment | OS, Node.js version, dockit version (`dockit --version`) |
| Steps to reproduce | Minimal reproduction steps or a link to a sample repository |
| Expected behaviour | What you expected to happen |
| Actual behaviour | What actually happened, including full error output |

---

## Contributing to documentation

All documentation lives under `/docs` in the repository as Markdown files. To update or add a page:

1. Fork the repository and create a branch:
   ```bash
   git checkout -b docs/fix-install-guide
   ```

2. Edit the relevant `.md` file under `/docs`.

3. Run an accessibility check on your changes:
   ```bash
   dockit build && dockit check --level AA
   ```

4. Open a pull request with a short description of the change and why it improves the docs.

> **Accessibility requirement:** all documentation contributions must pass `dockit check --level AA`. Pull requests that introduce accessibility regressions will not be merged.

---

## Markdown style guide

To keep the documentation consistent, please follow these conventions:

| Element | Convention |
|---|---|
| Headings | Sentence case only — never Title Case or ALL CAPS |
| Code blocks | Always specify the language (` ```bash `, ` ```yaml `, etc.) |
| Tables | Use for reference data (flags, options, requirements) — not for prose |
| Links | Use relative paths for internal links (`../reference/commands.md`) |
| Notes | Use blockquotes (`>`) for tips, warnings, and important notices |

---

## Code contributions

For non-documentation contributions, please open an issue first to discuss the proposed change before writing code. This avoids wasted effort if the direction does not align with the project roadmap.

---

*Last updated: April 2026*

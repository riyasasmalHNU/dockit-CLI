# Command reference

All commands follow the pattern `dockit [command] [options]`.

---

## dockit build

Converts Markdown source files into a static HTML documentation site.

```bash
dockit build [source] [options]
```

| Flag | Default | Description |
|---|---|---|
| `--out`, `-o` | `./dist` | Output directory for built files |
| `--theme` | `default` | Visual theme: `default`, `minimal`, `high-contrast` |
| `--base-url` | `/` | Base path for deployment (e.g. `/docs/`) |
| `--no-index` | — | Skip auto-generated index page |

**Example:**

```bash
dockit build ./docs --out ./dist --theme high-contrast --base-url /my-project/
```

---

## dockit check

Audits built output against WCAG 2.2 accessibility standards.

```bash
dockit check [target] [options]
```

| Flag | Default | Description |
|---|---|---|
| `--level` | `AA` | WCAG conformance level: `A`, `AA`, or `AAA` |
| `--format` | `terminal` | Report format: `terminal`, `json`, `html` |
| `--fail-on` | `error` | Exit with error on: `error`, `warning`, `notice` |

**Example:**

```bash
dockit check ./dist --level AA --format json > report.json
```

---

## dockit serve

Runs a local development server with hot reload on file change.

```bash
dockit serve [options]
```

| Flag | Default | Description |
|---|---|---|
| `--port`, `-p` | `3000` | Port number for the dev server |
| `--open` | `false` | Auto-open browser on start |

**Example:**

```bash
dockit serve --port 8080 --open
```

---

## dockit migrate

Imports content from external sources into dockit-compatible Markdown.

```bash
dockit migrate [options]
```

| Flag | Description |
|---|---|
| `--from` | Source type: `confluence`, `notion`, `html` |
| `--space` | Confluence space key or Notion workspace ID |
| `--out` | Output directory for migrated Markdown files |

**Example:**

```bash
dockit migrate --from confluence --space ENG --out ./docs
```

---

*Last updated: April 2026*

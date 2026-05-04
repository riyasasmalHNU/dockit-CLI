# Configuration

dockit is zero-config by default. For customisation, create a `dockit.config.yml` file at your project root.

---

## Example configuration

```yaml
# dockit.config.yml

site:
  title: "My Project Docs"
  base_url: "/docs/"
  theme: "default"

build:
  source: "./docs"
  output: "./dist"
  exclude:
    - "drafts/**"

accessibility:
  level: "AA"           # WCAG 2.2 conformance level
  fail_on: "error"      # block builds with a11y errors
  high_contrast: false  # enable high-contrast theme variant

nav:
  auto_generate: true   # build sidebar from folder structure
```

---

## Accessibility configuration options

| Key | Values | Description |
|---|---|---|
| `accessibility.level` | `A` `AA` `AAA` | Minimum WCAG conformance level to enforce |
| `accessibility.fail_on` | `error` `warning` | Which severity blocks a build |
| `accessibility.high_contrast` | `true` `false` | Generate a high-contrast theme alongside the default |
| `accessibility.skip_urls` | string list | URLs to exclude from link-text checks |

> **Tip:** setting `fail_on: warning` is recommended for production documentation to catch all potential accessibility issues before publishing.

---

## Build configuration options

| Key | Default | Description |
|---|---|---|
| `build.source` | `./docs` | Directory containing Markdown source files |
| `build.output` | `./dist` | Directory for built output |
| `build.exclude` | `[]` | Glob patterns for files to exclude from the build |

---

## Site configuration options

| Key | Default | Description |
|---|---|---|
| `site.title` | `""` | Site title shown in the browser tab and header |
| `site.base_url` | `/` | Base path for all generated URLs |
| `site.theme` | `default` | Visual theme: `default`, `minimal`, `high-contrast` |

---

*Last updated: April 2026*

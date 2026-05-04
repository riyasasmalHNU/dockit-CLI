# Quick start

Build and preview your first documentation site in under two minutes.

---

## Step 1 — Create a docs folder

```bash
mkdir my-docs && cd my-docs

# Add your Markdown files
echo "# Hello, dockit" > index.md
```

## Step 2 — Build the site

```bash
dockit build
```

Output is written to `./dist` by default.

## Step 3 — Preview locally

```bash
dockit serve
# Opens http://localhost:3000
```

## Step 4 — Run an accessibility check

```bash
dockit check --level AA
```

Expected output:

```
✓ Heading hierarchy: pass
✓ Colour contrast (4.5:1): pass
✓ Alt text on images: pass
3 checks passed · 0 warnings · 0 errors
```

---

> **Done.** Your docs are live locally. Push the `./dist` folder to GitHub Pages or any static host.

---

## Next steps

- [Command reference](../reference/commands.md)
- [Configuration](../reference/configuration.md)
- [Accessibility standards](../accessibility/standards.md)

---

*Last updated: April 2026*

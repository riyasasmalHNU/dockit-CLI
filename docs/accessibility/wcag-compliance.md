# WCAG compliance checks

The `dockit check` command runs automated tests against a subset of WCAG 2.2 success criteria. This page lists what is tested, what the output looks like, and the limits of automated checking.

---

## Automated checks

| WCAG criterion | Level | What is tested |
|---|---|---|
| 1.1.1 Non-text content | A | All images have a non-empty `alt` attribute |
| 1.3.1 Info and relationships | A | Heading hierarchy is logical (no skipped levels) |
| 1.4.3 Contrast (minimum) | AA | Text has at least 4.5:1 contrast ratio against its background |
| 1.4.11 Non-text contrast | AA | UI components have 3:1 contrast against adjacent colours |
| 2.1.1 Keyboard | A | All interactive elements are keyboard-focusable |
| 2.4.2 Page titled | A | Every page has a descriptive `<title>` element |
| 2.4.6 Headings and labels | AA | Headings describe their section content |
| 3.1.1 Language of page | A | HTML `lang` attribute is set and valid |
| 4.1.2 Name, role, value | A | ARIA roles and labels are valid and present where required |

---

## Sample check output

```
Running dockit check --level AA on ./dist (12 pages)

✓ 1.1.1  Non-text content     — all 24 images have alt text
✓ 1.3.1  Heading hierarchy    — no skipped levels detected
✓ 1.4.3  Contrast             — all text meets 4.5:1 minimum
✗ 2.4.6  Headings and labels  — 2 sections have generic headings ("Overview")
✓ 2.1.1  Keyboard             — all interactive elements reachable
✓ 4.1.2  ARIA                 — no invalid roles found

Result: 8 passed · 0 warnings · 1 error
Build blocked. Fix errors or set fail_on: warning to continue.
```

---

## Limits of automated checking

> **Important:** automated tools cover roughly 30–40% of WCAG 2.2 success criteria.

`dockit check` does not replace:

- Manual review of content clarity and reading level (WCAG 3.1)
- Screen reader testing with NVDA, VoiceOver, or JAWS
- User testing with people with disabilities
- Review of focus order and logical tab sequence in complex layouts

Use automated checks as a first pass and a regression guard, not as a certification of full accessibility.

---

## Exporting a report

To export the check results for review or audit purposes:

```bash
# JSON report
dockit check --level AA --format json > accessibility-report.json

# HTML report
dockit check --level AA --format html > accessibility-report.html
```

---

*Last updated: April 2026*

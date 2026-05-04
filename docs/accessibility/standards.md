# Accessibility standards

dockit is built with accessibility as a core requirement, not an afterthought. This page explains the standards the tool enforces and why they matter.

---

## What is WCAG?

The **Web Content Accessibility Guidelines (WCAG)** are a set of technical standards published by the W3C that define how web content can be made accessible to people with disabilities — including users with visual, auditory, motor, and cognitive impairments.

WCAG 2.2 is the current standard (published October 2023) and forms the basis for legal accessibility requirements across the EU and beyond.

---

## The four WCAG principles

### Perceivable

Information and user interface components must be presentable to users in ways they can perceive. This means providing text alternatives for non-text content, captions for audio, and ensuring content is not conveyed by colour alone.

### Operable

All user interface components and navigation must be operable. This includes full keyboard accessibility, sufficient time for users to interact with content, and avoiding content that could cause seizures.

### Understandable

Information and operation of the interface must be understandable. Content should be readable, predictable, and provide clear error identification and recovery.

### Robust

Content must be robust enough to be reliably interpreted by a wide variety of user agents, including current and future assistive technologies such as screen readers.

---

## Conformance levels

| Level | Requirement | Common use case |
|---|---|---|
| A | Minimum baseline | Internal tooling |
| AA | Standard requirement | Public-facing products, EAA compliance |
| AAA | Highest standard | Government, healthcare, financial services |

---

## European Accessibility Act (EAA)

The **European Accessibility Act** (Directive 2019/882) came into force in June 2025, requiring digital products and services sold in the EU to meet accessibility standards — including developer tools and their documentation.

Key points:

- Applies to products and services placed on the EU market after 28 June 2025
- Requires conformance with EN 301 549, which references WCAG 2.1 Level AA as its web standard
- Covers software, websites, mobile applications, and e-commerce

dockit's built-in `check` command maps directly to EAA-relevant WCAG criteria, making compliance auditing straightforward.

> **Note:** organisations operating in the EU were required to comply with the EAA by 28 June 2025. Running `dockit check --level AA` is a fast way to audit existing documentation.

---

## Further reading

- [WCAG 2.2 (W3C)](https://www.w3.org/TR/WCAG22/)
- [European Accessibility Act — European Commission](https://ec.europa.eu/social/main.jsp?catId=1202)
- [EN 301 549 standard](https://www.etsi.org/deliver/etsi_en/301500_302000/301549/03.02.01_60/en_301549v030201p.pdf)
- [WCAG compliance checks](wcag-compliance.md)

---

*Last updated: April 2026 · References: WCAG 2.2 (W3C), European Accessibility Act 2019/882*

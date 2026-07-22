# Section 508 Documentation Templates

> Ready-to-use, editable Markdown templates for the compliance documentation a
> Section 508 program actually produces — conformance reports, audits,
> remediation plans, test plans, and accessibility statements.

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Standard: Section 508](https://img.shields.io/badge/standard-Section%20508-brightgreen.svg)](https://www.section508.gov/)
[![WCAG 2.1 AA](https://img.shields.io/badge/WCAG-2.1%20AA-brightgreen.svg)](https://www.w3.org/TR/WCAG21/)

---

## About

Project 4 of my Section 508 SME and Compliance Analyst portfolio. These are the
document templates I use to make accessibility work legible to stakeholders —
grounded in real standards (WCAG 2.1, Revised Section 508) and structured so a
team can pick one up and fill it in.

## Templates

| Template | Use it to… |
| --- | --- |
| [Accessibility Conformance Report (ACR/VPAT)](templates/accessibility-conformance-report.md) | Report product conformance against WCAG 2.1 A/AA and Revised Section 508 (VPAT® 2.5 structure) |
| [Accessibility Audit Report](templates/accessibility-audit-report.md) | Document audit scope, methodology, and prioritized findings |
| [Remediation Plan](templates/remediation-plan.md) | Track fixes by severity, owner, and target date to conformance |
| [Manual Test Plan](templates/manual-test-plan.md) | Run the keyboard/AT/low-vision testing automation can't do |
| [Accessibility Statement](templates/accessibility-statement.md) | Publish a public conformance and feedback statement |

## How to use

1. Copy the template you need into your project.
2. Replace every `[bracketed placeholder]`.
3. Delete criteria/sections that don't apply to your product.
4. Keep determinations grounded in actual testing evidence.

These pair naturally with the automated tooling elsewhere in the portfolio:

- [Section 508 Compliance Checker CLI](https://github.com/AngComply/section-508-compliance-checker-cli) — generate the machine-detectable findings that feed the audit report.
- [AWS Section 508 Compliance Template](https://github.com/AngComply/aws-section-508-compliance-template) — schedule ongoing scans that surface regressions to remediate.

## A note on credibility

Automated checks and templates support the process; they do not replace
professional judgment. Conformance determinations require manual testing with
assistive technology by a qualified evaluator. The ACR template follows the
publicly documented VPAT® structure and is not the official ITI document —
the authoritative template lives at
<https://www.itic.org/policy/accessibility/vpat>.

## License

Released under the [MIT License](LICENSE) — use and adapt freely.

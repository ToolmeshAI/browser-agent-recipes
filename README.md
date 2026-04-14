[English](./README.md) | [中文](./README.zh-CN.md)

# browser-agent-recipes

Practical browser-native agent workflows that are easy to demo, easy to adapt, and credible enough to adopt.

This repository is a content-first catalog of repeatable browser-agent tasks. Each recipe is explicit about inputs, outputs, risks, operator handoff, and business value so teams can evaluate real use, not just watch a flashy demo.

## Quick Proof

- Includes concrete recipes for release notes, docs audits, pricing watch, signup checks, support reproduction, invoice collection, marketplace sync, and customer proof harvest.
- Every recipe follows the same operating model: goal, inputs, outputs, workflow, demo, risks, and value.
- Comes with a categorized [Recipe Index](./recipes/README.md) so readers can jump to the right use case quickly.

## Start Here

- Need the fastest overview? Open the [Recipe Index](./recipes/README.md).
- Want a safe first example? Start with [Documentation Audit](./recipes/docs-audit.md).
- Want an obviously operational use case? Try [Vendor Invoice Collection](./recipes/vendor-invoice-collection.md) or [Signup Flow Smoke Test](./recipes/signup-smoke-test.md).

If this kind of browser-agent playbook is useful to your team, star the repo and adapt the closest recipe before inventing a workflow from scratch.

## What makes a good recipe

- It depends on the browser, not hidden APIs.
- It has a clear operator handoff and a clear deliverable.
- It can be shown in a short demo without too much setup.
- It is useful enough that a team could adopt it after the demo.

## Recipe catalog

Need a quicker path through the catalog? Start with the categorized [Recipe Index](./recipes/README.md).

| Recipe | Best for | Main deliverable |
| --- | --- | --- |
| [GitHub Release Assistant](./recipes/github-release.md) | shipping release notes from merged PRs | draft release title and notes |
| [Documentation Audit](./recipes/docs-audit.md) | catching docs drift against product reality | mismatch report with fixes |
| [SaaS Pricing Watch](./recipes/pricing-watch.md) | tracking competitor pricing and packaging changes | structured change brief |
| [Signup Flow Smoke Test](./recipes/signup-smoke-test.md) | checking signup or checkout regressions | pass/fail run log with evidence |
| [Support Ticket Reproduction](./recipes/support-ticket-repro.md) | turning vague customer reports into actionable bugs | reproduction notes and evidence |
| [Vendor Invoice Collection](./recipes/vendor-invoice-collection.md) | downloading invoices from vendor portals | organized invoice bundle and exceptions list |
| [Marketplace Listing Sync Check](./recipes/marketplace-listing-sync.md) | keeping website and marketplace listings aligned | sync gap report |
| [Customer Proof Harvest](./recipes/customer-proof-harvest.md) | collecting proof points from public web sources | citation-ready proof set |

## What each recipe contains

- `Goal`: the task the browser agent is trying to complete
- `When to use`: the operating context and trigger
- `Inputs`: what the operator must supply
- `Outputs`: what the run should produce
- `Workflow`: a practical run outline
- `Demonstration`: how to show the recipe in a short demo
- `Risks and guardrails`: where the workflow can go wrong
- `Why it is valuable`: why a team would keep using it

## How to use this repository

1. Pick a recipe close to your workflow.
2. Replace the sample inputs with your own URLs, accounts, and constraints.
3. Keep the listed guardrails, especially around login state, side effects, and evidence capture.
4. Treat the output section as the minimum bar for a successful run.

## Contribution guidance

Contributions should expand the catalog, improve clarity, or make the recipes easier to execute in real teams. See [CONTRIBUTING.md](./CONTRIBUTING.md), the authoring template in [recipes/TEMPLATE.md](./recipes/TEMPLATE.md), and the issue and PR templates in GitHub's standard contribution flow.

## Repository docs

- [Code of Conduct](./CODE_OF_CONDUCT.md)
- [Security Policy](./SECURITY.md)
- [Release Notes Draft: v0.1.0](./docs/releases/v0.1.0.md)
- [Recipe Index](./recipes/README.md)

## Intended audience

- founders packaging AI workflow demos
- devtools teams exploring browser-native automation
- operations teams dealing with portal-heavy work
- product and growth teams that need evidence, not just clicks

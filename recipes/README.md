# Recipe Index

Use this page when you want to browse by outcome instead of scanning the root catalog table.

## Browse by team or use case

| Category | Recipes | Best when |
| --- | --- | --- |
| Engineering and release | [GitHub Release Assistant](./github-release.md), [Documentation Audit](./docs-audit.md) | engineering or docs teams need launch hygiene, release notes, or drift detection |
| Product QA and support | [Signup Flow Smoke Test](./signup-smoke-test.md), [Support Ticket Reproduction](./support-ticket-repro.md) | a user journey needs a quick browser check or a vague bug report needs evidence |
| Growth and market intelligence | [SaaS Pricing Watch](./pricing-watch.md), [Marketplace Listing Sync Check](./marketplace-listing-sync.md), [Customer Proof Harvest](./customer-proof-harvest.md) | go-to-market teams need competitive context, channel consistency, or citation-ready proof |
| Operations and finance | [Vendor Invoice Collection](./vendor-invoice-collection.md) | repetitive portal work ends in files, statements, or exception logs |

## Browse by deliverable

| If you need... | Start here |
| --- | --- |
| draft release notes tied to merged PRs | [GitHub Release Assistant](./github-release.md) |
| a mismatch report with evidence | [Documentation Audit](./docs-audit.md) |
| a pass or fail run log for a critical user flow | [Signup Flow Smoke Test](./signup-smoke-test.md) |
| reproduction notes for support or engineering | [Support Ticket Reproduction](./support-ticket-repro.md) |
| a pricing or packaging change brief | [SaaS Pricing Watch](./pricing-watch.md) |
| a cross-channel sync gap report | [Marketplace Listing Sync Check](./marketplace-listing-sync.md) |
| a citation-ready proof set | [Customer Proof Harvest](./customer-proof-harvest.md) |
| a downloaded invoice bundle and exceptions list | [Vendor Invoice Collection](./vendor-invoice-collection.md) |

## Choosing a strong recipe

Good recipes in this repository usually:

- depend on real browser navigation rather than hidden APIs
- end with a reviewable artifact, not just a claim that the task finished
- call out the human approval points, side effects, and evidence expectations
- stay demo-friendly while still being realistic enough for real team use

## Writing a new one

Start from [TEMPLATE.md](./TEMPLATE.md), then read [../CONTRIBUTING.md](../CONTRIBUTING.md) before opening a pull request.

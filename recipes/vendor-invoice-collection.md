# Vendor Invoice Collection

## Goal

Collect invoices from vendor portals and return them in a clean batch with exceptions noted.

## When to use

- Finance or operations teams spend time logging into multiple portals just to download monthly paperwork.
- A team needs a browser-native workflow because each vendor portal behaves differently and rarely exposes a reliable API.

## Inputs

- list of vendor portal URLs
- billing period to collect
- login and MFA operating model
- file naming convention or storage destination
- exception rules such as "note missing invoice" or "skip already downloaded files"

## Outputs

- downloaded invoice bundle
- per-vendor status log
- exceptions list for missing or blocked invoices
- notes on portal changes that may break the workflow later

## Workflow

1. Open each vendor portal, navigate to billing history, and locate the requested invoice period.
2. Download available documents using a consistent naming and storage pattern so the batch is immediately usable.
3. When an invoice is missing, gated, or requires extra approval, log the blocker instead of silently skipping it.
4. Capture portal-specific quirks such as pop-up downloads, nested billing tabs, or alternate statement labels.
5. Return the completed bundle together with a status summary and any follow-up items.

## Demonstration

- Use one or two non-destructive vendor portals or mocked internal portals to show navigation variety.
- Show the agent handling at least one straightforward download and one exception path.
- End on the organized bundle plus exception log so the operational value is obvious.

## Risks and guardrails

- Billing portals often involve sensitive financial data, so storage and access controls matter.
- Downloads can be blocked by pop-up settings, stale sessions, or MFA timing.
- The recipe should avoid account changes, payment actions, or profile edits while collecting documents.

## Why it is valuable

Portal-heavy back-office work is a strong fit for browser agents because the task is repetitive, manual, and structured, but still too messy for a single clean integration. This recipe shows a direct path from clicks to an operational deliverable.

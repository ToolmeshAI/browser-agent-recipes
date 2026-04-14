# SaaS Pricing Watch

## Goal

Monitor competitor pricing pages and packaging tables, then summarize meaningful changes.

## When to use

- A product, strategy, or sales team wants early warning on pricing and packaging moves.
- A founder needs a repeatable competitor watch without maintaining custom scrapers for every site.

## Inputs

- list of competitor pricing URLs
- product or segment focus
- prior baseline notes or screenshots
- optional watch rules such as annual discount changes, plan renames, or feature matrix shifts

## Outputs

- structured change brief
- before and after evidence links or screenshots
- notable pricing, packaging, and messaging deltas
- list of pages that could not be verified

## Workflow

1. Open each pricing page and locate plan names, price points, billing toggle behavior, and headline packaging claims.
2. Compare what is visible today against the previous baseline, paying attention to plan splits, removals, and new gating language.
3. Capture exact evidence for meaningful changes rather than paraphrasing from memory.
4. Ignore visual churn that does not change the commercial offer unless the messaging shift is strategically important.
5. Return a concise brief that separates confirmed changes from uncertain observations.

## Demonstration

- Prepare one competitor with an older baseline and one with no changes so the audience sees both positive and negative cases.
- Show the agent navigating pricing tables, annual/monthly toggles, and plan comparison sections.
- End on a brief that a sales or product lead could read in under two minutes.

## Risks and guardrails

- Many pricing pages personalize by region, cookies, or experiment buckets, so locale and session state must be captured.
- Screenshot-only comparison can miss buried terms such as usage caps or fair-use notes further down the page.
- The recipe should report uncertainty instead of overclaiming when a page is dynamically rendered or partially gated.

## Why it is valuable

Pricing pages are high-signal and high-change surfaces. This recipe gives commercial teams a browser-native way to monitor them without turning every site into a brittle scraping project.

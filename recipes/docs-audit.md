# Documentation Audit

## Goal

Check whether product docs, README examples, and release notes still match current UI or API behavior.

## When to use

- A team has shipped several product changes and suspects the docs lag behind the product.
- Support or success teams keep answering the same "the docs say X but I see Y" questions.

## Inputs

- live product URL or staging environment
- README, docs pages, or help center pages
- release notes, changelog entries, or launch claims
- target user journey to verify

## Outputs

- mismatch list with page links
- screenshots or evidence notes
- suggested doc fixes
- severity or confidence tags for each finding

## Workflow

1. Open the source documentation and identify the steps, screenshots, or claims that should match the live product.
2. Navigate the product and verify each claim against the actual UI, labels, settings, or API examples.
3. Capture evidence for mismatches instead of only listing them from memory.
4. Separate true docs drift from expected changes such as experiments, staged rollouts, or plan-specific behavior.
5. Deliver a report that pairs every mismatch with the relevant doc page and a proposed update direction.

## Demonstration

- Use one short product journey such as creating a project, inviting a user, or finding a setting.
- Show the agent switching between the docs page and the live product while collecting evidence.
- End with a compact report so the audience sees that the recipe produces something a docs owner can act on immediately.

## Risks and guardrails

- Staging and production can differ, so the environment must be explicit in the report.
- Role-based access or feature flags can create false positives if the account context is wrong.
- Screenshots may expose internal data, so evidence handling needs the same care as normal QA artifacts.

## Why it is valuable

Docs drift quietly taxes support, onboarding, and trust. This recipe turns a painful periodic review into a structured browser workflow with evidence and clear follow-up.

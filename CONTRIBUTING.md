# Contributing

This repository should read like a public catalog, not a scratchpad.

## What to contribute

- new browser-native recipes with a clear operator payoff
- stronger demonstrations for existing recipes
- sharper risk notes and guardrails
- clearer inputs, outputs, and evidence expectations

## What to avoid

- recipes that mainly call APIs behind the scenes
- vague "assistant" ideas without a concrete deliverable
- workflows that mutate production systems without a safety story
- long theory sections that do not help an operator run the task

## Recipe standard

Use [recipes/TEMPLATE.md](./recipes/TEMPLATE.md). Every recipe should include:

- `Goal`
- `When to use`
- `Inputs`
- `Outputs`
- `Workflow`
- `Demonstration`
- `Risks and guardrails`
- `Why it is valuable`

## Authoring guidelines

- Prefer practical titles over generic ones.
- Write for real operators, not conference audiences.
- Keep inputs explicit enough that someone can run the recipe without guessing.
- Keep outputs concrete enough that someone can judge success.
- Call out side effects, access boundaries, and human approval points.
- Favor tasks that are easy to demo in 3 to 8 minutes.

## Pull request checklist

- The recipe is browser-native.
- The recipe has a real human handoff or deliverable.
- Inputs and outputs are specific.
- Risks include at least one operational and one trust/compliance concern.
- The demonstration section explains what to show live.
- The value section explains why the workflow matters after the demo.

## Issue routing

- Use the recipe proposal template for new recipes or major expansions.
- Use the content issue template for factual fixes, stale links, missing guardrails, or translation mismatches.
- Use the repository improvement template for navigation, release hygiene, metadata, or contributor workflow improvements.
- Do not file unpatched security issues publicly. Use [SECURITY.md](./SECURITY.md) instead.

## Community expectations

Contributors are expected to follow [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md). Keep examples, screenshots, and references free of secrets, customer data, and unsafe workflow advice.

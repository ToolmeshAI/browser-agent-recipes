# Signup Flow Smoke Test

## Goal

Run a lightweight browser check on signup, activation, and first-run flows to catch visible regressions quickly.

## When to use

- A team ships frequent UI changes and wants a high-signal browser check between full QA cycles.
- Growth or product teams need confidence that acquisition funnels still work after launch-day edits.

## Inputs

- entry URL for signup or checkout
- test account strategy and cleanup rules
- expected happy path steps
- environment and browser constraints
- optional forbidden states such as broken redirects, missing emails, or blocked payment pages

## Outputs

- pass or fail run log
- screenshots or notes at important checkpoints
- list of blockers or flaky steps
- operator recommendation on whether the flow is demo-safe or launch-safe

## Workflow

1. Open the entry page and follow the intended signup or checkout journey exactly as a new user would.
2. Record each checkpoint such as form submission, email confirmation, workspace creation, payment step, or first useful page.
3. Stop and capture evidence immediately when the journey breaks, loops, or produces inconsistent state.
4. Distinguish hard failures from flaky behavior, temporary third-party issues, or environment-specific problems.
5. Return a concise run log with evidence and a clear go or no-go recommendation.

## Demonstration

- Use a disposable environment or safe test account so the audience can see the full path without cleanup risk.
- Narrate the expected milestones before the agent begins, then show the actual results checkpoint by checkpoint.
- End on the run log, not just the final page, so the audience sees the recipe as QA infrastructure rather than a single click path.

## Risks and guardrails

- Signup flows often trigger emails, billing events, or account creation, so test isolation matters.
- Third-party CAPTCHA, payment, or email vendors can fail independently of the product being tested.
- Repeated runs can pollute analytics or create noisy test data if cleanup is not defined.

## Why it is valuable

This recipe covers a business-critical surface with visible evidence and minimal setup. It is useful both as a demo and as a real operational check before launches, campaigns, or executive demos.

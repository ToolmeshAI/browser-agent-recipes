# Support Ticket Reproduction

## Goal

Turn a vague customer complaint into a reproducible browser workflow with evidence and next steps.

## When to use

- Support or success teams receive reports that are too incomplete for engineering to act on.
- A triage owner needs to separate genuine bugs from account setup, permissions, or misunderstanding.

## Inputs

- ticket text or case summary
- affected account, environment, or role information
- expected behavior if known
- safe reproduction constraints
- optional prior screenshots, logs, or customer video

## Outputs

- reproduction status
- attempted step sequence
- screenshots or clips from the failing path
- hypotheses, unknowns, and suggested handoff destination

## Workflow

1. Read the ticket carefully and extract the user intent, claimed failure point, and account context.
2. Recreate the relevant browser path using the closest safe environment and role setup.
3. Keep a strict log of what was tried so the run is useful even when the issue cannot be reproduced.
4. Capture evidence at the exact point of failure or ambiguity, including confusing UX that may explain the report.
5. Return a triage artifact that engineering, support, or success can use without redoing the same browser work.

## Demonstration

- Choose a ticket with enough ambiguity to show reasoning, not just scripted clicking.
- Show the agent translating a messy support message into a concrete sequence of attempted steps.
- End with a reproduction summary that clearly says reproduced, not reproduced, or needs more information.

## Risks and guardrails

- Customer tickets often contain sensitive data, so evidence capture and sharing should be tightly scoped.
- It is easy to "succeed" on the wrong account or role, which creates false negatives.
- The recipe should never mutate customer state in production beyond clearly approved safe actions.

## Why it is valuable

Support-to-engineering handoff is one of the most expensive forms of browser work because humans repeat the same reproduction steps. This recipe turns that repetition into a traceable, reusable artifact.

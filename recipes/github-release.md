# GitHub Release Assistant

## Goal

Turn merged pull requests, labels, and milestones into a clean release draft flow.

## When to use

- A repository has shipped enough merged work that release notes are now manual and inconsistent.
- A team wants a lightweight release manager workflow without building a full changelog system.

## Inputs

- repository URL
- milestone, release branch, or target tag
- merged pull requests in scope
- label conventions for grouping changes
- optional release theme or launch narrative

## Outputs

- release title draft
- grouped release note bullets
- pull request citation list
- optional discussion or announcement draft

## Workflow

1. Open the repository, filter merged pull requests by milestone, tag window, or branch rules, and collect candidate changes.
2. Read titles, labels, and short PR context to cluster work into themes such as fixes, improvements, platform changes, or breaking changes.
3. Flag ambiguous pull requests for human review instead of guessing the release narrative.
4. Draft release notes in a structure that is ready to paste into GitHub Releases or an internal launch doc.
5. Return the notes together with a source list so the operator can verify every claim before publishing.

## Demonstration

- Start from a milestone or merged PR search that already has enough activity to look realistic.
- Show the agent moving from noisy GitHub lists into a release draft with grouped sections.
- End on the drafted release notes and a short review checklist so the audience sees both automation and control.

## Risks and guardrails

- Labels and titles can be inconsistent, so the recipe should preserve links back to source pull requests.
- Private or security-sensitive changes should be reviewed by a human before being included in public notes.
- Repositories with multiple release trains need an explicit scope filter or the draft will mix unrelated work.

## Why it is valuable

Release preparation is repetitive, visible, and easy to verify. That makes it a strong browser-agent workflow for engineering teams that want faster launch hygiene without losing editorial control.

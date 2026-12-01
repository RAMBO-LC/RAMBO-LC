# Shared Brain

**Local-first developer tooling** · Electron · React · TypeScript · Markdown

A reviewer joining a task needs the decisions behind the code. Shared Brain lets a team keep those decisions in ordinary Markdown files and compile a cited context packet for the agent doing the review.


```mermaid
flowchart LR
  A[Markdown vault] --> B[Role and task retrieval]
  B --> C[Budgeted context packet]
  C --> D[Citations for review]
```

## Inside an invitation review

1. Select the reviewer role and ask how invitation expiry should behave.
2. The compiler gathers the role’s instructions, ranks matching passages and follows links to relevant decisions within a byte budget.
3. Inspect the cited passages before copying the packet. After sending it, mark it as sent so the next packet can account for context the reviewer already has.

## Engineering decisions

The desktop interface and CLI share one compiler. Role inheritance lets a team maintain common instructions in one place. A vault linter catches broken links and inheritance cycles, and the compiler excludes expired or superseded decisions. The vault stays on disk so the team can review memory changes in Git.

[Back to projects](../../README.md#selected-work)

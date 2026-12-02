---
description: Name sessions after the work item or PR they work on
globs: "**/*"
alwaysApply: true
---

# Session names

In Claude desktop and other clients that name sessions, give every session a title that says what
it works on. Set it with the client's session-title tool as soon as the work item or PR is known.

The same format holds on every tracker and host: Azure Boards and Azure Repos, GitHub issues,
Projects and pull requests, Bitbucket, Jira.

- **Work item or issue:** `#NNN, <recap>`, with the tracker's own number: an Azure Boards work item
  (`#133, BankID sign-in through Idura`), a GitHub issue or a GitHub Projects item that is an issue
  (`#42, Add dark mode toggle`). A tracker with keys keeps the key: `PROJ-123, <recap>` for Jira.
- **Pull request:** `PR NNN, <recap>` (no `#`), with the host's PR number: Azure Repos
  (`PR 156, Fix btree_gist review comments`), GitHub or Bitbucket (`PR 87, Review login refactor`).
- **Neither:** the recap alone, e.g. `Session naming rule`
- **Both:** the PR wins. A session that starts on `#133` and opens PR 147 is renamed
  `PR 147, <recap>`.
- **Recap:** what the session does, not the ticket's full title. English, sentence case, about 40
  characters at most.
- Rename the session when its work moves to another work item or PR.

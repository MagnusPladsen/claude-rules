---
description: How to write comments posted on pull requests
globs: "**/*"
alwaysApply: false
---

# PR Comments

Applies to every comment posted on a pull request: reviews, findings, design notes, replies.

- Short, concise and easy to read. Write like a teammate, not a report: no preamble, no summary
  of the PR, no praise filler, no "Great work!", no restating what the reviewer can see in the diff.
- A finding about a specific line of code goes as an inline comment on that line, one per finding.
  Everything else is collected in one general comment, grouped under short headings (Should fix,
  Nits).
- Keep the number of comments per round low: inline only for findings that need their line, and
  small related ones (nits in the same file) merged into one comment.
- One line per finding: the file or symbol first, then what is wrong and the fix.
- Name specifics: file, symbol, ticket. Never "some places" or "a few things".
- No emoji, no bold walls, no long quoted code. A short `code` reference is enough.
- Ask before posting a comment the user did not ask for.

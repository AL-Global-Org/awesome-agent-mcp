# Contributing

Thanks for helping keep this list useful. A pull request adds or fixes one server (or a few in the same category).

## What gets in

A server is listed only if all of these are true on the day of the PR:

1. **It is official or well maintained.** Published by the vendor of the service, or a community project with recent commits and an open issue tracker that gets answered. Archived repositories are not listed.
2. **It exists.** The link opens, and the package (npm, PyPI, container image) or the remote URL is the one the maintainer publishes. For a remote URL, it answers with a normal MCP or OAuth response (for example HTTP 401 with a `WWW-Authenticate` header), not a 404.
3. **The install command comes from the maintainer's README or docs.** Link that page in the PR. Do not invent flags.
4. **It works in more than one client.** Entries use only the formats documented for Claude Code, Codex, Cursor, OpenCode, Gemini CLI, VS Code/Copilot and Windsurf. If a format is not documented, leave that client out rather than guessing.
5. **No secrets.** Use `YOUR_...` placeholders. A PR that contains a real key or token will be closed, and the key should be revoked.

## Entry format

Add a row to the category table and a `<details>` block with the install snippets, copying an existing entry. Each row has: name linked to the project or docs, one sentence on what it does (your own words, not the marketing line), who maintains it, and transport and auth.

Keep descriptions neutral. No rankings, no "best", no unverifiable numbers.

## Not accepted

- Servers that only wrap a closed paid API without being published by that vendor.
- Duplicates of a server already listed.
- Self-promotion without a working, documented MCP server behind it.

## Removing entries

If a server is archived, stops answering, or changes its install command, open a PR or an issue. We remove entries we can no longer verify.

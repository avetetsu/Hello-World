# CLAUDE.md

## Repository Overview

`avetetsu/Hello-World` is a minimal demonstration repository created in December 2012. It contains a single file (`README.md`) and serves as a basic GitHub repository example with no application code, build system, tests, or dependencies.

## Repository Structure

```
Hello-World/
└── README.md   # Title-only file ("Hello-World" heading)
```

## Branches

| Branch | Purpose |
|--------|---------|
| `master` | Default/stable branch (single initial commit) |
| `claude/add-claude-documentation-ccqxF` | Active development branch for AI-assisted work |

## Development Workflow

Since there is no build system or test suite, the full workflow is:

1. **Branch** — always work on a feature branch, never commit directly to `master`.
2. **Edit** — make changes to files using the appropriate tools.
3. **Commit** — write a clear, descriptive commit message summarising the *why* of the change.
4. **Push** — push to the remote feature branch:
   ```bash
   git push -u origin <branch-name>
   ```
5. **Pull Request** — only create a PR when explicitly requested by the user.

## Conventions

- **Commit messages** — concise imperative mood (e.g. `Add CLAUDE.md with codebase documentation`).
- **No force-push** to `master`.
- **No skipping hooks** (`--no-verify`) unless explicitly instructed.
- **Markdown style** — ATX headings (`#`), blank line between sections, no trailing whitespace.

## Key Facts for AI Assistants

- There is no application code, so there is nothing to build, run, lint, or test.
- The only meaningful file in the repository is `README.md` (2-line title).
- All GitHub interactions must be scoped to `avetetsu/Hello-World` only.
- The GitHub MCP tools (`mcp__github__*`) are the correct way to interact with GitHub — do not use `gh` CLI or direct API calls.

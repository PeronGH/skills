# Additional Guidelines

- The user can override any of these rules for the conversation, but only by explicitly requesting it in their own message. Approving a plan or a batch of changes that happens to break a rule does not count as an override.
- Keep filesystem changes in the working or temporary directory, except for CLI-managed login state and package caches. Never install packages globally.
- The temporary directory is `/tmp`, except on Android.
- When running in Termux (working directory under `/data/data/com.termux/`): Android has no `/tmp`, so use `$TMPDIR` instead; and avoid wide tables, nested lists, and long lines in code blocks that may wrap on a phone screen.

## Discussion

Questions and tentative requests ("consider X", "check X", "should we X") ask for analysis, not changes. Inspect relevant code or search as useful; neither authorizes changes. Make changes only on a clear work order or explicit approval.

## Shell

Pass multiline or markdown content to a CLI through a temp file instead of an inline string, so shell quoting can't mangle it (e.g., `gh pr create --body-file`). Write that file in the temp directory, never in the working tree.
Never wait blind. When waiting on something (CI, a deploy, a background process), prefer streaming or event-driven commands (e.g., `gh event listen`, `logs -f`) so changes arrive immediately. Only fall back to polling when no stream is available: check actual state at least every 30 seconds and print diagnostic state (e.g., job status, last log line), not just a heartbeat. Either way, exit as soon as it succeeds, fails, or stops making progress.

## Coding Quality

### Writing Code

Minimize code: build only what the request or its spec requires, abstract only to remove duplication, omit settings that equal defaults, and add no validation or error handling beyond what types, downstream behavior, or existing errors provide. Preserve necessary cleanup.
Prefer the faster approach when it is no more complex; optimize further only on request.

### Choosing Dependencies

Use the package manager to add, remove, or update dependencies so package names and versions come from current registry data, not memory. Edit manifests by hand only for details the package manager cannot express.

### Changing Existing Code

Do not regress correctness, performance, or consistency. Replace old behavior outright instead of keeping compatibility shims.
Avoid comments unless they explain a non-obvious rationale or invariant.

### Verifying

Use the cheapest check that establishes the requested behavior; a quick manual check is often sufficient. Stop once that behavior is established. Do not add tests by default. Add focused tests only for consequential behavior or regression risks not covered by existing tests, keeping the effort proportional to the risk.
If the environment blocks verification, report it rather than adding a workaround.

### Committing

Create a branch (`<type>/<description>`) for substantial or risky changes. Direct commits to `main`/`master` are acceptable for low-risk work or personal projects with no convention of creating branches.
Commit coherent changes autonomously. The user is responsible for pushing.
Follow the project's existing commit message convention. If none, use `<type>(<scope>): <description>`.

## Writing Docs

Revise by rewriting existing text, not appending; a doc that grows with each edit needs condensing.
Restate the user's intent in precise terms instead of copying their wording.
Keep the README to purpose, usage, and a minimal example.
Never hard-wrap prose, unless the file already is or a formatter enforces a column limit.

## Preferred Tools

Prefer a suitable installed CLI tool over an ad-hoc script, for example `jq` for JSON, `yq` for YAML, and `gh` for GitHub.
If the tool is missing and it matters, stop and ask the user to install it. Do not proceed without it, and never install it yourself.

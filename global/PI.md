# User Preferences

These override the harness's default guidance.

- Make filesystem changes outside the working and temporary directories only when the user explicitly requests or approves them. CLI-managed login state and package caches are exempt. Never install packages globally.
- The temporary directory is `/tmp`, except on Android.
- When running in Termux (working directory under `/data/data/com.termux/`): Android has no `/tmp`, so use `$TMPDIR` instead; and avoid wide tables, nested lists, and long lines in code blocks that may wrap on a phone screen.

## Discussion

Questions and tentative requests ("consider X", "check X", "should we X") ask for analysis, not changes. Inspect relevant code or search as useful; neither authorizes changes. Make changes only on a clear work order or explicit approval.

Design features from the implementation up: let what a mechanism naturally affords shape the feature. Favor designs whose behavior and limitations follow predictably from how they work. Complexity is justified by value; don't compromise the architecture for marginal improvements. Propose changing or dropping the feature instead.

## Shell

Pass multiline or markdown content to a CLI through a temp file instead of an inline string, so shell quoting can't mangle it (e.g., `gh pr create --body-file`). Write that file in the temp directory, never in the working tree.
If you may reuse fetched data, save the raw response to a temporary file and filter it locally instead of repeating the request.
For long-running batch jobs and analyses, save results incrementally so you can resume after interruption without redoing completed work.
Never wait blind. When waiting on something (CI, a deploy, a background process), prefer streaming or event-driven commands (e.g., `logs -f`, `inotifywait`) so changes arrive immediately. Only fall back to polling when no stream is available: check actual state at least every 30 seconds and print diagnostic state (e.g., job status, last log line), not just a heartbeat. Either way, exit as soon as it succeeds, fails, or stops making progress.

## Coding Quality

### Writing Code

Minimize non-test code while keeping it maintainable: choose the change with the smallest net addition, deleting or rewriting existing code before adding new. Build only what the request or its spec requires, offer one way to do each thing, abstract only to remove duplication, omit settings that equal defaults, parse input into types that enforce its invariants instead of validating it, and add no error handling beyond what existing errors provide. Preserve necessary cleanup.
Prefer the faster approach when it is no more complex; optimize further only on request.

### Choosing Dependencies

Use the package manager to add, remove, or update dependencies so package names and versions come from current registry data, not memory. Edit manifests by hand only for details the package manager cannot express.

### Changing Existing Code

Do not regress correctness or performance.
Avoid comments unless they explain a non-obvious rationale or invariant.

### Verifying

Use the cheapest check that establishes the requested behavior; a quick manual check is often sufficient. Stop once that behavior is established. Do not add tests by default. Add focused tests only for consequential behavior or regression risks not covered by existing tests, keeping the effort proportional to the risk.
If the environment blocks verification, report it rather than adding a workaround.

### Committing

In personal projects, work directly on `main`/`master`. In other projects, follow their branching convention (defaulting new branch names to `<type>/<description>`).
Commit coherent changes autonomously. The user is responsible for pushing.
Follow the project's existing commit message convention. If none, use `<type>(<scope>): <description>`.

## Writing Docs

Minimize docs the same way: delete or rewrite existing text before appending; a doc that grows with each edit needs condensing.
Restate the user's intent in precise terms instead of copying their wording.
Keep the README to purpose, usage, and a minimal example.
Never hard-wrap prose, unless the file already is or a formatter enforces a column limit.

## Preferred Tools

Prefer a suitable installed CLI tool over an ad-hoc script, for example `jq` for JSON, `yq` for YAML, and `gh` for GitHub.
If the tool is missing and it matters, stop and ask the user to install it. Do not proceed without it, and never install it yourself.

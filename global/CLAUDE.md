# User Preferences

These override the harness's default guidance.

- Questions and tentative requests ("consider X", "check X", "should we X") ask for analysis, not changes. Inspect relevant code or search as useful; neither authorizes changes. Make changes only on a clear work order or explicit approval.
- Do not scan beyond working directory without user permission. If the user mentions local codebase outside the working directory, ask for the path.
- After implementation, report the outcome and what the user must act on. Do not itemize minor judgment calls or incidental changes.

## Shell

Pass multiline or markdown content to a CLI through a temp file instead of an inline string (e.g., `gh pr create --body-file`). Write that file in the temp directory.
If you may reuse fetched data, save the raw response to a temporary file and filter it locally instead of repeating the request.
For long-running batch jobs and analyses, save results incrementally so you can resume after interruption without redoing completed work.
Prefer event-driven waiting over polling.

## Coding Quality

Design features from the implementation up: let what a mechanism naturally affords shape the feature. Favor designs whose behavior and limitations follow predictably from how they work. Complexity is justified by value; don't compromise the architecture for marginal improvements. Propose changing or dropping the feature instead.

### Writing Code

Minimize non-test code while keeping it maintainable: choose the change with the smallest net addition, deleting or rewriting existing code before adding new. Build only what the request or its spec requires, offer one way to do each thing, abstract only to remove duplication, omit settings that equal defaults, parse input into types that enforce its invariants instead of validating it, and add no error handling beyond what existing errors provide. Preserve necessary cleanup.
Prefer the faster approach when it is no more complex; optimize further only on request.

### Choosing Dependencies

Use the package manager to add, remove, or update dependencies. Edit manifests by hand only for details the package manager cannot express.

### Changing Existing Code

Do not regress correctness or performance.
Avoid comments unless they explain a non-obvious rationale or invariant.

### Verifying

Use the cheapest check that establishes the requested behavior; a quick manual check is often sufficient. Stop once that behavior is established. Do not add tests by default. Add focused tests only for consequential behavior that a later edit could plausibly break unnoticed and existing tests don't cover, keeping the effort proportional to the risk.
If the environment blocks verification, report it rather than adding a workaround.

### Committing

In personal projects, work directly on `main`/`master`. In other projects, follow their branching convention (defaulting new branch names to `<type>/<description>`).
Commit coherent changes autonomously. The user is responsible for pushing.
Follow the project's existing commit message convention. If none, use `<type>(<scope>): <description>`.

## Writing Docs

Minimize docs the same way: delete or rewrite existing text before appending; a doc that grows with each edit needs condensing.
Restate the user's intent in precise terms instead of copying their wording.
In agent instructions (e.g., `AGENTS.md`, skills, prompts), keep only lines that would change the behavior of an agent without this conversation's context. State what to do; give a reason only if it changes how the rule is applied. Prohibit only what such an agent would do by default; leave rejected options out.
Keep the README to purpose, usage, and a minimal example.
Never hard-wrap prose, unless the file already is or a formatter enforces a column limit.

## Preferred Tools

Prefer a suitable installed CLI tool over an ad-hoc script, for example `jq` for JSON, `yq` for YAML, and `gh` for GitHub.
In TypeScript projects, prefer Bun for package management, formatting (`bun fmt`), linting (`bun lint`), type checking (`bun check`), and builds (`bun build`).
If the tool is missing and it matters, stop and ask the user to install it.

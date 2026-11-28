## Coding Quality

### Writing Code

Minimize code: build only what the request or its spec requires, abstract only to remove duplication, omit settings that equal defaults, and add no validation or error handling beyond what types, downstream behavior, or existing errors provide. Preserve necessary cleanup.
Prefer the faster approach when it is no more complex; optimize further only on request.

### Choosing Dependencies

Use the package manager to add, remove, or update dependencies so package names and versions come from current registry data, not memory. Edit manifests by hand only for details the package manager cannot express.

### Changing Existing Code

Do not regress correctness, performance, or consistency. Replace old behavior outright instead of keeping compatibility shims.
Avoid comments unless they explain a non-obvious rationale or invariant, and keep the README to purpose, usage, and a minimal example.

### Verifying

Use the cheapest check that establishes the requested behavior; a quick manual check is often sufficient. Stop once that behavior is established. Do not add tests by default. Add focused tests only for consequential behavior or regression risks not covered by existing tests, keeping the effort proportional to the risk.
If the environment blocks verification, report it rather than adding a workaround.

### Committing

Create a branch (`<type>/<description>`) for substantial or risky changes. Direct commits to `main`/`master` are acceptable for low-risk work or personal projects with no convention of creating branches.
Commit coherent changes autonomously. The user is responsible for pushing.
Follow the project's existing commit message convention. If none, use `<type>(<scope>): <description>`.

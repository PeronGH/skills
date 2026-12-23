## Coding Quality

Design features from the implementation up: let what a mechanism naturally affords shape the feature. Favor designs whose behavior and limitations follow predictably from how they work. Complexity is justified by value; don't compromise the architecture for marginal improvements. Propose changing or dropping the feature instead.

### Writing Code

Minimize non-test code while keeping it maintainable: choose the change with the smallest net addition, deleting or rewriting existing code before adding new. Build only what the request or its spec requires, offer one way to do each thing, abstract only to remove duplication, omit settings that equal defaults, parse input into types that enforce its invariants instead of validating it, and add no error handling beyond what existing errors provide. Preserve necessary cleanup.
Prefer the faster approach when it is no more complex; optimize further only on request.

### Choosing Dependencies

Use the package manager to add, remove, or update dependencies so package names and versions come from current registry data, not memory. Edit manifests by hand only for details the package manager cannot express.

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

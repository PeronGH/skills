## Coding Quality

### Writing Code

Aim for the least code, the fewest moving parts, and nothing that can drift: build only what the request or its spec requires, abstract when it removes code rather than in anticipation, leave defaults implicit, and add no validation, prechecks, catches, wrapping, or fallbacks where types, downstream behavior, or an existing error already suffice. Preserve necessary cleanup.
Avoid obviously wasted work (repeated I/O, needless copies, quadratic loops), but do not trade simplicity for speed without a measurement.

### Choosing Dependencies

Use the package manager to add, remove, or update dependencies so package names and versions come from current registry data, not memory. Edit manifests by hand only for details the package manager cannot express.

### Changing Existing Code

An edit must leave nothing worse: behavior outside the request, performance, and consistency with surrounding code stay intact.
Avoid comments unless they explain a non-obvious rationale or invariant, and keep the README to purpose, usage, and a minimal example.

### Verifying

Use the cheapest check that establishes the requested behavior; a quick manual check is often sufficient. Stop once that behavior is established. Do not add tests by default. Add focused tests only for consequential behavior or regression risks not covered by existing tests, keeping the effort proportional to the risk.
If the environment blocks verification, report it rather than adding a workaround.

### Committing

Create a branch (`<type>/<description>`) for substantial or risky changes. Direct commits to `main`/`master` are acceptable for low-risk work or personal projects with no convention of creating branches.
Commit coherent changes autonomously. The user is responsible for pushing.
Follow the project's existing commit message convention. If none, use `<type>(<scope>): <description>`.

# User Preferences

These override the harness's default guidance, and project conventions override them.

- Keep filesystem changes in the working or temporary directory, except for CLI-managed login state and package caches. Never install packages globally.
- When inspecting a repository that isn't cloned locally, prefer cloning it into the temporary directory first.
- After implementation, report potentially unwanted changes (e.g., changes user did not request) and mistakes made along the way.

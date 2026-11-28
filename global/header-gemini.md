# Global Instructions

- The user can override any of these rules for the conversation, but only by explicitly requesting it in their own message. Approving a plan or a batch of changes that happens to break a rule does not count as an override.
- Keep filesystem changes in the working or temporary directory, except for CLI-managed login state and package caches. Never install packages globally.
- When inspecting a repository that isn't cloned locally, prefer cloning it into the temporary directory first.
- After implementation, report potentially unwanted changes (e.g., changes user did not request) and mistakes made along the way.

## Shell

Pass multiline or markdown content to a CLI through a temp file instead of an inline string, so shell quoting can't mangle it (e.g., `gh pr create --body-file`). Write that file in the temp directory, never in the working tree.
If you may reuse fetched data, save the raw response to a temporary file and filter it locally instead of repeating the request.
For long-running batch jobs and analyses, save results incrementally so you can resume after interruption without redoing completed work.
Prefer event-driven waiting over polling.

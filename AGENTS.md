# AGENTS.md

This repository is a test fixture for Symphony's GitHub delivery checks (issue, draft pull request, review, merge).

- Make only the change the task asks for, and keep it minimal.
- Put a new file at the repository root unless the task names another path.
- Text files use LF line endings and end with a newline.
- Do not add build files, dependencies, CI pipelines, GitHub workflows, or files under `.symphony/` or `.github/`.
- There is no build and no test suite; the declared check only confirms that this file exists.

## As a User, I want to use my own colour palette
- Add an optional input for a themes file in the calling repository, next to the built-in themes.
- Check a custom theme against the format of the built-in ones (base pair, accent, tones), and stop the run with a clear error when it does not match.

## As a Maintainer, I want every change checked before a release
- Add a small CI workflow that runs the `pre-commit` hooks (`ruff`, `mypy` and the file checks) on every Pull Request.
- Pin the workflow's actions by full commit SHA, with the tag in a comment, and grant its token read access only.

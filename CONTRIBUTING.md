# Contributing

Issues and pull requests are welcome on any repo in this org.

- **Bug in a skill's behaviour?** Include the prompt you gave and what Claude did. A failing eval case in `evals/` (the `claude plugin eval` layout) is the most useful form.
- **Run the tests** before opening a PR. Each repo's README says how. Python scripts use the standard library only.
- **Keep examples generic.** Eval fixtures and docs use made-up sites and data, never real clients or products.
- **Commits** are one short imperative sentence, capitalised, no `feat:`-style prefixes.
- **Don't bump versions** in `.claude-plugin/plugin.json`; that happens at release.

By contributing you agree your work is licensed under GPL-3.0, like the rest of the repo.

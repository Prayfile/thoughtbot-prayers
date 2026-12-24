## thoughtbot bash

- These thoughtbot guidelines apply when the project follows thoughtbot style;
- Do not rewrite existing code only to match this guide;
- Do not violate a guideline without a reason a teammate can accept;
- Prefer `${var,,}` and `${var^^}` over `tr` for changing case;
- Prefer `${var//from/to}` over `sed` for simple string replacements;
- Prefer `[[` over `test` or `[`;
- Prefer process substitution over a pipe in `while read` loops;
- Use `((` or `let`, not `$((` when you don't need the result;

Related: procedures, examples, and source rationale live in the `thoughtbot-bash` skill.

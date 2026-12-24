## thoughtbot general

- These thoughtbot guidelines apply when the project follows thoughtbot style;
- Do not rewrite existing code only to match this guide;
- Do not violate a guideline without a reason a teammate can accept;
- These are not to be blindly followed; strive to understand these and ask when in doubt;
- Don't duplicate the functionality of a built-in library;
- Don't swallow exceptions or "fail silently.";
- Don't write code that guesses at future functionality;
- Exceptions should be exceptional;
- Keep the code simple;
- Break long lines after 80 characters;
- Delete trailing spaces;
- Don't misspell;
- Use Unix-style line endings (`\n`);
- Use spaces around operators, except for unary operators, such as `!`;
- Avoid abbreviations;
- Avoid object types in names (`user_array`, `email_method` `CalculatorClass`, `ReportModule`);
- Prefer naming classes after domain concepts rather than patterns they implement (e.g. `Guest` vs `NullUser`, `CachedRequest` vs `RequestDecorator`);
- Name the enumeration parameter the singular of the collection (`users.each { |user| greet(user) }`);
- Name variables, methods, and classes to reveal intent. This includes documentation and examples (e.g. don't use `foo`, `bar`, `baz` in examples);
- Treat acronyms as words in names (`XmlHttpRequest` not `XMLHTTPRequest`), even if the acronym is the entire name (`class Html` not `class HTML`);
- Order methods so that caller methods are earlier in the file than the methods they call;
- Order methods so that methods are as close as possible to other methods they call;

Related: procedures, examples, and source rationale live in the `thoughtbot-general` skill.

## thoughtbot relational databases

- These thoughtbot guidelines apply when the project follows thoughtbot style;
- Do not rewrite existing code only to match this guide;
- Do not violate a guideline without a reason a teammate can accept;
- Index foreign keys;
- Constrain most columns as `NOT NULL`;
- In a SQL view, only select columns you need (i.e., avoid `SELECT table.*`);
- Use an `ORDER BY` clause on queries where the results will be displayed to a user, as queries without one may return results in a changing, arbitrary order;

Related: procedures, examples, and source rationale live in the `thoughtbot-relational-databases` skill.

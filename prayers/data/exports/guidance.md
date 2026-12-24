## thoughtbot data

- These thoughtbot guidelines apply when the project follows thoughtbot style;
- Do not rewrite existing code only to match this guide;
- Do not violate a guideline without a reason a teammate can accept;
- Avoid automatic retries for non-idempotent operations;
- Use at least once delivery with idempotent operations;
- Use at most once delivery with non-idempotent operations;
- Use stream processing for data which is not guaranteed to fit into memory;
- Avoid storing messages with different schemas in the same topic or queue;
- Keep messages as small as possible;
- Use as few distinct resources (CPU, Postgres, S3, HTTP requests) as possible in each consumer;
- Use constant memory to process streams when feasible;
- When one message would perform more than one operation, instead have that message append a new message for each operation;
- When reading from the same queue with more than one consumer, ensure that it's acceptable to process messages from that queue out of order;
- When partitioning messages in a single topic, ensure that it's acceptable for messages from different partitions to be processed out of order;

Related: procedures, examples, and source rationale live in the `thoughtbot-data` skill.

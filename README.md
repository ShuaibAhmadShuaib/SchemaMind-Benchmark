Most of the world's important data — finance, healthcare, retail, logistics, government — lives in structured databases. To work with that data, a person (or an AI system) first has to understand the schema: which tables exist, what each column means, how tables relate through primary and foreign keys, and what constraints apply.

With the rise of Large Language Models, there is growing interest in using AI to:

Translate natural-language questions into SQL (Text-to-SQL)
Act as data analysts or data agents over enterprise warehouses
Design, document, migrate, and refactor database schemas
Generate structured outputs that follow a given schema (e.g. JSON Schema)

Existing benchmarks such as Spider and BIRD have pushed Text-to-SQL research forward significantly. However, they mainly measure one thing: did the model produce the correct SQL query? A correct final query can hide weak underlying understanding — a model may guess the right answer on a small, clean schema yet fail on a large, messy, real-world one.

In practice, schema understanding involves many separate skills:

Schema comprehension – knowing what a table or column represents
Relationship reasoning – following foreign keys and multi-hop joins
Schema linking – mapping words in a question to the correct tables/columns
Constraint awareness – respecting data types, keys, nullability, and business rules
Robustness – coping with ambiguous names, abbreviations, large schemas, and noisy metadata

There is no single benchmark that measures these skills directly and separately. SchemaMind is built to fill that gap.

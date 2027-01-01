# Project Instructions

Use with the [EPIC Workflows](https://professional-analytics.github.io/epic/).

## Topic

Integrated streaming analytics using Kafka, validation, storage, and visualization.

This project combines the techniques introduced throughout
the course into a complete streaming analytics pipeline.

The example project:

- produces sales messages to a Kafka topic
- consumes messages from Kafka
- validates each message against a data contract
- enriches valid messages with derived fields
- stores processed records in DuckDB
- visualizes sales totals as messages arrive

## Example Files

Review these files before making your changes:

| File                                                       | Purpose                                                    |
| ---------------------------------------------------------- | ---------------------------------------------------------- |
| `src/streaming/kafka_producer.py`                          | Produces sales messages to Kafka                           |
| `src/streaming/kafka_consumer.py`                          | Consumes, validates, enriches, stores, and charts messages |
| `src/streaming/data_validation/data_contract.py`           | Defines the data contract                                  |
| `src/streaming/data_engineering/derived_fields.py`         | Computes derived fields                                    |
| `src/streaming/visualizations/live_visualizations.py`      | Updates the live chart                                     |

The example data starts in:

```text
data/sales.csv
```

Run commands are in `README.md`.

## Explore the Example Project

Read the project and run it before making any changes.
Look at the terminal output, the files in **data/output/**, and **project.log**.
These results are your baseline for comparison.

## Perform a First Technical Modification

Open the consumer file:

```text
src/streaming/kafka_consumer.py
```

Make one small change and run it again.

Good options include:

- change the **KAFKA_TOPIC** name in `.env`
- change the **PRODUCER_MESSAGE_COUNT** in `.env`
- change the **PRODUCER_MESSAGE_INTERVAL_SECONDS** in `.env`
- change the live chart to use a different field
- add a new derived field
- add a new validation rule
- change the DuckDB table name or summary query
- write an additional output CSV field
- change what gets logged for each consumed message

Keep your change small enough that you can explain it clearly.

## Optional: Modify the Producer

You can leave the producer unchanged.

To customize the producer:

1. Open `src/streaming/kafka_producer.py`.
2. Change the message source or message fields.
3. Run the full pipeline again.

## Implement a Custom Project (Using These Techniques)

Apply the same streaming analytics pattern to your own scenario.

You may:

- combine all your prior work into one integrated app
- let the application run long enough to see insights
- extend the current sales example
- add domain-specific validation rules
- compute different derived fields
- create a different live chart
- store and query different fields in DuckDB
- use a different dataset

Document your work in `docs/index.md`.

Explain:

- what your choices in the various areas
- what changed from the example
- what your consumer does to each message
- what your chart and stored data show
- what you learned from the stream (data insights)

## Communicate Results Professionally

Remove example instructions that no longer apply,
so the README, docs/, and src/ present **your work**.

Run your finished project and commit **project.log**
as evidence that it ran successfully.

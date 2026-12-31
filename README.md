# System Design Atlas

Worked examples of engineering decisions under explicit constraints. All numbers below are illustrative assumptions.

## 01 · Validating large JSON uploads

A partner uploads a catalog and wants an error location if the document is malformed. The API should acknowledge a completed upload within 300 ms even when validation takes several seconds.

### Load model

Assume 10 uploads/s sustained, 5 MiB on average, 100 MiB maximum and 2 seconds of worker time per file on average. The storage path handles about 50 MiB/s. At steady state, 20 worker slots are busy on average. Start with 30 slots and load test the tail. A minute at 30 uploads/s adds roughly 900 queued jobs at 15 completions/s. Returning to 10 uploads/s drains that backlog in about three minutes.

### Request path

```mermaid
flowchart LR
    Client -->|Create and submit| API
    Client -->|Signed upload| Store[(Object storage)]
    API -->|Job and outbox| DB[(PostgreSQL)]
    DB --> Relay
    Relay --> Queue
    Queue --> Worker
    Worker -->|Read pinned version| Store
    Worker -->|Conditional result| DB
    Queue -->|Retry limit| DLQ[Dead letter queue]
    API -->|Status| Client
```

| Call | Result |
| --- | --- |
| POST /uploads | 201 with upload ID and short-lived write URL scoped to one key |
| POST /uploads/{id}/submit | 202 with job ID after verifying ownership, object version and byte limit |
| GET /jobs/{id} | 200 with queued, running, valid, invalid or failed and an optional error location |

Use the authenticated tenant and immutable object version as the unique job key. Retried submissions return the same job. Commit the job and an outbox row in one transaction. A relay publishes the job ID and marks the row sent only after acknowledgement. Reconciliation retries unsent rows.

### What if a worker crashes?

Standard SQS queues [can deliver a message multiple times](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html). A worker claims a time-limited lease with a new attempt number. Stream the object through a bounded-depth parser and update the result only if the attempt still owns the lease. Delete the message after committing. If a crash happens between commit and deletion, the next consumer sees a terminal job and acknowledges it immediately.

Renew the lease and [queue visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) during long jobs. Retry transient storage failures. Malformed input is a final result. A dead-letter consumer flags exhausted jobs for investigation without overwriting a successful result. Alert on oldest queued age and stalled outbox rows. Never log payloads.

### When to simplify

Inline validation saves a queue, a relay and a status endpoint for small bounded requests. It also holds connections open throughout parsing. The asynchronous version pays for object storage, extra writes and polling to isolate bursts and recover interrupted work. Benchmark both paths against the acknowledgement target before adopting the additional infrastructure.

## 02 · Resuming a CSV import

A warehouse imports a nightly CSV with one header and 100,000 product records. Operators need to resume after a worker crash without duplicating rows. Keep the source version immutable and stage rows in the same database as the checkpoint.

### Where to restart

Create an import ID tied to the source version and CSV settings. After parsing the header, save its column mapping, the byte offset of the first data record and a committed count of zero.

1. Read from the saved offset using the original settings. Parse up to 1,000 complete records. A quoted field can contain newlines, so use the parser's consumed byte count at a record boundary. A buffered reader may already have read ahead.
2. In one transaction, insert rows keyed by import ID and record number and advance the offset and count only if the previous checkpoint still matches. Roll back the entire batch on a mismatch and reload the checkpoint.
3. At clean end of file, mark the import complete in the final transaction. Readers use only completed imports. On malformed CSV, roll back the pending batch and report its first failing record number. Start a new import for a corrected file.

### Recovery drill

Stop the worker after it parses record 12,400 but before it commits batch 13. Resume with the same import ID and verify that the worker starts at record 12,001. It replays 400 records and processes 88,000 records in total after restart. Check that the completed import contains exactly one row for each record number from 1 through 100,000.

Smaller batches reduce replay but increase commit overhead. Halving the batch size to 500 doubles the number of data commits from 100 to 200 and caps replay at 500 records per crash.

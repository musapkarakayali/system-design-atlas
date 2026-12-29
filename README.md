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

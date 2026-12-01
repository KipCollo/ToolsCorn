# Error Handling & Fault-Tolerant Systems

Errors are not exceptional, they are inevitable. Database queries fail, external APIs time out, users send bad data, and business logic hits edge cases nobody predicted.
The sources of system failure are everywhere:

1. Database queries will occasionally fail or time out.
2. External APIs (payments, email, auth) will go down.
3. Users will send malformed, missing, or malicious data.
4. Business logic will hit edge cases no one thought of during design.

A fault-tolerant system is one that breaks predictably, recovers gracefully, and tells you exactly what happened.The best error handling starts before the error happens. Proactive detection, health checks, and validation prevent most runtime surprises.

**The Five Classes of Backend Errors** - Backend errors can be grouped into five broad categories. Each has a different origin, detection strategy, and fix.

- `Logic Errors` - App runs but produces wrong results. Hardest to detect. Can silently drain money for weeks.
- `Database Errors` - Connection failures, deadlocks, constraint violations, malformed SQL. Can bring the whole app down.
- `External Service Errors` - Third-party APIs (payment, email, auth) time out, rate-limit, or go offline. You have no control.
- `Input Validation Errors` - Users send bad, missing, or out-of-range data. Easiest to handle, if your validation layer is robust.
- `Configuration Errors` - Missing env vars, wrong credentials on deploy. Surface at startup, not at runtime, if you do it right.

_Logic Errors_ - Logic errors are the most dangerous class because your application keeps running, it just does the wrong thing. No crash, no stack trace, no 500 response. Just quietly wrong results accumulating over time.
E.g

An e-commerce platform applies a discount twice due to a bug in the promotion engine. The result: negative shipping costs. The app runs perfectly. Every order ships. The company loses money on every transaction. This goes unnoticed for weeks because no monitoring alert fires on "negative shipping cost."

Common Root Causes:-

1. Misunderstood requirements: notes from a sprint meeting were ambiguous; you implemented what you thought was asked, not what was intended.
2. Incorrect algorithms: a complex discount or pricing formula has an off-by-one error or a wrong operator (\* instead of +).
3. Unhandled edge cases: a user who has never purchased before triggers a "past-purchase-based" discount path that wasn't designed for zero-purchase users.

Prevention Strategies:-

1. Write unit tests for every business rule, especially discount, pricing, and permission logic.
2. Add business metric monitoring (e.g., alert if average order value drops by >20% in one hour).
3. Use property-based testing (Go: gopter, Python: hypothesis) to auto-generate edge-case inputs.
4. Require peer review for all payment and auth-related code changes.

_Database Errors_ - A database error of any kind means your app cannot serve real data, which usually means a broken UI or cascading failures across services.

- `Connection Errors` - Your backend cannot reach the database server. Possible causes:
  1. Network partition or DNS failure between app server and DB server.
  2. Database server is overloaded or down.
  3. Connection pool exhausted: all pooled TCP connections are in use; new requests queue up or fail immediately.

- `Constraint Violation Errors` - You are trying to perform an operation that violates a database-level rule:
  1. Unique Insert a duplicate email / username HTTP 409 Conflict or 400, "Email already in use"
  2. Foreign Key Reference a row that doesn't exist HTTP 404, "Author ID not found" / 400
  3. Not Null Missing required column value HTTP 400, "Field X is required"
  4. Check Value fails a custom rule (e.g. price > 0) HTTP 400, domain-specific message

- `Query / Syntax Errors` - Malformed SQL, a table name typo, referencing a column that was renamed, or a missing join condition. These are usually caught in development but can slip through if raw SQL strings are built dynamically.
  Never construct SQL by string concatenation with user input. Use parameterised queries / prepared statements always. This prevents both query errors and SQL injection attacks.

- `Deadlocks` - A deadlock occurs when two (or more) transactions each hold a lock that the other needs.Postgres detects deadlocks automatically and kills one transaction with error code 40P01. Your application must retry that transaction. Prevention: always acquire locks in a consistent order across all code paths.

- `External Service Errors` - Modern SaaS backends depend on a constellation of third-party services, payment processors (Stripe), email (Resend, SendGrid), object storage (S3), auth (Clerk, Auth0), AI (OpenAI). Every one of these is a point of failure outside your control.
  1. Network Failures - The internet between your server and the external API is unreliable. You will encounter: connection timeouts, DNS resolution failures, network partitions, and TLS handshake errors. Set explicit timeouts on every outgoing HTTP call, never let a slow third-party API block your goroutine / thread indefinitely.
  2. Rate Limiting: HTTP 429 - Every serious external API enforces rate limits to prevent abuse. If your app hammers an API (due to a bug, a traffic spike, or a loop error), you will receive HTTP 429 Too Many Requests.The standard mitigation is Exponential Backoff with Jitter.
  3. Service Outage / Downtime - Major cloud providers (AWS, GCP) and popular SaaS services go down occasionally. Your app needs a strategy for when a critical dependency is completely unavailable:
     - Fallback: if Redis cache is down, fall back to direct DB reads for non-critical data.
     - Graceful degradation: disable the affected feature (e.g., "AI suggestions temporarily unavailable") rather than crashing the whole app.
     - Circuit breaker pattern: after N consecutive failures, stop sending requests to the broken service and return a cached/default response immediately. Re-try the service after a cool-down period.

_Input Validation Errors_ - These are the easiest errors to handle because you define the rules. Your validation layer is the first line of defence: catch bad data at the entry point, before it reaches your database or business logic.
Types of Validation:-

- Format - Shape/pattern of the value - Email regex, ISO date, E.164 phone
- Range - Numeric bounds, string length, array size - Price: 0-99999, name: 2-100 chars
- Required - Mandatory field present - user_id must not be null
- Business Rule - Domain-specific constraint - Booking end_date > start_date
- Referential - Related entity actually exists - category_id exists in categories table

Always validate at both layers: frontend (UX) and backend (security). Never trust client-side validation alone. The backend is the authoritative gate.Return HTTP 400 Bad Request with a structured error body listing every field that failed and why. Don't return a single generic message, help the user fix all their mistakes in one round-trip.

_Configuration Errors_ - Configuration errors happen at the boundary between environments, dev -> staging -> production. A missing OPENAI_API_KEY, a wrong database URL, or a forgotten secret can silently break specific features while the rest of the app appears healthy.

`Fail Fast at Startup: Not at Runtime` - The golden rule: validate all required environment variables before the server starts accepting traffic. If any are missing or corrupt, crash immediately with a clear error message.

Blue-green deployments make startup-time crashes safe: the new version must pass health checks before the old version is terminated. If the new version crashes at start, the old version keeps serving traffic.

**Proactive Error Detection: Health Checks** - Health checks continuously verify that your system is working, not just that it is running.
What to Check:

1. Database: run a lightweight representative query. Track query time; if it jumps from 50ms to 4s, something is wrong before users notice.
2. External services: payment processors: run periodic test transactions; email: send to an internal address; auth: generate and validate a test token.
3. Configuration: verify all required env vars are loaded and non-empty at startup.
4. Cache warmup: ensure critical caches (session store, product catalogue) are populated before serving traffic.

**Monitoring & Observability** - Health checks tell you something is broken right now. Monitoring tells you something is about to break, and gives you the context to understand why something broke after the fact.
What to Track:-

1. HTTP Layer - 4xx / 5xx rate, p50/p95/p99 latency - Surface user-facing issues immediately
2. Database - Query duration, connection pool usage, deadlock count - Detect slow queries before timeout
3. External Services - Call success rate, latency, 429 count - Know when a dependency is degrading
4. Business Metrics - Successful transactions/min, failed payments, sign-up rate - Catch logic errors invisible to error rates
5. Infrastructure - CPU, memory, disk I/O, network throughput - Resource exhaustion precedes crashes

`Structured Logging (JSON)` - Plain-text logs are hard to query at scale. Use structured JSON logs so log aggregation tools (Grafana Loki, Datadog, ELK) can parse, filter, and alert on them programmatically.

**Recovery Strategies** -

`Recoverable vs Non-Recoverable`:-

- Recoverable Errors -
  1. Transient network glitch to email API
  2. Database connection pool temporarily exhausted
  3. Rate limit 429 from external service

Strategy: Retry with exponential backoff. Queue the work. Don't give up immediately.

- Non-Recoverable Errors -
  1. Redis cluster completely down
  2. Payment processor offline for hours
  3. Corrupt data in the DB

Strategy: Graceful degradation. Fallback. Disable the feature. Protect core functionality.

`Automatic vs Manual Recovery`:-
Automatic: restart crashed processes (systemd, Kubernetes restart policy), clean up corrupted caches, switch to backup systems. Design carefully, automatic recovery can sometimes amplify a problem.
Manual: data corruption, payment discrepancies, security incidents. These require human judgment. Document the runbook. Test it. Know who is on-call.

**Global Error Handler** - The global error handler is a single middleware that sits at the outermost layer of your application, catches every error that bubbles up from any layer, and converts it into a properly formatted HTTP response.

```
Router ----> Handler -------------> Service  -------------> Repository          ------------------>|
            (validationError)       (BusinessError)         (DBError(unique, no rows, fk))          |
                                                                                                    |
                                                                                                    |
                                                      |---------------------------------------------|
                                                      |
                                Global Error Handler Middlewares
                                    1. ValidationErrors - HTTP 400 + field errors
                                    2. DBUniqueViolation - HTTP 409 Conflict
                                    3. DB No Rows - HTTP 404 Not Found
                                    4. Uknown Errors - HTTP 500 + generic message
```

**Security: What to Expose, What to Hide** - Every error message that leaves your backend is a potential information leak. Treat your error responses with the same care as your API responses.

1. `Never Leak Internal Details` - Database error messages from Postgres contain table names, column names, index names, and constraint names. If you forward a raw pgconn.PgError message directly to the client, an attacker learns your schema and can craft more targeted SQL injection attempts.
   E.g:
   - duplicate key value violates unique constraint "users_email_key" - "Email already in use"
   - relation "usres" does not exist (typo) - "Something went wrong"
   - deadlock detected on relation 42816 - "Something went wrong, please retry"
   - stack trace: panic at server.go:142 - "Internal server error"
2. `Vague Auth Errors (On Purpose)`- Login endpoints are the most attacked surface in any application. If you return specific messages like "no user with this email exists" vs "password is incorrect", an attacker can enumerate valid emails through a simple loop.
   The Fix: Always use a generic message - { "message": "invalid email or password" } <- same message always
3. `Safe Logging Practices` - Logs are often shipped to third-party aggregation services (Datadog, Grafana Cloud, ELK). In major data breaches, leaked log files exposed millions of records, because engineers had carelessly logged sensitive fields.
   - Never log: passwords, API keys, credit card numbers, SSNs, full email addresses, session tokens.
   - Log instead: user ID (not email), correlation/request ID, operation name, error code.
   - Use a log scrubbing library (e.g. Go: slog with custom handler; Python: structlog processors) to automatically redact known sensitive fields.

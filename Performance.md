# Performance

Our system aims to support **200 concurrent users** while maintaining an average response time of **under 500 ms** for regular requests under normal load.

## Our Response Time Guidelines

| Response Time | Assessment |
|---|---|
| Under 100 ms | Excellent |
| 100–200 ms | Very good |
| 200–500 ms | Good |
| 500–1,000 ms | Acceptable, but may feel slower |
| Over 1,000 ms | Potentially frustrating |

## Performance Optimization

To achieve our performance goals, we plan to:

- **Database optimization:** PostgreSQL is accessed through Prisma repositories. Use its foreign keys and unique indexes for integrity, and inspect query plans before adding indexes. Current tournament reads use indexes on `(organizer_id, created_at)` and `(status, starts_at)`; team counts use grouped queries by division. Tournament Search currently filters on the client; API filtering and pagination are planned in [#319](https://github.com/Rally-SOEN490/Rally/issues/319).
- **API optimization:** Minimize unnecessary requests and data transfers to reduce response times. Keep the domain hierarchy consistent: a tournament contains divisions, and pools/playoffs will belong to a division. Registration capacity is checked under a tournament-row lock within a Prisma transaction.
- **Caching:** Cache frequently accessed information, such as tournament details and public player profiles, to reduce database load.
- **Background processing:** Handle non-critical tasks, such as notifications and statistics updates, asynchronously.
- **Load testing:** Use **Locust** to simulate 200 concurrent users, measure response times, and identify performance bottlenecks.

The 200-user target requires validation through load testing.

AI-use acknowledgment: Codex aligned this page with PostgreSQL/Prisma and tournament/division ownership for #185.

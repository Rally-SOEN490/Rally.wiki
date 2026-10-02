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

- **Database optimization:** Use MongoDB indexes, efficient queries, and pagination to improve data retrieval.
- **API optimization:** Minimize unnecessary requests and data transfers to reduce response times.
- **Caching:** Cache frequently accessed information, such as tournament details and public player profiles, to reduce database load.
- **Background processing:** Handle non-critical tasks, such as notifications and statistics updates, asynchronously.
- **Load testing:** Use **Locust** to simulate 200 concurrent users, measure response times, and identify performance bottlenecks.

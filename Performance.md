# Performance

Our system aims to support **100 concurrent users** with a response time of **under 500 ms** for typical requests under normal load.

To achieve this, we plan to:

- **Database optimization:** Use MongoDB indexes and pagination to speed up searches and retrieval of tournaments, teams, player profiles, and match results.
- **API optimization:** Keep API requests lightweight, avoid unnecessary calls, and return only the data needed by the application.
- **Caching:** Cache frequently accessed data, such as tournament details and public player profiles, when needed to reduce database load.
- **Background processing:** Handle tasks such as notifications and statistics updates asynchronously to avoid slowing down the application.
- **Load testing:** Use tools such as Apache JMeter or Locust to simulate 100 concurrent users, measure response times, and identify performance issues.

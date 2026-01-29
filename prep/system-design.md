# System Design Topics

[Back to Index](README.md)

## Concepts

### Scalability
- **Vertical (Scale Up)**: Adding more power (CPU, RAM) to an existing machine.
- **Horizontal (Scale Out)**: Adding more nodes/machines to a pool. Preferred for high availability.

### Load Balancer
Distributes incoming network traffic across a group of backend servers (e.g., NGINX, Azure Load Balancer).

### Caching Strategies
- **Client-side**: Browser cache.
- **CDN (Content Delivery Network)**: Static assets close to user.
- **App Server Cache**: In-Memory (Redis, Memcached) to reduce DB load.
- **Database Caching**: DB internal query cache.

### Database Sharding
Splitting a large database into smaller, faster, more easily managed parts called data shards.
- **Horizontal Partitioning**: Same schema, different rows.
- **Key**: Shard Key decides which shard data goes to.

---

## Design Scenarios

### 1. URL Shortener (e.g., TinyURL)
- **Goal**: Convert long URL to short key.
- **Hashing**: MD5/SHA256 of URL is too long. Use Base62 encoding (a-z, A-Z, 0-9) of a numerical ID.
- **Storage**: Key-Value store (NoSQL usually faster) or Relational.
    - Table: `Id (AutoInc)`, `OriginalUrl`, `CreationDate`.
    - ShortUrl = Base62(Id).
- **Concurrency**: Distributed ID generator (Snowflake) or DB auto-increment (with ranges).

### 2. Notification System
- **Components**:
    - **Notification Service**: Receives request inside system.
    - **Queue (RabbitMQ/Kafka)**: Decouples sending from processing. retry mechanism.
    - **Workers**: Pick up message from queue.
    - **3rd Party Providers**: SendGrid (Email), Twilio (SMS), FCM (Push).
- **Flow**: User Action -> Service -> Queue -> Worker -> 3rd Party API -> User Device.

# ** Context & Problem Statement**

HealthSafe ingests continuous heart rate telemetry from thousands of patient wearables. The ingestion pipeline must be non-blocking, reliable, and decoupled from downstream processing to prevent network thread saturation, protect database stability, and allow multi-service event distribution (e.g. alert evaluation, live dashboards, audit logging).

### **Decision Drivers**
* Data Safety: Patient telemetry must survive broker restarts and downstream service outages.

* Loose Coupling: The ingestion service should not need code modifications when new downstream processing consumers are added.

* Ingestion Speed: The wearable device should receive a receipt acknowledgement in sub-50ms without waiting for database writes or notification dispatching.

### **Considered Options**
* Synchronous REST to Database: Direct HTTP write to PostgreSQL/MySQL.

* JMS Queue (Point-to-Point): Decoupled processing via a single-consumer queue.

* JMS Topic (Publish/Subscribe): Decoupled broadcast event distribution.


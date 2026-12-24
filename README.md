# Ballast

**A payment network simulator. Crash any service. The money stays balanced.**

When you tap a card, several companies pass messages around before any money moves. Ballast will be a small version of that system: two banks, a card network, fraud checks, and nightly settlement.

Then I'll break it on purpose, shutting down services in the middle of payments to test one rule:

> Total money in the system never changes. No payment is lost, and no payment is charged twice.

All money, banks, and customers are simulated.

**Planned tech:** Java, Spring Boot, PostgreSQL, Kafka, Python, React, Docker

---

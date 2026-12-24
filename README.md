# Ballast

**A payment network simulator. Crash any service. The money stays balanced.**

When you tap a card, several companies pass messages around before any money moves. Ballast will be a small version of that system: a card network, fraud checks, nightly settlement, and at least two banks, built so more banks can be added.

Then I'll break it on purpose, shutting down services in the middle of payments to test one rule:

> Total money in the system never changes. No payment is lost, and no payment is charged twice.

**Testing goal:** 100,000+ simulated customers, with payments per second pushed up until something breaks. Then I'll fix it and push further.

All money, banks, and customers are simulated.

**Planned tech:** Java, Spring Boot, PostgreSQL, Kafka, Python, React, Docker
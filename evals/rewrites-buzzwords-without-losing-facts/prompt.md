---
tags: [explain-like-im-5]
max_turns: 10
timeout_seconds: 300
allowed_tools: [Read, Skill]
---

Rewrite this for a new engineer on the team. Keep every fact and limit.

Our robust, scalable orchestration layer leverages event-driven paradigms to facilitate near-real-time data ingestion across heterogeneous sources. The pipeline guarantees at-least-once delivery and retries five times with exponential backoff capped at 30 seconds. It must not be used for payments over $10,000 without manual review by 17:00 UTC.

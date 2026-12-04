# PostgreSQL, PgBouncer, and async SQLAlchemy

A practice-first course that starts with one PostgreSQL server and one query. It builds toward diagnosing connection bottlenecks, replication failures, and recovery incidents. The course contains **16 core lessons and 431 exercises** with hints and worked answers.

## Start here

1. Open the [course file](./postgresql-pgbouncer-sqlalchemy-guide.html) on GitHub and select **Download raw file**.
2. Open the downloaded HTML file in a browser. Go to **Start here** and begin with **Lesson 1 · First connection and first query**.
3. For each lab, make a prediction, run the experiment, record what you observe, and verify the result. Use the hints when you get stuck and compare your reasoning with the worked answer.

The HTML is self-contained. Search, diagrams, and exercise links work offline. For hands-on labs, install Docker with Compose v2. The first run needs internet access to pull container images. Later lessons list any additional tools when you need them.

## What you’ll practice

| Lessons | Work through |
| --- | --- |
| 1–4 | Connect with `psql`, write SQL, compare two sessions, and trace transaction blocking. |
| 5–8 | Connect from Python, use SQLAlchemy’s async pool, and diagnose PgBouncer queues and backend handoff. |
| 9–13 | Follow the write-ahead log (WAL), work with physical and logical replication, and practice backup, recovery, and failover. |
| 14–16 | Read query plans, diagnose saturation, test online changes, and work through recovery incidents. |

The five-lab **Debezium and change data capture (CDC)** track starts in Lesson 11. Practice capturing committed PostgreSQL changes, diagnosing lag, replaying events safely, recovering across failover, and publishing business events with a transactional outbox. The labs explain command-line flags beside the examples.

Advanced tracks cover **Kubernetes** labs for PostgreSQL, PgBouncer, and Debezium, plus **SQL optimization**, **native partitioning**, and **sharding with Citus**. Practice planned switchovers, backup and point-in-time recovery, and verification across PostgreSQL, Kafka, and the downstream sink. Lab files are embedded in the HTML.

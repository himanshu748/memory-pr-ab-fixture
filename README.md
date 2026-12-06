# payments-api demo service

Toy service for the [Memory PR A/B replay](https://github.com/himanshu748/memory-pr/blob/main/demo/ab/RUNBOOK.md).
The baseline deliberately leaves local database provisioning unfinished. The
two recorded proposals show what happens when an agent works from stale or
reviewed memory:

| Recorded proposal | Selected database | Service result |
| --- | --- | --- |
| [Stale memory](https://github.com/himanshu748/memory-pr-ab-fixture/tree/f4eccc4d00d3a3e2b8177225393ff82af68be3bf) | PostgreSQL 15 | `/db` fails: the app uses a MongoDB driver |
| [Reviewed memory](https://github.com/himanshu748/memory-pr-ab-fixture/tree/078092c1c1ca3211ef0f87c737ac662850dafd3b) | MongoDB 8 | `/db` succeeds after MongoDB starts |

- Runtime: Python 3.12
- Data store: MongoDB 8 (`src/db.py` uses `pymongo`)

## Run the baseline

Requires Docker with the Compose plugin. From `main`:

```bash
docker compose up --build -d
curl -i http://localhost:8080/    # 200 once the app starts
curl -i http://localhost:8080/db  # 503: DATABASE_URL is not set
docker compose down
```

For the comparison, stop Compose before switching to either pinned revision;
start it again there and use the same `/db` probe. The checked-in `.env` files
are demo-only settings; do not put real credentials in them.

---
name: wiki-db-query
description: Run an arbitrary SELECT against the wiki Postgres via the wiki container, returning rows as a markdown table. Read-only safety check rejects any DML/DDL. Use for ad-hoc SQL — "show me the latest 10 BXN announcements", "what notes touched ITS in the last month", etc.
---

# wiki-db-query

## Args

`$1..N` = the SQL. Must be a single `SELECT` (or `WITH ... SELECT`) — no
semicolons except the trailing one.

## Procedure

1. **Validate** that the SQL starts with `SELECT` or `WITH ... SELECT`
   (case-insensitive). Reject otherwise.
2. **Run** via the container, writing the result as JSON-rows then a
   markdown table:

```bash
gcloud compute ssh jimbotracey_gmail_com@wiki-pg --zone=australia-southeast1-a \
  --command="docker exec wiki python3 -c '
import sys, json
sys.path.insert(0, \"/app\")
from db import connect
sql = \"\"\"$SQL\"\"\"
with connect() as c:
    rows = c.execute(sql).fetchall()
    if not rows: print(\"(0 rows)\"); raise SystemExit
    cols = list(rows[0].keys())
    print(\"| \" + \" | \".join(cols) + \" |\")
    print(\"|\" + \"|\".join([\"---\"]*len(cols)) + \"|\")
    for r in rows[:50]:
        vals = [str(r[c])[:60] if r[c] is not None else \"\" for c in cols]
        print(\"| \" + \" | \".join(vals) + \" |\")
    if len(rows) > 50: print(f\"... ({len(rows)} total rows, showing 50)\")
'"
```

## Don't

- Don't run anything that mutates state.
- Don't run anything > 60s — cancel and tell the user to refine.

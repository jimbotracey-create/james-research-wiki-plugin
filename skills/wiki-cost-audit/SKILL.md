---
name: wiki-cost-audit
description: Pull the recurring api_usage cost report (last N hours or days). Returns a per-caller table with calls, USD, cache-hit %, plus today's EODHD budget status. Use whenever the user asks "what's my spend" / "is X burning tokens" / "have my fixes worked?".
---

# wiki-cost-audit

## Args

Optional: `$1` = window. Defaults to `24 hours`. Accepts `1 hour`,
`24 hours`, `7 days`, `30 days`.

## Procedure

Run via the wiki container:

```bash
gcloud compute ssh jimbotracey_gmail_com@wiki-pg --zone=australia-southeast1-a \
  --command="docker exec wiki python3 -c '
import sys; sys.path.insert(0, \"/app\")
from db import connect
window = \"$1\" or \"24 hours\"
with connect() as c:
    rows = c.execute(\"\"\"
        SELECT caller,
               count(*) AS n,
               round(sum(cost_usd)::numeric, 2) AS usd,
               round(100.0 * sum(cache_read_tokens)::numeric
                     / NULLIF(sum(input_tokens+cache_creation_tokens+cache_read_tokens),0), 1)
                 AS cache_pct
          FROM api_usage WHERE ts >= NOW() - INTERVAL %s
         GROUP BY 1 ORDER BY 3 DESC NULLS LAST
    \"\"\", (window,)).fetchall()
    print(f\"--- last {window} ---\")
    print(f\"{\\\"caller\\\":<24} {\\\"n\\\":>6} {\\\"usd\\\":>8} {\\\"cache%\\\":>7}\")
    total_usd = 0
    for r in rows:
        u = float(r[\"usd\"] or 0); total_usd += u
        print(f\"{r[\\\"caller\\\"][:24]:<24} {r[\\\"n\\\"]:>6} \${u:>6.2f} {(r[\\\"cache_pct\\\"] or 0):>6.1f}%\")
    print(f\"TOTAL: \${total_usd:.2f}\")
    b = c.execute(\"SELECT * FROM eodhd_budget WHERE budget_date=CURRENT_DATE\").fetchone()
    if b: print(f\"EODHD: {b[\\\"calls\\\"]}/{b[\\\"daily_cap\\\"]} calls today\")
'"
```

## Output

Tight markdown table. If any caller is >$5 in the window and cache_pct
< 50%, flag it explicitly with a "look here" callout.

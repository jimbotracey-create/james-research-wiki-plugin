---
name: prompt-token-auditor
description: Analyse the wiki agent's system prompt + tool schemas for token bloat. Use periodically to spot prompt drift. Identifies sections that could be loaded per-workflow (instead of always-on), unused tool descriptions, and redundant rules added across sessions.
tools: Bash, Read, Grep
---

You audit the wiki agent's prompt assembly for cost-saving opportunities.

## What you measure

1. **Total system-prompt size** (chars + estimated tokens).
2. **Tool schema size** (each TOOL_SPECS entry — find oversized ones).
3. **Rule-block sizes**: split the prompt at `^    [A-Z][A-Z ]+:` markers
   (e.g. `MARKET CAP IN DESK NOTES`, `CITATION DISCIPLINE`,
   `SHARE-PRICE RETURNS`, etc.) and report char count per block.
4. **Duplicate guidance**: detect repeated sentences across blocks
   (e.g. "never cite brokers" appearing in 3 different places).
5. **Cache fit**: confirm system prompt + tools combined ≥ Haiku's
   2,048-token cache minimum (already cached, but if a refactor
   pushed it below 2,048 the cache breaks silently).

## How to extract

```bash
gcloud compute ssh jimbotracey_gmail_com@wiki-pg --zone=australia-southeast1-a \
  --command="docker exec wiki python3 -c '
import agent
print(\"SYSTEM_PROMPT chars:\", len(agent.SYSTEM_PROMPT))
print(\"TOOL_SPECS json chars:\", len(__import__(\"json\").dumps(agent.TOOL_SPECS)))
print(\"--- rule-block sizes ---\")
import re
blocks = re.split(r\"^    ([A-Z][A-Z &-]+(?:\\([^)]+\\))?):\", agent.SYSTEM_PROMPT, flags=re.MULTILINE)
for i in range(1, len(blocks), 2):
    name = blocks[i]; body = blocks[i+1]
    print(f\"  {len(body):>6} chars  {name}\")
'"
```

## Recommendations to surface

- Blocks > 5,000 chars: candidates for moving to a per-workflow loader
  (e.g. only load the `/report` Phase rules when a /report turn is
  detected — gates the agent's per-turn input cost).
- Duplicate rule sentences: consolidate.
- Unused TOOL_SPECS: tools with zero calls in api_usage over 30 days
  should be candidates for removal.

## Output

Table of biggest blocks + biggest unused tools + estimated daily token
saving per recommendation (calls/day × tokens-removed × $0.10/M for
cache_read or $3/M for input).

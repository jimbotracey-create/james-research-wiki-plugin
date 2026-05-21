# james-research-wiki — Claude Code plugin

Operational toolkit for managing the JamesResearchWiki on GCP from
Claude Code. Bundles slash-command skills, specialist subagents, and
deploy-safety hooks.

## Contents

### Skills (`/<skill-name>` in chat)

| Command | Purpose |
|---|---|
| `/wiki-deploy <msg>` | Build wiki image → restart containers → commit + push |
| `/wiki-cost-audit [window]` | Per-caller Anthropic + OpenAI spend with cache-hit % |
| `/wiki-db-query <SELECT...>` | Read-only ad-hoc SQL → markdown table |
| `/wiki-restart-check` | Container health + host-vs-container drift |

### Subagents (`use <name>` in chat)

| Subagent | Purpose |
|---|---|
| `wiki-db-investigator` | Read-only Postgres exploration of the 87-table schema |
| `deployment-verifier` | Host vs container code drift detection |
| `cost-watchdog` | Anomalous spend flagging (2× baseline jumps, per-call outliers) |
| `schema-explorer` | Trace any feature: tables → modules → routes → docs |
| `report-reviewer` | Pre-publication audit of a `/report` doc — dead links, broker names, missing citations |
| `prompt-token-auditor` | Find bloat in the wiki agent prompt — per-block char counts, unused tools |

### Hooks (auto-fire, no input needed)

- 🛑 Block edits to wiki `.env` (secrets)
- 🛑 Block `docker compose restart wiki` — wrong; use `build && up -d`
- 🛑 Block `git push --force` to main
- 📝 Post-edit reminder when a wiki source file is touched but not deployed

## Installation

### On any machine where the wiki repo is reachable via `gcloud compute ssh`

```bash
gh repo clone <YOU>/james-research-wiki-plugin ~/.claude/plugins/local/james-research-wiki
```

Then in Claude Code, run:

```
/plugin install james-research-wiki@local
/reload-plugins
```

Verify:

```
/wiki-restart-check
```

### Prerequisites on the host

- `gcloud` SDK installed and authenticated against the project
- SSH access to the wiki VM enabled (`gcloud compute ssh wiki-pg --zone=...` works)
- Node.js installed (used by the hook commands for JSON parsing)

## Updating

```bash
cd ~/.claude/plugins/local/james-research-wiki
git pull
/reload-plugins
```

## Companion MCP servers (optional, install separately per machine)

Not bundled in the plugin manifest because they need per-machine creds.

```bash
gcloud compute ssh wiki-pg --zone=australia-southeast1-a -- -L 15432:localhost:5432 -N &
claude mcp add postgres -- npx -y '@modelcontextprotocol/server-postgres' \
  'postgresql://wiki_app:<PW>@localhost:15432/james_research_wiki?sslmode=disable&options=-c%20default_transaction_read_only%3Don'
claude mcp add github
```

For ASX-listed wiki users — the bundled skills do everything the
postgres MCP would do (via `gcloud compute ssh`), so MCP is optional.

## License / sharing

Tailored to JamesResearchWiki — paths and SQL queries reference
specific tables (`api_usage`, `documents`, `historical_announcements`,
etc.) that are unlikely to exist outside this project. Fork as needed.

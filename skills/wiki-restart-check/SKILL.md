---
name: wiki-restart-check
description: Quick health check on the wiki + live_ingestor containers + the latest deployment status (host-vs-container drift). Use after a deploy, after a server hiccup, or any time the user reports "the wiki is acting weird".
---

# wiki-restart-check

## Procedure

```bash
gcloud compute ssh jimbotracey_gmail_com@wiki-pg --zone=australia-southeast1-a \
  --command="
    echo === container status ===
    cd /home/jimbotracey_gmail_com/wiki && \
      docker compose ps --format 'table {{.Name}}\t{{.Status}}\t{{.Image}}'
    echo
    echo === host commit vs container ===
    HOST_HEAD=\$(git -C /home/jimbotracey_gmail_com/wiki rev-parse HEAD)
    echo host HEAD = \$HOST_HEAD
    echo
    echo === health endpoint ===
    docker exec wiki curl -s -o /dev/null -w 'HTTP %{http_code} (%{time_total}s)\n' \
      http://localhost:5005/admin/health
    echo
    echo === file drift ===
    for f in agent.py app.py live_ingestor.py templates/chat.html templates/doc_view.html static/style.css; do
      h=\$(sha256sum /home/jimbotracey_gmail_com/wiki/\$f 2>/dev/null | awk '{print \$1}')
      c=\$(docker exec wiki sha256sum /app/\$f 2>/dev/null | awk '{print \$1}')
      if [ \"\$h\" = \"\$c\" ]; then echo OK \$f; else echo DRIFT \$f; fi
    done
    echo
    echo === recent container logs ===
    docker logs wiki --tail 20 2>&1 | head -30
  "
```

## Output

Highlight any container that's not "Up (healthy)", any file in DRIFT
status, any non-200 health status, and any ERROR-level log lines.
Otherwise, "🟢 all green" + uptime.

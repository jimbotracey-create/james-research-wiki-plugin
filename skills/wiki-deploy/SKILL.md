---
name: wiki-deploy
description: Build the wiki Docker image with current host code, restart both wiki + live_ingestor containers, then commit and push to GitHub with a provided message. Use after editing any .py or template under /home/jimbotracey_gmail_com/wiki/ on the VM. Usage from user prompt - "/wiki-deploy <commit message>".
disable-model-invocation: true
---

# wiki-deploy

End the host-edit cycle in one shot: build → up → commit → push.

## Args

`$1..N` = the git commit message. Required.

## Procedure

1. **Confirm we have host changes**:
   ```bash
   gcloud compute ssh jimbotracey_gmail_com@wiki-pg --zone=australia-southeast1-a \
     --command="cd /home/jimbotracey_gmail_com/wiki && git status --short"
   ```
   If empty, abort with "nothing to deploy".

2. **Rebuild + restart both containers**:
   ```bash
   gcloud compute ssh jimbotracey_gmail_com@wiki-pg --zone=australia-southeast1-a \
     --command="cd /home/jimbotracey_gmail_com/wiki && \
                docker compose build wiki 2>&1 | tail -3 && \
                docker compose up -d wiki live_ingestor && \
                sleep 6 && \
                docker compose ps --format 'table {{.Name}}\t{{.Status}}'"
   ```

3. **Commit + push**:
   ```bash
   gcloud compute ssh jimbotracey_gmail_com@wiki-pg --zone=australia-southeast1-a \
     --command="cd /home/jimbotracey_gmail_com/wiki && \
                git add -A && \
                git commit -m '<MESSAGE>' && \
                git push origin main 2>&1 | tail -3"
   ```

4. **Smoke**: `curl -s -o /dev/null -w '%{http_code}' http://localhost:5005/admin/health`
   inside the container. Expect 200.

## Don't

- Don't include sensitive files in `git add -A` — the .env hook (in
  hooks.json) blocks .env edits separately, so accidental staging
  shouldn't be possible, but the wiki agent's `.git/` ignore list
  should already cover it.
- Don't restart only (no build) — the container uses a baked image,
  so restart skips the host file changes. See
  [[feedback_docker_rebuild]].

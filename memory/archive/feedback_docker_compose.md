---
name: docker-compose vs docker compose — local vs VM
description: Local machine uses docker-compose (v1 hyphenated); VM uses docker compose (v2 plugin)
type: feedback
originSessionId: 393726da-284f-423b-abb6-49fa9cf99efa
---
Use `docker-compose` (hyphenated, v1) on the local machine.
Use `docker compose` (space, v2 plugin) on the VM.

**Why:** Two different environments with different Docker installations.

**How to apply:** When giving commands to run locally, use `docker-compose`. When giving VM instructions, use `docker compose`.

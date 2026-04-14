# 02 — Multi-Stage Build

Same app as [01-simple-dockerfile](../01-simple-dockerfile/), rebuilt as a multi-stage Dockerfile.

**Stages:**
1. **Builder** (`python:3.7`) — installs dependencies into `/install` via `pip install --prefix=/install`.
2. **Final** (`python:3.7-slim`) — copies only `/install` over, drops all build tooling.

**Result:** ~150MB final image instead of ~900MB. No pip cache, no build garbage.

`Dockerfile.own` is the hand-written practice version; `Dockerfile` is the cleaned-up reference.

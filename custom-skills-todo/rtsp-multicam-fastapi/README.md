# rtsp-multicam-fastapi (TODO)

Placeholder for a custom Antigravity skill (`SKILL.md`) not present in `affaan-m/ECC`.

## Suggested Scope
- Multi-camera RTSP/RTMP ingest loops, reconnect backoff, and frame-dropping policies
- Bounded queues, backpressure, and freshness-age tracking between capture and inference workers
- FastAPI `lifespan` worker orchestration and WebSocket binary/JSON frame & alert streaming
- Alert cooldown/deduplication and graceful shutdown on Windows 11 and Linux edge nodes

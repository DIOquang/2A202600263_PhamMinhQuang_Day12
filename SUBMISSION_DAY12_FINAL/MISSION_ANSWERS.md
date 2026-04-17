# Day 12 Lab - Mission Answers

## Student Information
- Name: [Your Name]
- Student ID: [Your Student ID]
- Date: 2026-04-17

## Part 1: Localhost vs Production

### Exercise 1.1: Anti-patterns found in develop app
1. Hardcoded secret key in source code (`OPENAI_API_KEY`).
2. Hardcoded database URL with credentials.
3. Debug mode enabled by default (`DEBUG=True`).
4. Logging secrets to console (`print` includes API key).
5. No health check endpoint.
6. Fixed localhost binding (`host="localhost"`) and fixed port (`8000`).
7. `reload=True` in runtime path unsuitable for production.

### Exercise 1.2: Basic version run result
Command run:
```bash
python 01-localhost-vs-production/develop/app.py
```
Test run:
```bash
curl -X POST "http://localhost:8000/ask?question=Hello"
```
Response:
```json
{"answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận."}
```

Note: calling with JSON body (instead of query param) returns 422.

### Exercise 1.3: Comparison table (develop vs production)
| Feature | Basic | Advanced | Why Important? |
|---------|-------|----------|----------------|
| Config | Hardcoded constants | Environment-driven settings | Avoid secret leaks, easy per-environment config |
| Health check | Missing | `/health` + `/ready` | Needed for platform restart/routing decisions |
| Logging | `print()` plain text | Structured JSON logs | Better monitoring/searchability |
| Shutdown | Abrupt stop | Lifespan + SIGTERM handling | Prevent dropped in-flight requests |
| Network binding | `localhost` only | `0.0.0.0` | Required in containers/cloud |
| Port | Fixed `8000` | `PORT` env var | Cloud platform assigns port dynamically |
| CORS | Not controlled | Configurable middleware | Safer browser integration |

### Part 1 checkpoint status
- [x] Understand why hardcoded secrets are dangerous
- [x] Understand env var based config
- [x] Understand health/readiness role
- [x] Understand graceful shutdown concept

## Part 2: Docker

### Exercise 2.1: Dockerfile questions
1. Base image (develop): `python:3.11`
2. Working directory: `/app`
3. Why copy `requirements.txt` first: Docker layer caching, faster rebuilds when source changes.
4. `CMD` vs `ENTRYPOINT`:
   - `CMD`: default command, easy to override.
   - `ENTRYPOINT`: fixed executable, `CMD` usually provides arguments.

### Exercise 2.3: Multi-stage build understanding
- Stage 1 (`builder`): installs build dependencies and Python packages.
- Stage 2 (`runtime`): copies only runtime artifacts for smaller/cleaner image.
- Why smaller: no compilers/build tooling in final image.

### Exercise 2.2/2.4 runtime results
Current machine does not have Docker CLI (`docker: command not found`), so build/image-size/compose runtime tests are pending on a Docker-enabled environment.

### Part 2 checkpoint status
- [x] Dockerfile structure understood
- [x] Multi-stage benefit understood
- [x] Compose architecture understood from config
- [ ] Container runtime debug practice (`docker logs`, `docker exec`) pending Docker-enabled machine

## Part 3: Cloud Deployment

### Exercise 3.1 Railway
Pending actual deployment (requires Railway CLI login + account).

### Exercise 3.2 Render
Compared config intent:
- `railway.toml`: Railway service config and runtime settings.
- `render.yaml`: Render blueprint defining services/env/deploy settings.

### Exercise 3.3 Cloud Run (optional)
Pipeline files reviewed conceptually from lab docs; deployment not executed in this environment.

### Part 3 checkpoint status
- [ ] Deployed to at least one platform (pending)
- [ ] Public URL validated (pending)
- [x] Understand cloud env vars
- [x] Understand logs workflow

## Part 4: API Security

### Exercise 4.1: API key auth test (develop)
Server run:
```bash
AGENT_API_KEY=secret-key-123 uvicorn app:app --app-dir 04-api-gateway/develop --port 8014
```
Results:
- No key: `401` with message `Missing API key...`
- Wrong key: `403` with message `Invalid API key.`
- Correct key: `200` with answer payload.

### Exercise 4.2: JWT flow (production)
Server run:
```bash
uvicorn app:app --app-dir 04-api-gateway/production --port 8015
```
JWT login and call result:
- Valid credentials (`student/demo123`): token returned.
- Protected `/ask` with token: `200`.
- Invalid credentials: `401`.

### Exercise 4.3: Rate limiting test
Looped 12 calls with student token.
Observed statuses:
- Calls 1-9: `200`
- Calls 10-12: `429`

Example 429 body:
```json
{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
```

### Exercise 4.4: Cost guard notes
Implemented in provided production module via usage tracking and budget checks.
- Per-user budget enforcement (`402` when exceeded).
- Global budget guard (`503` when exceeded).
- Usage recording based on token estimates.

### Important bug fixed during practice
In `04-api-gateway/production/app.py`, middleware attempted `response.headers.pop(...)` and caused `500` for all requests on Starlette `MutableHeaders`.
Fixed to:
```python
if "server" in response.headers:
    del response.headers["server"]
```

### Part 4 checkpoint status
- [x] API key auth
- [x] JWT flow
- [x] Rate limiting
- [x] Cost guard logic

## Part 5: Scaling & Reliability

### Exercise 5.1: Health/readiness checks
Run and tested `05-scaling-reliability/develop/app.py` on port `8016`.
- `/health` returned `status: ok`
- `/ready` returned `ready: true`

### Exercise 5.2: Graceful shutdown
Code includes SIGTERM handler and lifespan shutdown wait loop for in-flight requests.
Local forced termination used for stop; full container-orchestrator SIGTERM behavior should be demonstrated in Docker runtime.

### Exercise 5.3: Stateless design
Reviewed production pattern using Redis-backed session/history (`05-scaling-reliability/production/app.py`) with in-memory fallback only for local demo.

### Exercise 5.4/5.5: Load balancing and stateless test script
Pending Docker runtime (`docker compose up --scale agent=3` and `test_stateless.py`) due missing Docker CLI in current environment.

### Part 5 checkpoint status
- [x] Health/readiness implemented
- [x] Graceful shutdown code path implemented
- [x] Stateless architecture understood
- [ ] Load-balancing runtime validation pending Docker-enabled machine
- [ ] Multi-instance stateless runtime test pending Docker-enabled machine

## Part 6: Final Project

### Production readiness checker result
Executed:
```bash
python 06-lab-complete/check_production_ready.py
```
Result: `20/20 checks passed (100%)` with message `PRODUCTION READY`.

### Summary
- Local execution and security/reliability functional tests completed.
- One production bug in Part 4 fixed.
- Docker/cloud runtime sections are prepared but pending execution on a machine with Docker and cloud login access.

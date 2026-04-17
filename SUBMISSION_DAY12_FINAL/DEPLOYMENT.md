# Deployment Information

## Public URL
- Pending deployment
- Fill after Railway/Render deploy: `https://your-agent-domain`

## Platform
- Target: Railway or Render
- Current status: Not deployed from this environment (cloud login required)

## Test Commands

### Health Check
```bash
curl https://your-agent-domain/health
# Expected: {"status": "ok"} or equivalent health payload
```

### API Test (with authentication)
```bash
curl -X POST https://your-agent-domain/ask \
  -H "X-API-Key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"question": "Hello"}'
```

### Auth Required Test
```bash
curl -X POST https://your-agent-domain/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "Hello"}'
# Expected: 401/403
```

## Environment Variables Set
- `PORT`
- `REDIS_URL`
- `AGENT_API_KEY`
- `LOG_LEVEL`
- `JWT_SECRET` (if using JWT flow)

## Local Validation Completed
- Part 1 basic/advanced run and endpoint tests passed
- Part 4 API key + JWT + rate limit tests passed
- Part 6 `check_production_ready.py`: 20/20 passed

## Screenshots Checklist
Store files under `screenshots/` and update links below.

- [ ] Deployment dashboard screenshot
  - Suggested filename: `screenshots/dashboard.png`
- [ ] Service running / logs screenshot
  - Suggested filename: `screenshots/running.png`
- [ ] Public URL test result screenshot
  - Suggested filename: `screenshots/test.png`

## Screenshot Links
- [Dashboard](screenshots/dashboard.png)
- [Service Running](screenshots/running.png)
- [Test Results](screenshots/test.png)

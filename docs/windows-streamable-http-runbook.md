# Windows Streamable HTTP Runbook

This runbook documents the local fix and the working startup/debug workflow for running MCP Memory Service over streamable HTTP on Windows.

## What Changed

Local branch: `non-blocking-io`

Base fix commit:
- `bdaaa00` - `refactor: convert blocking calls to async using asyncio.to_thread in sqlite_vec.py`

The fix moves blocking startup work in `src/mcp_memory_service/storage/sqlite_vec.py` off the event loop with `asyncio.to_thread(...)`:
- `_connect_and_load_extension()`
- ONNX model creation
- `SentenceTransformer(...)` constructors
- test `encode(...)` call used to detect embedding dimension

## What Was Verified

- Server starts on Windows in streamable HTTP mode.
- `GET /` returns `404 Not Found` once the server is ready.
- Authenticated `POST /mcp` returns `200 OK`.
- MCP `initialize` succeeds.
- Init-focused tests for the changed area passed locally.

## Important Mental Model

For this server:
- `000` from `curl.exe` means "not ready yet"
- `404` from `GET /` means "HTTP server is ready"
- `200` from authenticated `POST /mcp` means "MCP is working"

Do not treat silence in the server terminal as proof that startup is hung. On Windows, startup output can appear late or inconsistently.

## Start The Server

Open PowerShell in the repo root and run:

```powershell
cd "C:\Users\nancy bao\mcp-memory-service"
$env:PYTHONUNBUFFERED="1"
$env:LOG_LEVEL="INFO"
$env:MCP_STREAMABLE_HTTP_MODE="1"
$env:MCP_MEMORY_STORAGE_BACKEND="sqlite_vec"
.\venv\Scripts\python.exe -u -m mcp_memory_service.server
```

Notes:
- You do not need to activate the virtualenv first when calling `.\venv\Scripts\python.exe` directly.
- Startup timing can vary. A silent terminal does not necessarily mean failure.

## Readiness Check

In a second PowerShell window:

```powershell
while ($true) { curl.exe -s --max-time 1 -o NUL -w "%{http_code}`n" http://127.0.0.1:8765/; Start-Sleep 1 }
```

Interpretation:
- `000` = still starting
- `404` = ready

The readiness poller is more trustworthy than the server terminal output.

## Verify MCP

Create a request file:

```powershell
'{"jsonrpc":"2.0","method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"manual-test","version":"1.0"}},"id":1}' | Set-Content -Encoding utf8NoBOM .\mcp-init.json
```

Send the request:

```powershell
curl.exe -i --max-time 10 -X POST http://127.0.0.1:8765/mcp -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "Authorization: Bearer $env:MCP_API_KEY" --data-binary "@mcp-init.json"
```

Expected result:
- `200 OK`
- event-stream response containing MCP `initialize` result

## Troubleshooting Order

1. Start the server.
2. Start the readiness poller.
3. Ignore terminal silence until the poller result is clear.
4. If the poller flips from `000` to `404`, the server is fine.
5. If it stays `000` for about 3 to 5 minutes, suspect a real startup problem.
6. Only then use `Ctrl+C` on the server and inspect what flushes out.
7. If `/mcp` returns `400 Parse error`, suspect PowerShell JSON quoting. Use a file with `--data-binary "@mcp-init.json"`.
8. If `/mcp` returns `401`, auth is missing or wrong. Check `MCP_API_KEY`.
9. If `/mcp` returns `200`, the service is working.

## What Was Not Needed

The following were investigated but were not required to get the server working:
- rewriting `run_streamable_http`
- adding a `/health` endpoint
- adding explicit flush logic in logging

## Backup / Update Strategy

This setup is meant to be kept on a local branch and replayed onto future upstream updates if needed.

Recommended workflow later:

```bash
git checkout main
git fetch origin
git pull origin main
git checkout -b non-blocking-io-updated
git cherry-pick bdaaa00
```

If this branch is pushed to a personal fork, that fork becomes the off-machine backup for the fix and this runbook.

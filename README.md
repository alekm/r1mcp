# r1mcp

An [MCP](https://modelcontextprotocol.io) server that connects Claude to the [RUCKUS One](https://www.ruckusnetworks.com/products/ruckus-one/) cloud WiFi management platform. Ask natural-language questions and make live API calls against your R1 tenant directly from Claude Code or any MCP-capable client.

## How it works

The server exposes six tools that follow a deliberate discovery flow:

| Tool | Purpose |
|------|---------|
| `r1_list_groups` | Returns the full API surface (30 groups, 1349 endpoints) from a local index — no network call |
| `r1_get_docs(group)` | Returns full endpoint documentation for a group, plus any field notes for it |
| `r1_call(method, path, ...)` | Makes an authenticated live API call and returns the JSON response |
| `r1_fetch_all(method, path, ...)` | Pages through a list endpoint, works out its paging convention, and verifies completeness |
| `r1_wait_for_activity(request_id)` | Polls a 202's `requestId` to completion and reports per-device progress |
| `r1_field_notes(group)` | Verified real-world behavior the API spec does not document |

Every tool carries MCP tool annotations, so a client can tell the five read-only tools from `r1_call` — the one that writes, and which is marked non-idempotent because RUCKUS One has no idempotency key.

Authentication uses OAuth2 client credentials with automatic token caching and refresh. MSP tenants can pass `target_tenant_id` to `r1_call` to operate on a customer tenant.

### Field notes

`llm-docs/` is generated from the OpenAPI spec and says what endpoints exist. `field-notes/` is hand-maintained and covers what the spec leaves out — request fields that are required but marked optional, pagination conventions that differ per endpoint, and which call resolves data another one omits. The cross-cutting notes ride in the server instructions so they are always in context; per-group notes come back automatically with `r1_get_docs`. See [field-notes/README.md](field-notes/README.md).

### Guardrails in `r1_call`

- **Size** — oversized list responses are trimmed to whole rows with an explicit count of what was dropped, never silently. `count_only=True` returns totals and field names instead of rows.
- **Completeness** — when a response returns fewer rows than its own `totalCount`, that mismatch is called out. RUCKUS One uses three incompatible pagination conventions and ignores the wrong one silently. `r1_fetch_all` goes further: it probes which convention an endpoint honors, pages to the declared total, and stops with a warning if an endpoint repeats rows instead of paging — collecting further pages there would inflate the result with duplicates rather than extend it.
- **Retries** — 429 is retried with backoff (honoring `Retry-After`), and 5xx is retried for reads only. Writes are never retried on 5xx: RUCKUS One offers no idempotency key, and a repeated `DELETE` on a Property Management unit reissues its DPSK.
- **Async writes** — a `202` carries a `requestId` that is an activity ID. Responses say so and point at `r1_wait_for_activity`, which reports whether the config actually reached the devices or only the cloud.
- **Errors** — responses lead with the RUCKUS error code (`HTTP 400 PROPERTY-MANAGEMENT-001: ...`) rather than burying it in JSON.

## Setup

**1. Install dependencies**

Requires the MCP Python SDK 2.x (the 2026-07-28 spec) and Python 3.10+. A virtualenv is
recommended — SDK 2.0 removed `mcp.server.fastmcp`, so installing it system-wide will
break any MCP server on the machine still written against 1.x.

```bash
python3 -m venv .venv
./.venv/bin/pip install -r requirements.txt
```

**2. Configure credentials**

```bash
cp .env.example .env
```

Edit `.env` with your RUCKUS One OAuth2 credentials (from the R1 console under API Keys / OAuth2 Applications):

```
R1_CLIENT_ID=your_client_id
R1_CLIENT_SECRET=your_client_secret
R1_TENANT_ID=your_tenant_id
R1_REGION=na          # na, eu, or asia
# R1_MSP_ID=...       # uncomment if this is an MSP account
```

**3. Register with Claude Code**

Add to `~/.claude.json` under `mcpServers`:

```json
"ruckus-one": {
  "type": "stdio",
  "command": "/path/to/r1mcp/.venv/bin/python",
  "args": ["/path/to/r1mcp/server.py"]
}
```

Point `command` at the virtualenv's interpreter, not a bare `python3`, or the server
starts against whatever SDK happens to be on the system path.

Restart Claude Code to pick up the new server.

**4. Verify**

```bash
./.venv/bin/python server.py    # should exit cleanly
./.venv/bin/mcp dev server.py   # interactive smoke test
```

Note that over stdio the handshake negotiates `2025-11-25`. That is expected: the
2026-07-28 stateless wire protocol is negotiated over HTTP, so it only comes into play
if you run this server on `streamable-http` instead.

## Usage examples

```
List all venues in my tenant
Show me the wifi-services API docs
Create a new SSID named "CorpWiFi" with WPA3 on venue abc123
List all switches in venue xyz and show their port status
```

## Configuration reference

| Variable | Required | Default | Description |
|----------|:--------:|---------|-------------|
| `R1_CLIENT_ID` | ✓ | — | OAuth2 client ID |
| `R1_CLIENT_SECRET` | ✓ | — | OAuth2 client secret |
| `R1_TENANT_ID` | ✓ | — | Your R1 tenant ID |
| `R1_REGION` | | `na` | API region: `na`, `eu`, or `asia` |
| `R1_MSP_ID` | | — | MSP tenant ID (if operating as an MSP) |
| `R1_DOCS_PATH` | | `./llm-docs` | Path to the generated markdown docs |
| `R1_NOTES_PATH` | | `./field-notes` | Path to the hand-maintained field notes |
| `R1_MAX_RESPONSE_CHARS` | | `40000` | Cap on `r1_call` response size |
| `R1_TIMEOUT` | | `30` | Request timeout in seconds |

## API docs

The `llm-docs/` directory contains pre-generated markdown reference files for all 30 API groups (1349 endpoints, from the December 2026 spec). They are produced mechanically from the RUCKUS One Consolidated OpenAPI specification, which RUCKUS makes available to platform customers — if you have a newer spec, you can regenerate them with any OpenAPI-to-Markdown converter that emits one file per tag group plus an `INDEX.md`.

These files are third-party content and are **not** covered by this repository's MIT license. See [llm-docs/NOTICE](llm-docs/NOTICE).

## License

MIT for the server code and original repository content — see [LICENSE](LICENSE).

The `llm-docs/` directory is excluded from that grant; it reproduces documentation text authored by RUCKUS Networks and is redistributed for reference only. See [llm-docs/NOTICE](llm-docs/NOTICE) for terms.

RUCKUS, RUCKUS One, and RUCKUS Networks are trademarks of their respective owner. This project is an independent integration and is not affiliated with, endorsed by, or sponsored by RUCKUS Networks.

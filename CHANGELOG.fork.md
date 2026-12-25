# Fork changelog — akhavr/whatsapp-mcp

Changes on top of upstream [`lharries/whatsapp-mcp`](https://github.com/lharries/whatsapp-mcp).
One commit per concern on branch `master`. Upstream `main` is kept clean
so merges from new releases stay normal.

## `bridge: bump whatsmeow + ctx args + Go 1.26`

- `go.mod`: `go 1.24.1` → `go 1.26.0`; `whatsmeow` March 2025 pin → latest
  (`v0.0.0-20261221172530-a05cc9d48b9a`); `go-sqlite3 v1.14.24` → `v1.14.55`.
- Added `ctx` first-arg to the whatsmeow API calls that now require it:
  `client.Download`, `sqlstore.New`, `container.GetFirstDevice`,
  `client.GetGroupInfo`, `client.Store.Contacts.GetContact`.

**Motivation**. The upstream pin predates WhatsApp's `Database v6` roll-out.
With it, the bridge hits `WS error 1006 abnormal closure` immediately after
authentication. Bumping whatsmeow closes this *and* several later
protocol-ratchet regressions.

## `server: env-driven paths + SSE transport + bearer auth`

- `WHATSAPP_DB_PATH` and `WHATSAPP_BRIDGE_URL` environment overrides on the
  Python server (so `whatsapp.py` works when the bridge is in another
  container / another host).
- New `MCP_TRANSPORT=sse` mode: boot the FastMCP server as a Starlette app
  on `FASTMCP_HOST:FASTMCP_PORT` under uvicorn. Default stays `stdio`.
- Optional bearer-token gate via `MCP_BEARER_TOKEN`: a Starlette
  `BaseHTTPMiddleware` returns 401 if the `Authorization: Bearer …`
  header does not match. Trusted-network deployments (ZeroTier, Tailscale)
  can skip the token.

**Motivation**. A single bridge host serving multiple MCP clients
(different laptops, agents) needs the MCP server reachable over the
network. SSE is what FastMCP supports today without extra plumbing.

## `bridge: keep URL query string in directPath`

- `extractDirectPathFromURL` used to split on `?` and drop the query —
  but the query carries the CDN signature (`ccb`, `oh`, `oe`). Without
  it, WhatsApp CDN returns `403` on every media download.
- Fix: `net/url.Parse` and return `EscapedPath + "?" + RawQuery`.

**Motivation**. Matches upstream issue
[`#344`](https://github.com/lharries/whatsapp-mcp/issues/344) and
PR [`#361`](https://github.com/lharries/whatsapp-mcp/pull/361). Upstream
PR is still open; we fix locally so media isn't broken.

## `download_media: deterministic names + structured errors + metadata`

**Three fixes, one patch (they share the function and the response shape).**

### Deterministic file names

Old scheme: `<type>_<time.Now().Format("20060102_150405")>.<ext>` written
when the message was ingested. On a reconnect, WhatsApp delivers a batch
of offline messages in the same second → every file gets the same name
→ later downloads silently overwrite earlier ones. In our SQLite
`image_20261222_163937.jpg` was shared by **5 unrelated messages from
September 2026**.

New scheme: `store/<chat_jid>/<message_id>.<ext>` where `ext` is taken
from the stored filename, or defaulted per media type
(`image→.jpg`, `video→.mp4`, `audio→.ogg`). Re-downloading the same
message is now idempotent.

### Structured error codes

`downloadMedia` now returns `errCode` as part of the result tuple. The
HTTP response carries `error_code` alongside the human message. Codes
are short and stable:

| code | meaning |
|------|---------|
| `cdn_403` | WhatsApp CDN refused (most common: session needs re-pair) |
| `cdn_gone` | HTTP 404/410 — media retention expired |
| `cdn_other` | any other HTTP status from CDN |
| `decrypt_fail` | HMAC check failed |
| `length_mismatch` | downloaded size doesn't match metadata |
| `incomplete_metadata` | SQLite row missing key/sha/url |
| `unsupported_type` | media type not image/video/audio/document |
| `db_lookup` / `fs_mkdir` / `fs_abspath` / `fs_write` | internal plumbing errors |
| `not_media` | message has no media |
| `unknown` | anything else |

Codes are assigned in `classifyDownloadErr` by matching whatsmeow's error
strings; using `errors.Is` would be preferable once whatsmeow exports
distinct error types.

### Response enrichment

Success response gains `sha256` (hex), `size` (bytes), `mime`
(`image/jpeg`, `video/mp4`, `audio/ogg`; documents via
`mime.TypeByExtension`). MCP clients can verify integrity and content
type without re-stat-ing the file.

### Python side

- `whatsapp.py download_media` return type: `Optional[str]` → `Dict[str, Any]`.
  Passes the bridge response through verbatim (renaming only `path` → `file_path`).
  Requires `Dict, Any` in the `typing` import — missed in the first patch,
  added in a follow-up commit.
- `main.py download_media` MCP tool: now one line (`return whatsapp_download_media(...)`).
  All fields reach the agent.

**Motivation**. Three separate tickets we want closed; same function
touched by all three; splitting would've meant three fragile rebases.

## `read_media: inline base64 for remote MCP clients`

New MCP tool `read_media(message_id, chat_jid)` on the Python server.
It calls `download_media` internally to make sure the file is on disk,
then reads the file and returns its bytes inline as base64.

Fields on success: `content_base64`, `size`, `sha256`, `mime`,
`filename`, `file_path`. On files above the cap (default 10 MiB,
override via `WA_INLINE_MAX_BYTES`), `truncated: true` and
`error_code: "too_large_for_inline"` instead of `content_base64`;
all metadata is still returned.

**Motivation**. `download_media` returns a path on the bridge host.
Remote MCP clients connecting over SSE can't read that path — the
file is on the other side of the network. Base64 inline is enough
for images, voice, documents up to ~10 MiB; larger files
(video is the common case) will get a streaming HTTP endpoint in a
later patch.

## `media streaming endpoint on mcp-server`

New HTTP route `GET /media/{chat_jid}/{filename}` on the Starlette
app that FastMCP builds in SSE mode. Streams files from
`WA_STORE_ROOT` (default `/data/store`, the bridge's media volume)
using Starlette's `FileResponse`, which handles HTTP `Range`
natively — videos stream and resume cleanly.

Access control:
- The existing bearer middleware protects the route — no bypass.
- The handler joins `chat_jid/filename` under `WA_STORE_ROOT`,
  resolves symlinks, and rejects anything whose resolved path does
  not sit under the root (path-traversal guard).
- Starlette's router already rejects multi-segment path parameters,
  so a URL-encoded `..%2F` cannot smuggle extra segments past the
  template.

New env:
- `MCP_PUBLIC_URL` — when set, `download_media` and `read_media`
  include `media_url: {MCP_PUBLIC_URL}/media/{chat_jid}/{filename}`
  in their responses. Clients can hit that URL directly. In the
  shipped Dockerfile it defaults to `http://10.243.231.20:8901`
  (the ZT-only MCP server address).
- `WA_STORE_ROOT` — override the media volume root (default
  `/data/store`).

**Motivation**. `read_media` caps inline content at 10 MiB; video
regularly exceeds that. A streaming endpoint with Range is the
right primitive for large media and lets clients do partial
downloads, resume, and simple `<video src=...>` embedding.

## `bridge + server: reply quote + mentions metadata`

Preserves the `ContextInfo` whatsmeow already decodes but the bridge
used to drop. On every incoming and history-synced message the
bridge now stores four extra columns on `messages`:

- `quoted_message_id` — StanzaID of the message this one replied to
- `quoted_sender` — JID of the quoted message's sender (Participant)
- `quoted_content` — text preview of the quoted body (first
  Conversation / ExtendedTextMessage.Text)
- `mentions` — JSON array of mentioned JIDs

The migration is idempotent: `ALTER TABLE … ADD COLUMN` runs on
every start; existing DBs pick up NULLs for old rows and fresh
values from the next received message onward.

`getContextInfo()` tries the ContextInfo slot on every common
message type (text, image, video, audio, document, sticker), so a
reply carrying media sets the quote fields too, not only text replies.

Python side: `Message` dataclass now carries `quoted_message_id`,
`quoted_sender`, `quoted_content`, `mentions`. `list_messages` and
`get_message_context` both select and return them, so MCP clients
finally see which post "Approved" was threaded under.

**Motivation**. `Me: Approved` without a quote is unactionable for a
bot operator. The data was always on the wire — we just weren't
persisting it.

## Known follow-ups (not yet patched)

- Refactor `classifyDownloadErr` to use `errors.Is` once whatsmeow
  exports typed errors.
- Audit logging of `Denied(path)` on the circus-mcp side — unrelated
  but same observability theme (see this fork's parent repo
  `devopsautomator/hosts/yoga14.md`).
- Open equivalents of patches 3-7 upstream once we observe that
  lharries/whatsapp-mcp accepts PRs.

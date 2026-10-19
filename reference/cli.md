# `videoscript` CLI reference

Every command accepts `--json` (stable machine-readable shape) and `--base <url>`
(point at a different deployment). Progress and warnings go to stderr and are
silenced automatically when stdout is not a TTY.

## Authentication

| Command | What it does |
|---|---|
| `videoscript auth login --token <key>` | Verifies the key against the API and stores it for this machine. The key is never echoed. |
| `videoscript auth status` | Prints the identity, scopes, expiry, per-key budget and where the credential came from (`file` or `env`). |
| `videoscript auth logout` | Forgets the credential locally only; the key stays valid on the server. |
| `videoscript auth revoke` | Revokes the key on the server (works from anywhere, no browser needed) and clears it locally. |

Environment: `VIDEOSCRIPT_API_TOKEN` (wins over the stored credential),
`VIDEOSCRIPT_API_BASE`, `VIDEOSCRIPT_CONFIG_DIR`.
Credential file: `%APPDATA%\videoscript\credentials.json` (Windows) or
`~/.config/videoscript/credentials.json`, owner-only permissions.

## Transcriptions

| Command | Notes |
|---|---|
| `transcribe create <url> [--wait] [--timeout <s>] [--idempotency-key <k>] [--output <file>]` | Returns 202 and a task id. `--wait` follows it to the end and writes the transcript (`--output` to choose the file). |
| `transcribe get <id>` | One read of the status: `queued`, `processing` (+ `stage`), `succeeded`, `failed`. Never contains transcript text. |
| `transcribe wait <id> [--timeout <s>]` | Polls until terminal. The timeout stops LOCAL waiting only; the cloud task keeps running. |
| `transcribe list [--limit <n>] [--offset <n>]` | Recent tasks with paging metadata (`nextOffset` is `null` on the last page). |
| `transcript get <id> [--format json\|txt\|markdown\|srt\|vtt] [--output <file>\|-]` | Defaults to `txt` and a file next to the working directory. `--output -` prints to stdout. |
| `credits` | Total, permanent and monthly Credits with the membership expiry. |

## Output shapes (`--json`)

- `transcribe create` / `get` / `wait` → one task object: `id`, `status`
  (`queued|processing|succeeded|failed`), optional `stage`, `sourceUrl`,
  `platform`, `title`, `durationSec`, `chargedCredits`, `createdAt`,
  `completedAt`, `errorCode`, `errorMessage`. `create` also echoes
  `idempotencyKey`.
- `transcript get --format json` → `{ id, text, segments: [{ start, end, text }] }`.
- `transcribe list` → `{ transcriptions: [...], limit, offset, nextOffset }`.
- `credits` → `{ credits: { total, permanent, membership, membershipExpiresAt } }`.

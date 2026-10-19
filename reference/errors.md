# Error codes and what an agent should do

The service returns a stable machine code in `errorCode`. The CLI maps it to an
exit code, prints the code on stderr, and retries `429`/`503` twice by itself
following `Retry-After`.

| Code | Exit | Retry? | What it means | What to tell the user |
|---|---|---|---|---|
| `api_key_invalid` | 3 | no | The key is missing, malformed, expired or revoked. | Sign in again: create a key on the website and run `videoscript auth login`. |
| `auth_required` | 3 | no | The session behind the call is not valid. | Same as above. |
| `invalid_request` | 2 | no | A field is wrong (the response names it). | Report which field and fix the call. |
| `not_found` | 4 | no | No such task, or it is not this account's. | Check the id; tasks from another account look identical on purpose. |
| `rate_limited` | 5 | **yes** | Too many calls for this key in the current minute. | Wait for the reported `Retry-After`, then continue. |
| `queue_full` | 5 | **yes** | The processing queue is saturated. | Retry shortly; do not submit more work. |
| `insufficient_credits` | 6 | no | The account has too few Credits for this task. | Say the balance is exhausted; **never** attempt a purchase. |
| `api_key_budget_exceeded` | 6 | no | This key reached the Credits budget its owner set. | Suggest raising the key budget or using another key. |
| `invalid_url` | 7 | no | The URL is malformed or not a public single item. | Ask for a direct link to one episode/video. |
| `unsupported_platform` | 7 | no | The host is not one of the five supported platforms. | Name the supported platforms. |
| `private` / `paid` / `drm` / `region` | 7 | no | The content needs a login, a purchase, DRM or a region workaround. | Explain the product boundary and stop; no proxy or cookie tricks. |
| `duration_too_long` | 7 | no | The media exceeds the length limit. | Suggest a shorter item. |
| `spotify_*` / `bilibili_*` | 7 | no | Platform-specific refusal (non-episode link, multi-part without `?p`, unavailable). | Give the specific fix the message describes. |
| `internal_error` | 1 | yes (once) | Something on our side broke. | Retry once; if it persists, report it with the task id. |
| `not_completed` | 1 | no | The transcript was requested before the task finished. | `videoscript transcribe wait <id>` first. |

## Rules an agent must not break

1. Never retry a non-retryable code — retrying a `7` just wastes the user's time.
2. Never work around a content restriction (no proxies, cookies, downloads).
3. Never buy Credits, delete tasks or attempt admin actions.
4. Never paste a whole long transcript into the conversation; write it to a file
   and read only the part the user asked about.

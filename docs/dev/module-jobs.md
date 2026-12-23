---
title: "Jobs Module (notify_worker/jobs.py)"
module: "jobs"
repo: "demo-worker"
status: "approved"
reviewed_by: "khanhpc@smartosc.com"
owner: "dev-lead@shoplite.local"
template: "dev/module-detail@1.0.0"
source_hash: "sha256:v1:ce6b2c79a2b9f21b61ef74edaa21b7548594e4aeedcc5006d0effeb6961dbdce"
sources:
  - "notify_worker/__main__.py:22"
  - "notify_worker/__main__.py:23"
  - "notify_worker/__main__.py:30"
  - "notify_worker/__main__.py:33"
  - "notify_worker/config.py:11"
  - "notify_worker/config.py:12"
  - "notify_worker/jobs.py:11"
  - "notify_worker/jobs.py:15"
  - "notify_worker/jobs.py:16"
  - "notify_worker/jobs.py:19"
  - "notify_worker/jobs.py:22"
  - "notify_worker/jobs.py:23"
  - "notify_worker/jobs.py:26"
  - "notify_worker/jobs.py:28"
  - "notify_worker/jobs.py:30"
  - "notify_worker/jobs.py:32"
  - "notify_worker/jobs.py:36"
  - "notify_worker/jobs.py:39"
  - "notify_worker/jobs.py:40"
  - "notify_worker/jobs.py:42"
  - "notify_worker/jobs.py:45"
  - "notify_worker/jobs.py:49"
  - "notify_worker/jobs.py:51"
  - "notify_worker/jobs.py:52"
  - "notify_worker/outbox.py:12"
  - "notify_worker/templates.py:5"
  - "notify_worker/templates.py:11"
---

# Jobs Module (notify_worker/jobs.py)

## Purpose
`notify_worker/jobs.py` owns the per-cycle domain orchestration of `notify-worker` (`demo-worker`). It normalizes ISO-8601 timestamps from `demo-api` (`orders-api`) to UTC (`parse_timestamp`), expires overdue `Pending` orders past the configured Payment Window (`expire_pending_orders`), dispatches unnotified status transition emails to `Notification Outbox` and acknowledges them in `demo-api` (`send_notifications`), and sequences both phases inside `run_once` so orders expired in a cycle are notified during that same cycle. HTTP transport, retries, template rendering, and file I/O are delegated to injected `client` and `outbox` dependencies and `templates.render`.

## Related features
| Feature (features.yaml) | Module's role |
| --- | --- |
| 3.5 Automated Unpaid Order Expiration | Implements `parse_timestamp` and `expire_pending_orders` to check `now - createdAt >= ttl`, expire overdue `Pending` orders, and skip HTTP `409` race conflicts |
| 4.1 Customer Status Email Templates & JSONL Outbox | Calls `templates.render` and `Outbox.send` inside `send_notifications` to emit rendered `Paid`, `Cancelled`, and `Expired` JSONL records |
| 4.2 Notification Delivery Tracking & Idempotency | Implements `send_notifications` (at-least-once outbox-before-ack and acknowledging non-notifiable statuses) and `run_once` same-cycle ordering |
| 5.1 Health Probes & Fault-Tolerant Worker Retries | Propagates non-409 expiration and notification errors back to `main()` so continuous mode retries on the next cycle while `--once` exits `1` |

## Design
```mermaid
flowchart TD
  Start["run_once(client, outbox, ttl)"] --> ExpStart["expire_pending_orders(client, now_utc, ttl)"]
  ExpStart --> List["client.list_orders('Pending')"]
  List --> Parse["parse_timestamp(order['createdAt']) -> UTC"]
  Parse --> Age{"now - createdAt < ttl?"}
  Age -->|"Yes"| NextPending["Continue to next Pending order"]
  Age -->|"No (>= ttl)"| CallExpire["client.expire(order['id'])"]
  CallExpire -->|"200 OK"| IncExp["expired += 1"]
  CallExpire -->|"ApiError 409"| LogSkip["log.info & continue"]
  CallExpire -->|"Non-409 ApiError / network error"| AbortExp["Re-raise (abort cycle)"]
  IncExp --> NextPending
  LogSkip --> NextPending
  NextPending --> NotifStart["send_notifications(client, outbox)"]
  NotifStart --> PendingNotif["client.pending_notifications()"]
  PendingNotif --> Render["templates.render(order)"]
  Render --> HasMsg{"message is not None?"}
  HasMsg -->|"Yes"| OutboxSend["outbox.send({orderId, status, **message}) & sent += 1"]
  OutboxSend --> Mark["client.mark_notified(order['id'])"]
  HasMsg -->|"No"| Mark
  Mark -->|"200 OK"| NextNotif["Continue to next unnotified order"]
  Mark -->|"Error"| AbortNotif["Propagate error (outbox already written; at-least-once)"]
  NextNotif --> Done["Return (expired, sent)"]
```

## Main functions
| Function | Input | Output | Source |
| --- | --- | --- | --- |
| `parse_timestamp` | `value: str` (UTC or offset-aware ISO-8601 timestamp, up to 7 fractional digits, optional trailing `Z`) | `datetime` normalized to `timezone.utc` with microsecond precision | notify_worker/jobs.py:11 |
| `expire_pending_orders` | `client`, `now: datetime`, `ttl: timedelta` | `int` count of successfully expired `Pending` orders | notify_worker/jobs.py:19 |
| `send_notifications` | `client`, `outbox` | `int` count of messages written to `outbox` | notify_worker/jobs.py:36 |
| `run_once` | `client`, `outbox`, `ttl: timedelta` | `tuple[int, int]` `(expired, sent)` after running expiration then notifications | notify_worker/jobs.py:49 |

## Integrations
| System | Protocol | Direction | Notes |
| --- | --- | --- | --- |
| demo-api | HTTP/JSON (REST polling) | Outbound | Invoked via injected `OrdersClient` for `list_orders("Pending")` (`notify_worker/jobs.py:22`), `expire(order["id"])` (`notify_worker/jobs.py:26`), `pending_notifications()` (`notify_worker/jobs.py:39`), and `mark_notified(order["id"])` (`notify_worker/jobs.py:45`) |
| local-jsonl-outbox | File I/O (UTF-8 JSONL) | Outbound | Invoked via injected `Outbox.send(...)` (`notify_worker/jobs.py:42`, `notify_worker/outbox.py:12`) before calling `mark_notified` |

## Configuration
| Variable | Default | Description |
| --- | --- | --- |
| `PENDING_TTL_MINUTES` | `30` | Payment Window duration in minutes loaded by `Config.from_env()` (`notify_worker/config.py:11`), converted to `timedelta` in `main()` (`notify_worker/__main__.py:23`), and compared against `now - parse_timestamp(order["createdAt"])` in `expire_pending_orders` (`notify_worker/jobs.py:23`). Must not be shorter than `orders-api`'s 30-minute payment window or `orders-api` returns `ORDER_NOT_DUE`. |
| `OUTBOX_PATH` | `outbox.jsonl` | Destination file path loaded by `Config.from_env()` (`notify_worker/config.py:12`), passed to `Outbox(config.outbox_path)` in `main()` (`notify_worker/__main__.py:22`), and written to by `send_notifications` via `outbox.send(...)` (`notify_worker/jobs.py:42`, `notify_worker/outbox.py:12`). |

## Errors & exceptions
- `ApiError` (`status == 409`): Caught in `expire_pending_orders` (`notify_worker/jobs.py:28`, `notify_worker/jobs.py:30`), logged at `INFO` with `order["id"]` and `err.code` (`notify_worker/jobs.py:32`), and skipped without incrementing `expired` or aborting the remaining `Pending` orders (covers concurrent payment/cancellation and `ORDER_NOT_DUE`).
- `ApiError` (`status != 409`), `urllib.error.URLError`, `TimeoutError` during expiration: Re-raised out of `expire_pending_orders` (`notify_worker/jobs.py:30`), aborting the rest of the expiration batch and preventing `send_notifications` from running in that cycle (`notify_worker/jobs.py:51`, `notify_worker/jobs.py:52`). Handled by `main()` (`notify_worker/__main__.py:30`), which logs the exception and either sleeps `POLL_SECONDS` (continuous loop) or raises `SystemExit(1)` (`--once`, `notify_worker/__main__.py:33`).
- `ApiError`, `urllib.error.URLError`, `TimeoutError`, or `OSError` during `send_notifications`: Not caught in `send_notifications` (`notify_worker/jobs.py:39`, `notify_worker/jobs.py:45`). Because `outbox.send(...)` runs before `client.mark_notified(...)` (`notify_worker/jobs.py:42`, `notify_worker/jobs.py:45`), a failure in `mark_notified` aborts the batch while leaving the already-emitted order unacknowledged in `demo-api` (at-least-once delivery on the next cycle).
- `ValueError` / `KeyError`: Unhandled if `parse_timestamp` receives malformed ISO-8601 input (`notify_worker/jobs.py:15`) or if an order payload omits required keys such as `createdAt`, `id`, `status`, `customerEmail`, or (for `Paid` orders) `total` (`notify_worker/jobs.py:23`, `notify_worker/templates.py:5`, `notify_worker/templates.py:11`).

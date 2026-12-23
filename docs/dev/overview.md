---
title: "Notify Worker Solution Overview"
repo: "demo-worker"
status: "approved"
reviewed_by: "khanhpc@smartosc.com"
owner: "dev-lead@shoplite.local"
template: "dev/solution-overview@1.0.0"
source_hash: "sha256:v1:958ab22fa86ee618af0f22fd6457ad6484ddf228e68a2dbcfe657e2659cae119"
sources:
  - "notify_worker/__init__.py:1"
  - "notify_worker/__main__.py:14"
  - "notify_worker/__main__.py:15"
  - "notify_worker/__main__.py:19"
  - "notify_worker/__main__.py:26"
  - "notify_worker/__main__.py:30"
  - "notify_worker/__main__.py:33"
  - "notify_worker/__main__.py:35"
  - "notify_worker/client.py:8"
  - "notify_worker/client.py:17"
  - "notify_worker/client.py:20"
  - "notify_worker/client.py:29"
  - "notify_worker/client.py:35"
  - "notify_worker/client.py:37"
  - "notify_worker/client.py:48"
  - "notify_worker/client.py:60"
  - "notify_worker/config.py:5"
  - "notify_worker/config.py:6"
  - "notify_worker/config.py:16"
  - "notify_worker/jobs.py:11"
  - "notify_worker/jobs.py:16"
  - "notify_worker/jobs.py:19"
  - "notify_worker/jobs.py:28"
  - "notify_worker/jobs.py:36"
  - "notify_worker/jobs.py:41"
  - "notify_worker/jobs.py:49"
  - "notify_worker/outbox.py:6"
  - "notify_worker/outbox.py:12"
  - "notify_worker/outbox.py:14"
  - "notify_worker/templates.py:1"
  - "notify_worker/templates.py:5"
  - "notify_worker/templates.py:10"
  - "tests/test_jobs.py:53"
---

# Notify Worker Solution Overview

## Purpose & Scope
Notify Worker (`notify-worker`, Python package `notify_worker` in repo `demo-worker`) is a Python 3.11+ standard-library background polling CLI for ShopLite. Running either continuously (default every `15` seconds via `POLL_SECONDS`) or for a single cycle (`--once`), each cycle first expires unpaid `Pending` orders in `demo-api` (`orders-api`) whose age meets or exceeds `PENDING_TTL_MINUTES` (default `30` minutes), then polls unnotified status transitions, renders `VND`-formatted email messages for `Paid`, `Cancelled`, and `Expired` orders, appends them to a local UTF-8 JSONL `Notification Outbox` (`OUTBOX_PATH`, default `outbox.jsonl`), and acknowledges delivery via `POST /api/orders/{id}/notified`. It exposes no HTTP endpoints or `/health` probe, maintains no database of its own, and does not yet integrate with an external SMTP or transactional email provider (planned feature `4.3`).

## Architecture
```mermaid
flowchart TD
  CLI["notify_worker.__main__ (CLI loop / --once)"] --> Cfg["config.Config (env vars)"]
  CLI --> Jobs["jobs.run_once (expire -> notify)"]
  Jobs --> Client["client.OrdersClient (urllib, retries)"]
  Jobs --> Templates["templates.render & format_vnd"]
  Jobs --> OutboxMod["outbox.Outbox"]
  Client -->|"GET/POST /api/orders/*"| Api["demo-api (orders-api)"]
  OutboxMod -->|"Append UTF-8 JSONL"| OutboxFile[("local-jsonl-outbox (outbox.jsonl)")]
```

## Technology Stack
| Layer | Technology | Purpose | Source |
| --- | --- | --- | --- |
| Runtime | Python 3.11+ (stdlib only) | Runs the background polling CLI with zero third-party packages | notify_worker/__main__.py:14 |
| CLI & Logging | `argparse`, `logging` | Parses `--once` flag and emits `INFO`/exception logs via `logging.basicConfig` | notify_worker/__main__.py:15 |
| Configuration | `dataclasses`, `os.environ` (`Config`) | Loads immutable env-var configuration (`ORDERS_API_URL`, `POLL_SECONDS`, `PENDING_TTL_MINUTES`, `OUTBOX_PATH`, `HTTP_RETRIES`) | notify_worker/config.py:5 |
| HTTP Client | `urllib.request`, `urllib.error` (`OrdersClient`) | Calls `demo-api` REST endpoints with 10s timeout, JSON error parsing (`ApiError`), and linear-backoff retries | notify_worker/client.py:17 |
| Output Sink | `json`, `pathlib.Path`, file I/O (`Outbox`) | Creates missing parent directories and appends UTC-timestamped UTF-8 JSONL notification records to `OUTBOX_PATH` | notify_worker/outbox.py:6 |
| Unit Tests | `unittest` (`JobsTest`) | Verifies timestamp parsing (7-digit fractions and non-UTC offsets), TTL expiration, HTTP 409 skipping, notification delivery, template rendering, outbox parent creation, and `--once` non-zero failure exit | tests/test_jobs.py:53 |

## Module Inventory
| Module | Path | Responsibility |
| --- | --- | --- |
| Package Root | notify_worker/__init__.py | Declares the `notify_worker` package docstring |
| CLI Entrypoint | notify_worker/__main__.py | Parses `--once`, configures logging and dependencies, and runs the fault-tolerant polling loop (exiting `1` on `--once` failure) |
| Configuration | notify_worker/config.py | Defines frozen `Config` dataclass and `from_env()` defaults for all 5 environment variables |
| HTTP Client | notify_worker/client.py | Implements `ApiError` and `OrdersClient` for `demo-api` endpoints with 5xx/network retries and fail-fast 4xx handling |
| Job Orchestration | notify_worker/jobs.py | Implements UTC-normalizing `parse_timestamp`, `expire_pending_orders`, `send_notifications`, and `run_once` (`expire` before `notify`) |
| Email Templates | notify_worker/templates.py | Implements `format_vnd` and `render` for `Paid`, `Cancelled` (with conditional `refundDue` SLA), and `Expired` statuses |
| Notification Outbox | notify_worker/outbox.py | Implements `Outbox.send` to ensure parent directories exist and append `sentAt`-stamped UTF-8 JSON lines to `OUTBOX_PATH` |
| Unit Tests | tests/test_jobs.py | Exercises `parse_timestamp`, `expire_pending_orders`, `send_notifications`, `render`, `format_vnd`, `Outbox`, and `--once` CLI failure handling |

## External Integrations
| System | Protocol | Direction | Source |
| --- | --- | --- | --- |
| demo-api | HTTP/JSON (REST polling) | Outbound | notify_worker/client.py:17 |
| local-jsonl-outbox | File I/O (UTF-8 JSONL) | Outbound | notify_worker/outbox.py:6 |

## Security & Cross-Cutting Concerns
- **Configuration & Defaults**: `Config.from_env` reads `ORDERS_API_URL` (`http://localhost:5080`, trailing `/` stripped), `POLL_SECONDS` (`15`), `PENDING_TTL_MINUTES` (`30`), `OUTBOX_PATH` (`outbox.jsonl`), and `HTTP_RETRIES` (`3`) (`notify_worker/config.py:16`). Integer values are converted without bounds validation (setting `HTTP_RETRIES <= 0` bypasses the request loop and raises `AssertionError` at `notify_worker/client.py:60`). Request `timeout=10` seconds and `backoff_seconds=1.0` are hardcoded in `OrdersClient` (`notify_worker/client.py:20`, `notify_worker/client.py:48`).
- **HTTP Resilience & Error Handling**: `OrdersClient._request` fails fast without retries on HTTP `< 500` responses (4xx) and retries HTTP `5xx`, `URLError`, and `TimeoutError` up to `retries` total attempts (default `3`) with linear sleep `backoff_seconds * attempt` (`1.0s`, then `2.0s`) (`notify_worker/client.py:37`). `expire_pending_orders` logs and skips HTTP `409` conflicts while propagating all other errors (`notify_worker/jobs.py:28`). `main()` catches cycle-level `Exception` errors and logs tracebacks so transient outages do not stop continuous polling; when `--once` is set, a caught cycle exception raises `SystemExit(1)` for a non-zero exit code while a clean cycle breaks and exits `0` (`notify_worker/__main__.py:26`, `notify_worker/__main__.py:30`, `notify_worker/__main__.py:33`, `notify_worker/__main__.py:35`).
- **Delivery Semantics & Outbox File I/O**: `send_notifications` writes each rendered message to `Outbox` before calling `mark_notified` (`notify_worker/jobs.py:41`), yielding at-least-once delivery if acknowledgment fails. `Outbox.send` creates missing parent directories via `Path(self.path).parent.mkdir(parents=True, exist_ok=True)` before opening `OUTBOX_PATH` in UTF-8 append mode (`ensure_ascii=False`), with no file locking or log rotation (`notify_worker/outbox.py:12`, `notify_worker/outbox.py:14`).
- **Authentication, Input Handling & Observability**: Requests to `demo-api` carry only `Accept: application/json` with no authentication headers, API keys, or custom TLS verification (`notify_worker/client.py:37`). While `list_orders` URL-encodes the `status` query parameter, `expire` and `mark_notified` interpolate `order_id` directly into URL paths without quoting (`notify_worker/client.py:29`, `notify_worker/client.py:35`). `parse_timestamp` normalizes both naive UTC and offset-aware ISO-8601 timestamps via `astimezone(timezone.utc)` (`notify_worker/jobs.py:16`), and `render` reads `order["total"]` only for `Paid` orders so non-`Paid` payloads omitting `total` return `None` or render safely (`notify_worker/templates.py:10`). Logging uses Python's standard `logging` module at `INFO` level (`notify_worker/__main__.py:19`); no `/health` endpoint, metrics exporter, or `SIGTERM` graceful-shutdown handler is present in code.

---
title: "Notify Worker Solution Overview"
repo: "demo-worker"
status: "draft"
owner: "dev-lead@shoplite.local"
template: "dev/solution-overview@1.0.0"
source_hash: "7f7eb33"
sources:
  - "notify_worker/__main__.py:14"
  - "notify_worker/__main__.py:26"
  - "notify_worker/client.py:17"
  - "notify_worker/client.py:37"
  - "notify_worker/config.py:6"
  - "notify_worker/jobs.py:18"
  - "notify_worker/jobs.py:35"
  - "notify_worker/jobs.py:48"
  - "notify_worker/outbox.py:5"
  - "notify_worker/templates.py:5"
---

# Notify Worker Solution Overview

## Purpose & Scope
Notify Worker (`notify-worker`) is a Python background polling daemon for ShopLite. On each polling cycle it expires unpaid `Pending` orders that have exceeded the 30-minute payment window, fetches orders with unnotified status transitions from `demo-api`, renders VND-formatted email messages, appends them to a local UTF-8 JSONL outbox file, and acknowledges delivery back to `demo-api`. It does not expose HTTP endpoints or connect to an external SMTP provider yet.

## Architecture
```mermaid
flowchart TD
  Worker[demo-worker Notify Worker] -->|GET/POST /api/orders/*| Api[demo-api Orders API]
  Worker -->|Append UTF-8 JSONL| Outbox[(local-jsonl-outbox outbox.jsonl)]
```

## Technology Stack
| Layer | Technology | Purpose | Source |
| --- | --- | --- | --- |
| Runtime | Python 3.11+ (stdlib only) | Runs the polling CLI with zero third-party dependencies | notify_worker/__main__.py:14 |
| HTTP Client | `urllib.request` (`OrdersClient`) | Calls `demo-api` with 10s timeout and linear-backoff retries | notify_worker/client.py:17 |
| Output Sink | Local UTF-8 JSONL file (`Outbox`) | Appends rendered customer emails to `outbox.jsonl` | notify_worker/outbox.py:5 |

## Module Inventory
| Module | Path | Responsibility |
| --- | --- | --- |
| CLI Entrypoint | notify_worker/__main__.py | Parses `--once`, loads config, and runs the fault-tolerant polling loop |
| Jobs | notify_worker/jobs.py | Orchestrates `expire_pending_orders`, `send_notifications`, and `run_once` |
| HTTP Client | notify_worker/client.py | Wraps `demo-api` endpoints with 5xx/network retries and `ApiError` parsing |
| Templates | notify_worker/templates.py | Renders VND-formatted email subjects and bodies for `Paid`, `Cancelled`, and `Expired` |
| Outbox | notify_worker/outbox.py | Appends timestamped JSON notification records to `OUTBOX_PATH` |
| Config | notify_worker/config.py | Reads `ORDERS_API_URL`, `POLL_SECONDS`, `PENDING_TTL_MINUTES`, `OUTBOX_PATH`, and `HTTP_RETRIES` |

## External Integrations
| System | Protocol | Direction | Source |
| --- | --- | --- | --- |
| demo-api | HTTP/JSON (REST polling) | Outbound | notify_worker/client.py:17 |
| local-jsonl-outbox | File I/O (UTF-8 JSONL) | Outbound | notify_worker/outbox.py:5 |

## Security & Cross-Cutting Concerns
`OrdersClient._request` retries network failures and HTTP 5xx errors with linear backoff (`backoff_seconds * attempt`) while failing fast on 4xx responses (`notify_worker/client.py:37`). The main loop catches and logs cycle exceptions so a transient outage never terminates the worker (`notify_worker/__main__.py:26`). No credentials or API keys are currently configured for `demo-api` calls.

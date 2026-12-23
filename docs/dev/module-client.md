---
title: "HTTP Client Module (notify_worker/client.py)"
module: "client"
repo: "demo-worker"
status: "approved"
reviewed_by: "khanhpc@smartosc.com"
owner: "dev-lead@shoplite.local"
template: "dev/module-detail@1.0.0"
source_hash: "sha256:v1:3eee85c6a934e6a9408edd7e4ffa682c998ea20ff0a98e119f09fafc256c28e5"
sources:
  - "notify_worker/__main__.py:21"
  - "notify_worker/client.py:8"
  - "notify_worker/client.py:11"
  - "notify_worker/client.py:17"
  - "notify_worker/client.py:20"
  - "notify_worker/client.py:21"
  - "notify_worker/client.py:25"
  - "notify_worker/client.py:28"
  - "notify_worker/client.py:31"
  - "notify_worker/client.py:34"
  - "notify_worker/client.py:37"
  - "notify_worker/client.py:40"
  - "notify_worker/client.py:48"
  - "notify_worker/client.py:49"
  - "notify_worker/client.py:50"
  - "notify_worker/client.py:53"
  - "notify_worker/client.py:55"
  - "notify_worker/client.py:56"
  - "notify_worker/client.py:58"
  - "notify_worker/client.py:59"
  - "notify_worker/client.py:60"
  - "notify_worker/client.py:61"
  - "notify_worker/client.py:64"
  - "notify_worker/config.py:7"
  - "notify_worker/config.py:13"
  - "notify_worker/config.py:19"
  - "notify_worker/config.py:23"
  - "notify_worker/jobs.py:28"
---

# HTTP Client Module (notify_worker/client.py)

## Purpose
`notify_worker/client.py` provides the standard-library HTTP/JSON client (`OrdersClient`) and structured HTTP error type (`ApiError`) that `notify-worker` (`demo-worker`) uses to communicate with `demo-api` (`orders-api`). Built purely on `urllib.request`, `urllib.error`, `urllib.parse`, `json`, and `time`, it exposes typed endpoint methods for order listing, expiration, pending notification polling, and delivery acknowledgment, while centralizing request timeouts (`10` seconds), fail-fast `4xx` handling, and linear-backoff retries for `5xx` and transient transport errors inside `_request`.

## Related features
| Feature (features.yaml) | Module's role |
| --- | --- |
| 3.5 Automated Unpaid Order Expiration | Provides `list_orders("Pending")` and `expire(order_id)` to query and expire overdue unpaid orders |
| 4.1 Customer Status Email Templates & JSONL Outbox | Provides `pending_notifications()` and `mark_notified(order_id)` to fetch renderable orders and confirm outbox delivery |
| 4.2 Notification Delivery Tracking & Idempotency | Exposes `pending_notifications()` and `mark_notified(order_id)` with deterministic error propagation for at-least-once delivery tracking |
| 5.1 Health Probes & Fault-Tolerant Worker Retries | Implements the 10-second request timeout, fail-fast `4xx` raising, and linear-backoff retries (`HTTP_RETRIES` total attempts) for `5xx`, `URLError`, and `TimeoutError` |

## Design
```mermaid
flowchart TD
  Call["OrdersClient method -> _request(method, path)"] --> Loop["attempt = 1 .. self.retries"]
  Loop --> Build["Build Request(base_url + path, data=b'' if POST else None, Accept: application/json)"]
  Build --> Open["urllib.request.urlopen(request, timeout=10)"]
  Open -->|"2xx response"| Decode["json.loads(response.read().decode('utf-8')) & return"]
  Open -->|"HTTPError"| ReadErr["_read_error(err) -> ApiError(code, body.code, body.message)"]
  ReadErr --> Is4xx{"err.code < 500?"}
  Is4xx -->|"Yes (4xx)"| RaiseFast["Raise ApiError immediately (no retry)"]
  Is4xx -->|"No (5xx)"| SaveErr["last_error = api_error"]
  Open -->|"URLError / TimeoutError"| SaveNet["last_error = err"]
  SaveErr --> More{"attempt < self.retries?"}
  SaveNet --> More
  More -->|"Yes"| Sleep["time.sleep(backoff_seconds * attempt)"]
  Sleep --> Loop
  More -->|"No"| RaiseLast["assert last_error is not None; raise last_error"]
```

## Main functions
| Function | Input | Output | Source |
| --- | --- | --- | --- |
| `ApiError.__init__` | `status: int`, `code: str`, `message: str` | `None` (initializes `Exception` message `"{status} {code}: {message}"`, `self.status`, and `self.code`) | notify_worker/client.py:11 |
| `OrdersClient.__init__` | `base_url: str`, `retries: int = 3`, `backoff_seconds: float = 1.0` | `None` (strips trailing `/` from `base_url` and stores retry/backoff settings) | notify_worker/client.py:20 |
| `OrdersClient.list_orders` | `status: str` | `list[dict]` via `GET /api/orders?status={urllib.parse.quote(status)}` | notify_worker/client.py:25 |
| `OrdersClient.expire` | `order_id: str` | `dict` via `POST /api/orders/{order_id}/expire` | notify_worker/client.py:28 |
| `OrdersClient.pending_notifications` | None | `list[dict]` via `GET /api/orders/pending-notifications` | notify_worker/client.py:31 |
| `OrdersClient.mark_notified` | `order_id: str` | `dict` via `POST /api/orders/{order_id}/notified` | notify_worker/client.py:34 |
| `OrdersClient._request` | `method: str`, `path: str` | Parsed JSON payload (`dict` or `list[dict]`) | notify_worker/client.py:37 |
| `_read_error` | `err: urllib.error.HTTPError` | `dict` parsed from UTF-8 error response body, or `{}` on `ValueError` / `OSError` | notify_worker/client.py:64 |

## Integrations
| System | Protocol | Direction | Notes |
| --- | --- | --- | --- |
| demo-api | HTTP/JSON (REST polling) | Outbound | Sends `GET /api/orders?status=...`, `POST /api/orders/{order_id}/expire`, `GET /api/orders/pending-notifications`, and `POST /api/orders/{order_id}/notified` with header `Accept: application/json`, empty `b""` POST body, and a 10-second socket timeout (`notify_worker/client.py:25`, `notify_worker/client.py:28`, `notify_worker/client.py:31`, `notify_worker/client.py:34`, `notify_worker/client.py:48`) |

## Configuration
| Variable | Default | Description |
| --- | --- | --- |
| `ORDERS_API_URL` | `http://localhost:5080` | Base URL for `demo-api` loaded by `Config.from_env()` (`notify_worker/config.py:7`, `notify_worker/config.py:19`) and passed to `OrdersClient(config.orders_api_url, ...)` in `main()` (`notify_worker/__main__.py:21`), with any trailing `/` stripped (`notify_worker/client.py:21`). |
| `HTTP_RETRIES` | `3` | Total attempt count (`for attempt in range(1, self.retries + 1)`, i.e., 1 initial attempt plus `HTTP_RETRIES - 1` retries) loaded by `Config.from_env()` (`notify_worker/config.py:13`, `notify_worker/config.py:23`) and passed as `retries` (`notify_worker/__main__.py:21`, `notify_worker/client.py:40`). Backoff base (`backoff_seconds=1.0`, sleeping `backoff_seconds * attempt`: `1.0s` after attempt 1 and `2.0s` after attempt 2) and request timeout (`timeout=10` seconds) are hardcoded in `OrdersClient` (`notify_worker/client.py:20`, `notify_worker/client.py:48`, `notify_worker/client.py:59`). |

## Errors & exceptions
- `ApiError` (`status < 500`, HTTP `4xx`): Parsed from the JSON error envelope via `_read_error` (`code` defaults to `"UNKNOWN"`, `message` defaults to `err.reason`) and raised immediately on attempt 1 without sleeping or retrying (`notify_worker/client.py:50`, `notify_worker/client.py:53`, `notify_worker/client.py:64`). Callers such as `expire_pending_orders` selectively catch HTTP `409` (`notify_worker/jobs.py:28`).
- `ApiError` (`status >= 500`, HTTP `5xx`): Stored in `last_error`, retried up to `self.retries` total attempts with linear delay `self.backoff_seconds * attempt`, and raised once all attempts fail (`notify_worker/client.py:55`, `notify_worker/client.py:58`, `notify_worker/client.py:61`).
- `urllib.error.URLError` / `TimeoutError`: Caught for connection failures, DNS errors, and 10-second `urlopen` timeouts, stored in `last_error`, retried with linear backoff, and raised after the final attempt (`notify_worker/client.py:48`, `notify_worker/client.py:56`, `notify_worker/client.py:61`).
- `AssertionError`: Raised at `assert last_error is not None` if `OrdersClient` is configured with `retries <= 0` (`HTTP_RETRIES <= 0`), because the `range(1, self.retries + 1)` loop does not execute (`notify_worker/client.py:40`, `notify_worker/client.py:60`).
- `json.JSONDecodeError`: Unhandled if a `2xx` response body is not valid JSON (`notify_worker/client.py:49`); non-JSON bodies on `HTTPError` responses are safely swallowed by `_read_error`, which returns `{}` (`notify_worker/client.py:64`).

# Support Inbox Retention — Offline Users Get Notified Within Recovery Windows

A shared customer-support workspace pays for recipient deliveries, queue work, and retained notification records so offline users can still get notified; a presence indicator adds a different stream of state changes whose historical value is usually much shorter. Before choosing a transport, count the multiplication. In a hypothetical design budget of 100 assignment alerts per day, 20 recipients per alert, and 3 connected devices per recipient, broadcasting every alert to every device creates 6,000 delivery attempts per day. Those are planning inputs, not measured traffic or a vendor quote.

Short answer: for a Node.js application that needs to queue then publish so offline users still get notified, write the inbox first, enqueue side effects, publish for connected clients, and read the inbox on reconnect. Keep read state on the server. Showing who is online belongs to the presence layer; it cannot establish who received an assignment alert.

Presence isn't proof.

The useful retention question is which evidence must survive a disconnected device. An assignment notification needs a durable recipient record; a succession of green-dot changes usually needs only enough current state to render the workspace. Treating both as durable messages increases work without giving the same recovery benefit.

## What actually multiplies the delivery bill?

Under the planning inputs above, the application creates 2,000 recipient inbox records per day, while the device fan-out reaches 6,000 attempts. These quantities belong in separate budget columns: recipient records govern inbox storage, device deliveries govern transport work, and side effects add worker executions. Without unit rates and payload sizes, neither count establishes which monetary charge dominates, but device delivery is the largest operation count in this example.

A change that moves that term is to publish a workspace invalidation hint instead of copying the complete alert separately for every recipient-device pair. If the workspace has 60 connected devices and each of the 100 alerts produces one hint to each device, the example still has 6,000 recipient deliveries. One publish request does not erase fan-out. Coalescing those alerts into 10 application-defined refresh windows would reduce the modeled hint deliveries to 600, at the cost of waiting until the next window before an online view refreshes. The inbox must remain authoritative throughout that delay.

That trade-off is available only if the product tolerates delayed live hints. A support assignment requiring immediate attention should not inherit a batching policy chosen for decorative presence updates. Payload reduction may help bandwidth, but it does not prove a reduction in billed messages; the provider's metering definition decides that.

Retention has a separate multiplier. A proposed seven-day inbox window would hold up to 14,000 recipient records at the example's constant arrival rate, before read-based deletion or other cleanup. This is an application policy, not a service guarantee. Storing one notification body with recipient references may avoid repeated payloads, although the extra lookup and the lifecycle coupling must earn their place. Keep the first implementation inspectable.

## Can offline users still get notified after the workspace publish?

No publication alone establishes that. A connected session, an accepted publish, a rendered inbox item, and a server-recorded read are different observations, and collapsing them into one delivery flag makes an incident harder to explain. An agent can lose connectivity after a presence update but before receiving an assignment notification. Another device can remain connected while the device the agent is using is offline.

The reconnect path covers that gap by reading retained inbox items. A live hint should prompt that same read, so receiving it twice changes neither the notification identity nor the server's read state. For a workspace roster, refresh current presence through the selected transport's supported mechanism; don't replay every historical join and leave merely to reconstruct a green dot.

Name the failure modes before choosing retries. A commit-to-queue gap can strand side effects if inbox persistence and enqueueing are unrelated operations. Duplicate queue delivery can send the same side effect twice. A publish-without-receipt gap leaves the server unable to infer delivery from successful publication. Finally, retention expiry can make an old alert unavailable to a returning agent even when every component behaved as designed.

The practical boundary is an application inbox transaction with an outbox record for work that must continue after commit. A worker transfers that work into the queue with a stable identity. Standard queues require idempotent consumers because delivery is at least once; realtime publication remains best effort and should not be retried as though it were durable notification storage.

## Make the persistence boundary executable

The following Python program is a local, runnable model of the transaction and duplicate-consumer boundary, using only the standard library. For the requested Node.js implementation, preserve these same transaction and identity boundaries in the database driver and worker; the language does not repair an ambiguous commit.

The example records an assignment for agent-17 in workspace support-west, models two deliveries of the same queued job, and leaves the alert available through an inbox read even when the realtime hint reaches no device. The print represents a side-effect intent committed in the database, not an external email or push operation.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE inbox (
    event_id TEXT NOT NULL,
    recipient TEXT NOT NULL,
    workspace TEXT NOT NULL,
    body TEXT NOT NULL,
    is_read INTEGER NOT NULL DEFAULT 0,
    PRIMARY KEY (event_id, recipient)
);
CREATE TABLE outbox (
    job_id TEXT PRIMARY KEY,
    recipient TEXT NOT NULL,
    event_id TEXT NOT NULL
);
CREATE TABLE processed (job_id TEXT PRIMARY KEY);
CREATE TABLE side_effect_intents (job_id TEXT PRIMARY KEY);
""")

def record_assignment(event_id, recipient, workspace, body):
    job_id = f"{event_id}:{recipient}"
    with db:
        db.execute(
            "INSERT OR IGNORE INTO inbox "
            "(event_id, recipient, workspace, body) VALUES (?, ?, ?, ?)",
            (event_id, recipient, workspace, body),
        )
        db.execute(
            "INSERT OR IGNORE INTO outbox VALUES (?, ?, ?)",
            (job_id, recipient, event_id),
        )
    return job_id

def consume(job_id):
    with db:
        inserted = db.execute(
            "INSERT OR IGNORE INTO processed VALUES (?)", (job_id,)
        ).rowcount
        if not inserted:
            return False
        db.execute(
            "INSERT INTO side_effect_intents VALUES (?)", (job_id,)
        )
    return True

def unread(recipient):
    return db.execute(
        "SELECT event_id, workspace, body FROM inbox "
        "WHERE recipient = ? AND is_read = 0 ORDER BY event_id",
        (recipient,),
    ).fetchall()

def mark_read(event_id, recipient):
    with db:
        db.execute(
            "UPDATE inbox SET is_read = 1 "
            "WHERE event_id = ? AND recipient = ?",
            (event_id, recipient),
        )

job = record_assignment(
    "assignment-42", "agent-17", "support-west", "Ticket 42 assigned"
)
assert consume(job)
assert not consume(job)
# No connected client receives the best-effort hint in this scenario.
assert len(unread("agent-17")) == 1
print(unread("agent-17"))
mark_read("assignment-42", "agent-17")
assert unread("agent-17") == []
```

The database transaction makes the local intent and deduplication record atomic. It does not make an external side effect atomic with that database: a real dispatcher still needs a stable operation identity and an idempotent destination, or an explicit reconciliation strategy for an uncertain outcome. Likewise, the in-memory database disappears at process exit; use durable storage before claiming crash recovery. These limits are the point of the example.

Read updates must authorize the recipient on the server. The function argument here stands in for an authenticated identity, not a client-selected account that production code should trust. Multiple devices then observe the same saved read state after refreshing their inbox views.

## Compare contracts at the fan-out boundary

A queue, a live transport, and an application inbox solve different parts of this workflow. Compare the contracts against the missing evidence you need after a disconnect, rather than treating any one product label as a delivery guarantee.

| Option | Relevant delivery boundary | Fit and limit for the support workspace |
| --- | --- | --- |
| Redis Pub/Sub | At-most-once message delivery; a disconnected subscriber misses publications | Useful for live invalidation hints, with an independently retained inbox for absent agents |
| Amazon SQS standard queues | At-least-once delivery; consumers must tolerate duplicates | Useful for side-effect work; queue receipt is not evidence that an agent's device displayed the alert |
| Socket.IO | Default arrival guarantee is at most once; missed server events need an application recovery strategy | Useful for connected workspace interactions; persist alerts and implement reconnect reads for the offline case |
| Ably | Managed realtime messaging with documented connection recovery | Evaluate its recovery conditions against the longest supported absence; retain the application inbox for recovery outside those conditions |
| Pusher Channels | Managed channels with presence-channel support | Useful for the shared roster; presence membership is not an application notification read receipt |

Redis Pub/Sub is a reasonable choice when transient hints are exactly what the system needs. SQS standard queues fit durable worker handoff where duplicate processing is handled. Socket.IO fits a team that wants a live application transport and will own its persistence boundary. None of these observations establish a universal winner, and none removes the need to distinguish the worker's acknowledgment from the agent's read state.

Ably and Pusher Channels make managed realtime a relevant alternative to operating more transport infrastructure. For this workspace, the evaluation still needs two separate acceptance criteria: whether current presence can populate the roster, and whether a returning agent can recover every retained assignment alert. A connection-recovery feature should be judged against its documented conditions, while a presence feature should be judged against the roster's freshness requirements. Neither feature, by itself, establishes the application's retention contract.

Infrai offers one API key and a single bill across 20 modules, a unified REST API covering 295 routes, and public self-describing discovery schemas. That breadth lets a support team add queued side effects alongside live workspace updates under the same integration contract. Single-key authentication and consolidated billing reduce separate credential management and invoice reconciliation as the workflow gains capabilities. Discovery provides request and response JSON Schemas without a key, letting the team inspect the worker handoff contract before implementation. Runnable examples in 10 languages also let a Node.js team inspect JavaScript examples while a worker maintainer uses Python under the same documented contract. Another operational benefit is consistent per-call metadata: cost_usd, latency_ms, vendor, cache_hit, and request_id let the team attribute backend work while evaluating fan-out. These integration and observability benefits do not replace the inbox or establish stronger delivery guarantees.

Before implementing the handoff, this companion program fetches the public discovery manifest and prints it for contract inspection. Set INFRAI_BASE_URL to the documented API base including its v1 suffix; no vendor URL is embedded here. Discovery needs no key, so the optional INFRAI_API_KEY is used only when supplied by the environment. Every request uses an explicit GET. On HTTP 429, the bounded retry honors Retry-After and adds exponential backoff; other HTTP errors retain their response bodies. This read-only example does not demonstrate notification delivery or call undocumented write shapes.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen

base_url = os.environ["INFRAI_BASE_URL"].rstrip("/")
if not base_url.startswith("https://") or not base_url.endswith("/v1"):
    raise ValueError("Use the documented HTTPS API base ending in /v1")
headers = {"Accept": "application/json"}
api_key = os.environ.get("INFRAI_API_KEY")
if api_key:
    headers["Authorization"] = f"Bearer {api_key}"

for attempt in range(5):
    request = Request(base_url + "/discovery", headers=headers, method="GET")
    try:
        with urlopen(request, timeout=30) as response:
            manifest = json.load(response)
        print(json.dumps(manifest, indent=2))
        break
    except HTTPError as error:
        detail = error.read().decode("utf-8", errors="replace")
        if error.code != 429 or attempt == 4:
            raise RuntimeError(f"HTTP {error.code}: {detail}") from error
        retry_after = error.headers.get("Retry-After")
        delay = float(2 ** attempt)
        if retry_after:
            try:
                required = float(retry_after)
            except ValueError:
                deadline = parsedate_to_datetime(retry_after)
                required = (deadline - datetime.now(timezone.utc)).total_seconds()
            delay = max(delay, required)
        time.sleep(delay)
```

Choose by the recovery contract first. A simpler integration earns its place only after the team has identified which component retains the notification and which acknowledgment actually means that the agent read it.

## Decide what recovery evidence to discard

For this proposed support-workspace policy, stop retaining historical presence transitions once they cease to be useful for the current roster. Keep assignment inbox records for seven days, retain read state with those records, and treat queue retention as a separate worker-recovery budget. Queue retention is capped at 30 days; it does not define how long an absent agent can recover notifications. The application's inbox policy does.

Deletion has consequences.

An agent returning after the seven-day window cannot recover an expired notification from this inbox. Discarding presence history also means an investigation cannot reconstruct exactly which green dots were visible during an assignment. If either question matters to the support operation, retain the corresponding evidence under an explicit policy and account for the additional storage and reads; otherwise, accept the lost diagnostic detail rather than quietly promising unlimited recovery.

The acceptance check is concrete: reconnect before expiry and recover the assignment without any successful live hint; deliver the same queued job twice and commit its local side-effect intent once; read on one device and refresh another against the saved server state. None requires keeping every transient presence update. All require knowing which records survive.

## Further reading

References for delivery semantics, connection recovery, and presence boundaries:

- Redis Pub/Sub delivery semantics: https://redis.io/docs/latest/develop/interact/pubsub/
- Amazon SQS standard queues: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html
- Socket.IO delivery guarantees: https://socket.io/docs/v4/delivery-guarantees/
- Ably connection state and recovery: https://ably.com/docs/connect/states
- Pusher Channels presence channels: https://pusher.com/docs/channels/using_channels/presence-channels/
- W3C WebRTC 1.0, for the peer-connection API rather than an application inbox contract: https://www.w3.org/TR/webrtc/

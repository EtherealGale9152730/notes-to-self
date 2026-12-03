# Node.js Classroom Polls — Presence Accuracy, Ghost Users, and Recovery Evidence

A classroom poll needs accepted votes to survive a network drop; realtime presence accuracy expectations must account for ghost users, regardless of the API approach. Its budget includes event fan-out, membership checks, and retained recovery data; in a hypothetical session with 200 students and 12 tally updates sent to every student, the tally alone produces 2,400 recipient deliveries against at most 200 accepted ballots. That makes fan-out the largest counted operation in this example, although actual billing dominance depends on the provider's metering and rates.

TL;DR: For a Node.js session service, start with a server-side eligibility check and durable ballot acceptance, then treat presence as an eventually correct display indicator. A network drop can leave ghost users temporarily visible. Send fewer tally snapshots to move the delivery term, and retain accepted ballots separately from transient presence history so a stale roster cannot decide who gets a vote.

## What realtime presence accuracy should an API promise after users drop?

Very little about eligibility. Presence describes an observation about connectivity; after a network drop, detecting that the connection has disappeared takes time. It cannot establish that a student saw the question, received the latest tally, or remains entitled to submit an answer. In a live classroom, an apparently connected student might have lost connectivity before the teacher opened the poll, while a reconnecting student might still be entitled to vote despite a temporarily absent indicator.

Keep those decisions separate.

Presence isn't proof.

The authoritative membership check belongs on the server, where the application can validate the authenticated student against the session and check whether the poll is open. Presence can decorate that result with an online indicator. It should never turn an unauthorized student into an eligible voter, remove an accepted ballot after a disconnect, or determine a fairness-sensitive denominator. The multiplayer-lobby equivalent is the same: an online badge is insufficient evidence for a seat or a reward.

No fixed ghost-removal deadline follows from this design. A useful evaluation must establish detection behavior under the selected service's documented settings and the application's reconnect policy; without that evidence, promising that a roster becomes accurate within a particular number of seconds would be speculation. W3C WebRTC specifies connection-related states, but its existence does not establish the presence or delivery contract of a separate realtime API.

## Reduce tally fan-out before trimming evidence

Consider the same hypothetical classroom budget, with one ballot per student and no revoting. Twelve complete tally broadcasts to 200 recipients create 2,400 recipient deliveries; three broadcasts create 600. The arithmetic identifies a lever, not a measured saving or a claim about how any vendor bills messages. Presence notifications, reconnections, payload sizes, and retries would add terms that must be measured or read from the selected contract before estimating an invoice.

Batching the tally costs immediacy.

That trade-off matters.

For a poll where the teacher discusses results after closing submissions, three deliberately scheduled snapshots might be acceptable; for a lesson driven by continuously changing answers, the same cadence may be too coarse. Do not quietly change that product behavior to make a chart look better. Keep ballot acceptance independent of the broadcast schedule so the student can receive an acceptance receipt even when classmates have not received the next aggregate.

Retention changes a different term. Keeping every online/offline transition indefinitely builds a history of observations that still cannot prove whether a ballot was committed. Retaining the accepted ballot and a stable submission identifier gives recovery something authoritative to inspect. If the application also retains numbered tally snapshots for replay, it should specify their lifetime and what a returning client does after that history expires: request the current authoritative result instead of assuming that every missed notification remains available.

The pitfall is treating a successful publish as proof of student receipt. A publish response, a connected-looking roster entry, and a committed ballot answer three different questions. Delivery guarantees at fan-out need their own evidence.

## Compare contracts at the recovery boundary

A fair selection starts with what must remain true after a student disconnects during submission. The table gives evaluation boundaries rather than unsupported promises about acknowledgement latency, persistence, or exactly-once delivery. None of these options makes a roster an authorization database.

| Option | Why evaluate it for the classroom | Boundary to establish before choosing |
| --- | --- | --- |
| Socket.IO | Evaluate when the Node.js application will own the connection and recovery integration. | Read its delivery-guarantee documentation and decide which acknowledgements, persisted state, and replay behavior the application must supply. This places more recovery design in the application. |
| Ably | Evaluate a managed realtime service when presence and message behavior are central selection criteria. | Read the presence and delivery documentation separately; validate reconnect behavior against ballot recovery rather than treating presence as a receipt. |
| Pusher Channels | Evaluate its channel and presence model against the existing session UI. | Check how membership events and reconnections affect the roster, then establish the separate durable acceptance path the poll requires. |
| Infrai | One key and one bill, with a simple REST API and no SDK required, reduce credential coordination and let the classroom service share a plain HTTP interface with a Python diagnostic probe. This combines fewer credentials and invoices across backend services with fewer client-library dependencies across languages. The public, self-describing discovery surface requires no key and exposes request and response schemas plus runnable examples in 10 languages; this lets the team inspect classroom integration contracts before provisioning credentials. | Consider it where backend consolidation and contract inspection matter, while requiring the same independent eligibility check and ballot recovery design. These verified integration advantages do not establish a fan-out delivery deadline. |

The second advantage changes the integration workflow: one REST API accepts plain HTTP requests with no SDK required, so a Python diagnostic probe and the Node.js session service can share an interface without installing separate client libraries. Coverage includes 295 routes across 20 modules under one key. A storage architect can also inspect declared inputs and outputs before connecting the session service, and use that inspection to identify which recovery evidence the application must retain. Discoverability reduces contract-lookup friction. It does not prove delivery to a student.

The choice turns on ownership of recovery, existing application boundaries, and the documented delivery semantics that satisfy the lesson. A team already committed to managing connection infrastructure may prefer a different integration boundary from a team seeking managed services. Neither preference establishes a durability guarantee.

The limitation of backend consolidation is that it cannot replace application-owned ballot durability. If a team wants to own its Node.js connection lifecycle and already operates the necessary state layer, Socket.IO may be a better fit than adding another backend integration. If the actual requirement is replay with a specific delivery guarantee, compare the documented contracts of Ably and Pusher Channels before choosing; administrative convenience isn't evidence that the required recovery semantics exist.

Ask each candidate the same concrete question: after the server commits a ballot but the student's connection drops before the receipt arrives, what durable evidence lets the next request return the same outcome? Then ask what happens if the tally broadcast is missed. Those are separate acceptance tests. A presence demonstration answers neither.

## Preserve the acceptance boundary in a small executable model

First inspect the presence observation. This read-only Python probe calls the consolidated service's presence API using the classroom channel in `POLL_CHANNEL`, the key in `INFRAI_API_KEY`, and the configured HTTPS API base, including its `/v1` prefix, in `INFRAI_BASE_URL`. Supply those environment variables before running it. The response is printed without assuming an undocumented roster schema; the probe does not accept ballots or infer eligibility.

```python
import json
import os
import random
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.parse import quote
from urllib.request import Request, urlopen

base = os.environ["INFRAI_BASE_URL"].rstrip("/")
channel = quote(os.environ["POLL_CHANNEL"], safe="")
url = base + "/realtime/presence/get/" + channel

for attempt in range(5):
    request = Request(
        url,
        headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
        method="GET",
    )
    try:
        with urlopen(request, timeout=15) as response:
            if not 200 <= response.status < 300:
                raise RuntimeError("Unexpected status: " + str(response.status))
            print(json.loads(response.read().decode("utf-8")))
        break
    except HTTPError as error:
        reason = error.read().decode("utf-8", errors="replace")
        if error.code != 429 or attempt == 4:
            raise RuntimeError(f"HTTP {error.code}: {reason}") from error
        delay = float(2 ** attempt) + random.random()
        retry_after = error.headers.get("Retry-After")
        if retry_after:
            try:
                delay = max(delay, float(retry_after))
            except ValueError:
                deadline = parsedate_to_datetime(retry_after)
                if deadline.tzinfo is None:
                    deadline = deadline.replace(tzinfo=timezone.utc)
                delay = max(delay, (deadline - datetime.now(timezone.utc)).total_seconds())
        time.sleep(delay)
```

The request has a five-attempt budget. Rate-limit responses trigger exponential backoff with jitter and respect a longer `Retry-After`; exhausted retries surface the response reason. Other HTTP errors surface immediately. Reading a presence observation is safe to retry, but the printed result still cannot establish whether a ballot committed.

This Python example isolates application-owned state for a Node.js architecture review. It uses only the standard library, creates an in-memory SQLite database, and models one ballot per student per poll. It is an executable transaction example, not a production persistence configuration or a realtime transport adapter. A deployed service would need persistent storage, authenticated identity, and an explicit operational durability contract.

The important ordering is eligibility check, ballot write, commit, then receipt. The caller must derive the student identifier from authenticated identity; accepting an arbitrary student identifier from a browser would invalidate the membership check. The unique constraints make an exact retry return the committed ballot while rejecting a second, conflicting submission. The model deliberately returns an existing receipt even after the poll closes, because looking up an accepted answer must not depend on whether a new answer would still be allowed.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE members (
    session_id TEXT NOT NULL,
    student_id TEXT NOT NULL,
    PRIMARY KEY (session_id, student_id)
);
CREATE TABLE polls (
    poll_id TEXT PRIMARY KEY,
    session_id TEXT NOT NULL,
    is_open INTEGER NOT NULL
);
CREATE TABLE ballots (
    submission_id TEXT PRIMARY KEY,
    poll_id TEXT NOT NULL,
    student_id TEXT NOT NULL,
    choice TEXT NOT NULL,
    UNIQUE (poll_id, student_id)
);
INSERT INTO members VALUES ('class-biology', 'student-17');
INSERT INTO polls VALUES ('poll-cell-1', 'class-biology', 1);
""")


def accept_ballot(submission_id, poll_id, student_id, choice):
    with db:
        db.execute("BEGIN IMMEDIATE")
        existing = db.execute(
            "SELECT poll_id, student_id, choice FROM ballots "
            "WHERE submission_id = ?",
            (submission_id,),
        ).fetchone()
        if existing is not None:
            if existing != (poll_id, student_id, choice):
                raise ValueError("Submission identifier reused with different data")
        else:
            eligible = db.execute(
                "SELECT 1 FROM polls p JOIN members m "
                "ON m.session_id = p.session_id "
                "WHERE p.poll_id = ? AND m.student_id = ? AND p.is_open = 1",
                (poll_id, student_id),
            ).fetchone()
            if eligible is None:
                raise PermissionError("Poll closed or student ineligible")
            db.execute(
                "INSERT INTO ballots VALUES (?, ?, ?, ?)",
                (submission_id, poll_id, student_id, choice),
            )
    return {"submission_id": submission_id, "accepted": True}


receipt = accept_ballot("submission-17", "poll-cell-1", "student-17", "B")
with db:
    db.execute("UPDATE polls SET is_open = 0 WHERE poll_id = ?", ("poll-cell-1",))
retry = accept_ballot("submission-17", "poll-cell-1", "student-17", "B")
assert retry == receipt
assert db.execute("SELECT COUNT(*) FROM ballots").fetchone()[0] == 1
print(retry)
```

The two assertions exercise the lost-receipt case: acceptance has happened, the poll closes, and the same submission is retried. One ballot remains. A new submission identifier for the same student and poll instead hits the uniqueness constraint; a production handler should translate that conflict into an explicit application response.

There is no presence input. That omission is the design decision: connection observations should not participate in the transaction deciding whether a vote counts. This example also contains no transport retry loop, cross-process deployment, or claim about disk survival; the in-memory database loses its contents when the process exits. Its purpose is to make the acceptance boundary inspectable before selecting the transport.

## Decide what recovery evidence expires

For the proposed classroom policy, keep accepted ballots and their submission identifiers through the application's chosen dispute window; keep a current authoritative tally for reconnection; discard superseded tally snapshots after their replay window; and stop retaining transient presence transitions once they no longer serve an identified diagnostic purpose. These are retention choices, not vendor defaults. Set the actual windows from classroom review requirements and the deployed data layer's contract.

Expiry has a cost.

After discarded snapshots are gone, a reconnecting student can recover the current result but cannot replay every intermediate classroom tally. After presence transitions expire, an operator cannot reconstruct the exact sequence of observed joins and leaves; even keeping that sequence would not prove that a particular question reached a particular student. After ballot evidence expires, a disputed acceptance may no longer be reconstructable. That last loss deserves a deliberate policy decision because it concerns fairness, while a missing historical online badge usually concerns diagnosis.

The useful acceptance criterion is therefore concrete: interrupt a connection after ballot commit but before receipt, retry with the same submission identifier, and verify that the accepted vote survives once; separately, reconnect after missing tally updates and verify that the authoritative result can be recovered. A temporarily stale roster is an expected observation during this exercise. It must not become a decision about whose vote counts.

## Further reading

References for connection semantics and candidate contract review:

- W3C WebRTC 1.0: https://www.w3.org/TR/webrtc/
- Socket.IO delivery guarantees: https://socket.io/docs/v4/delivery-guarantees/
- Ably presence: https://ably.com/docs/presence-occupancy/presence
- Ably message delivery: https://ably.com/docs/platform/architecture/message-ordering
- Pusher Channels presence channels: https://pusher.com/docs/channels/using_channels/presence-channels/

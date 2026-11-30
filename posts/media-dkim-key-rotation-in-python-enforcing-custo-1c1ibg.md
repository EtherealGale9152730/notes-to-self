# Media DKIM Key Rotation in Python: Enforcing Customer DNS Custody Before Retirement

A media publisher's internal admin console can schedule a DKIM key change, but a scheduled job cannot grant it permission to edit a customer's DNS zone. That custody boundary should determine the workflow before anyone chooses a rotation interval.

TL;DR: Schedule routine DKIM rotation and maintain a separate emergency process for suspected compromise. For platform-owned zones, automate publication and verification; for customer-owned zones, make customer publication an explicit prerequisite for changing the signing selector. Retire the previous public key only after the planned transition has evidence that it is safe. An incident should trigger an exception, not become the ordinary rotation calendar.

The useful design question is who can authorize each state change. For a media operation sending newsletters under several publication domains, a green task status is insufficient evidence that receivers can verify the next edition. Treat the DNS change as a publication workflow with retention obligations, and treat the private signing key as a separate asset whose custody must also be known.

## Who owns the zone when the next newsletter goes out?

Consider an illustrative console with two publications: a platform-operated digest using `digest.example` and a customer publication using `publisher.example`. These are example domains, not observations about a deployed service. The console can issue DNS changes for the first zone; for the second, its job is to produce the intended record and collect evidence that the customer's authorized operator published it. A person approving a newsletter is not necessarily the person authorized to change that publication's DNS. Combining those permissions would make the interface convenient while concealing the actual control boundary.

Custody comes first.

Record the publication, signing domain, current selector, proposed selector, zone owner, and party responsible for the signing key. For the example, call the selectors `edition_a` and `edition_b`. A selector identifies the DNS location used to retrieve a DKIM public key; it is not the private key, and possession of DNS editing rights does not itself establish possession of the signing key. These distinctions matter during handoff because the mail sender, the console operator, and the domain owner may be different parties.

RFC 7489 describes DMARC's use of authenticated identifiers and alignment with the message's visible From domain. That makes successful DKIM validation useful evidence, but it does not make every passing DKIM signature sufficient for DMARC: the relevant signing domain must also align. DMARC can also pass through aligned SPF. A console that watches only aggregate DMARC success could therefore overlook a broken DKIM transition.

## Should customer-owned DNS change the DKIM key rotation schedule?

A routine rotation should move through preparation, publication, verification, signing cutover, and retirement. Those are proposed application states, not DNS protocol states. Give each transition a responsible party and a stored observation; otherwise an approval made before a customer edits the zone can accidentally authorize a later cutover against different DNS data.

Publish the next selector before directing the sender to use it. Verify the expected public key at its DNS TXT name, then send controlled mail through each relevant sending path and inspect the resulting authentication evidence, including the signing domain and selector. A check of the authoritative DNS data answers a different question from a lookup through a recursive resolver: the latter can still reflect cached data. Neither observation alone establishes what every future receiver will see.

Do not equate a successful update request with worldwide visibility.

The scheduler should open a rotation task at the organization's chosen interval, while the transition gates decide when that task may advance. Neither the DMARC specification nor a generic admin-console design establishes a universally safe interval such as 30 or 90 days. Choose and document an interval under the organization's key-management policy; if a specific interval is required, obtain its justification from that policy and the actual sender's supported lifecycle rather than presenting it as a DMARC requirement.

Public-key retention needs its own decision. Mail already signed with the previous selector may still need verification after the sender switches, so deleting its DNS TXT record immediately can invalidate verification that would otherwise succeed. Establish the retirement window from the sending system's retry and queue behavior, the organization's verification requirements, and DNS caching behavior. A DNS TTL is a cache lifetime, not a bound on the lifetime of a queued message. Waiting one TTL does not prove that all old signatures have stopped arriving.

That resembles a storage retention problem: stopping new writes under an identifier does not establish that all readers have finished using it. The analogy helps define the retirement gate; it does not imply that DNS offers a transactional snapshot across receivers.

## Put the custody gate in the console

The following Python example implements a small policy check for the illustrative media console. Its fields describe evidence collected elsewhere; it does not query DNS, provision keys, or claim to validate a signature. A production controller would need to bind those observations to the exact domain, selector, key material, and change revision before trusting them.

```python
from dataclasses import dataclass
from typing import Literal


@dataclass(frozen=True)
class RotationEvidence:
    publication: str
    zone_owner: Literal["customer", "platform"]
    owner_approved: bool
    expected_key_observed: bool
    aligned_dkim_verified: bool
    revision: int


def authorize_cutover(
    evidence: RotationEvidence, expected_revision: int
) -> tuple[bool, str]:
    if evidence.revision != expected_revision:
        return False, "Evidence belongs to another change revision"
    if not evidence.owner_approved:
        return False, f"Awaiting {evidence.zone_owner} owner approval"
    if not evidence.expected_key_observed:
        return False, "Expected selector key has not been observed"
    if not evidence.aligned_dkim_verified:
        return False, "Controlled mail has not verified aligned DKIM"
    return True, "Cutover authorized for this revision"


example = RotationEvidence(
    publication="Customer weekly edition",
    zone_owner="customer",
    owner_approved=True,
    expected_key_observed=True,
    aligned_dkim_verified=False,
    revision=2,
)

assert authorize_cutover(example, expected_revision=2)[0] is False
```

The explicit refusal matters more than the happy path. Customer approval does not substitute for observed DNS data, and observed DNS data does not substitute for a controlled signing test. The example deliberately refuses a cutover even though the customer has approved and the expected key has been observed. It still lacks evidence from the mail path.

Store observations with timestamps and change revisions, and define when they must be refreshed. If a customer republishes a different key after the observation, a stored Boolean can become stale; this example is a policy sketch, so that freshness decision belongs in the controller around it. Keep an audit trail of the intended record, publication authorization, verification evidence, sender change, and retirement approval. Never place private key material in that audit record.

## Compare custody models after defining the gates

The principal trade-off is how much of the transition the platform can execute itself. Automation can reduce coordination work, but it should not erase the distinction between requesting a change and proving its result.

| Decision | Platform-owned zone | Customer-owned zone |
| --- | --- | --- |
| Publish the next selector | Console can execute through its authorized DNS integration | Customer's authorized operator must publish, unless separately delegated |
| Approve the change | Use the platform's change policy | Obtain approval under the customer's zone policy |
| Verify readiness | Observe expected DNS data and test the mail path | Apply the same checks after customer publication |
| Handle an overdue task | Escalate to the platform operator | Escalate to the named customer contact without silently cutting over |
| Retire the previous key | Platform can execute the approved deletion | Customer must execute or authorize deletion |

A customer-controlled zone gives the customer control over publication, which also makes its approval and response time part of the workflow. A platform-controlled zone permits tighter automation but puts more change authority in the platform's hands. Neither arrangement eliminates caching, sender configuration mistakes, or the need to retain the old public key during an ordinary transition.

Name failures precisely. Publication failure means the expected record is absent or wrong; stale evidence means a once-valid observation no longer supports the current revision; premature retirement means verification data was removed while it was still needed. A selector mismatch is different again: the sender signs with an identifier other than the one the workflow prepared. These distinctions make alerts actionable and prevent a single reassuring status from hiding several independent responsibilities.

Operational cost here includes customer coordination, review effort, and on-call attention. Measure how long tasks remain at each gate and how often they need intervention before deciding that more automation is justified. No price comparison can answer who is allowed to edit a customer's zone.

## Roll out routine rotation and rehearse the exception

Start with one controlled publication and exercise the refusal paths: absent customer approval, the wrong public key, a changed revision, and a message whose DKIM signature does not align. Inspect the audit record as well as the message. Then expand to a customer-owned zone with a named approver and a documented escalation path. Keep the initial rollout small enough that operators can inspect each transition.

For routine changes, preserve the previous verification path while proving the new one. For suspected private-key compromise, retaining the previous public key also preserves the ability to validate signatures made with that compromised key, so emergency retirement requires an explicit security decision about that exposure and the impact on legitimate mail. Removing a DNS record is not an instantaneous recall of cached copies. Rehearse who can stop signing, publish replacement data, authorize retirement, and contact the customer.

Schedule the work. Gate the transitions. A media console should make DNS custody visible at every irreversible step, with routine rotation driven by policy and emergency action driven by a documented incident decision.

## References

The DMARC authentication and alignment discussion uses RFC 7489. The console states and evidence gates above are a proposed application design; they are not rotation intervals mandated by that specification.

## Sources

- RFC 7489 — Domain-based Message Authentication, Reporting, and Conformance (DMARC): https://datatracker.ietf.org/doc/html/rfc7489

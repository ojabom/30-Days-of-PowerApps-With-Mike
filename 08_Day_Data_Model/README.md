# Day 8 — Designing the Data Model

**Estimated time:** 90 minutes

**Capstone milestone:** Approve the requests, categories and activity-history model before creating lists.

## Learning outcomes

- Identify entities, fields and relationships
- Separate configuration, transactions and history
- Define stable technical and user-facing keys
- Distinguish current state from historical snapshots

## Guided design

Map the process: requester submits → category resolves → approver decides → status changes → important events are recorded.

| Entity | Purpose | Example |
| --- | --- | --- |
| Request category | Reusable configuration | IT Support |
| Service desk user | Role configuration | Approver |
| Service request | Current transaction state | Replace damaged monitor |
| Request activity | Historical event | Changed to Approved |

Use SharePoint `ID` as the technical item key. Generate `RequestReference` only after creation. Never use `CountRows + 1`; concurrent users can receive the same value.

Open [SharePoint schema](../docs/sharepoint-schema.md). For every field ask: who supplies it, when can it change, is it required or sensitive, will users filter it, and is it configuration, current state or history?

Relationships:

```text
RequestCategories 1 ─── many ServiceRequests
ServiceDeskUsers  1 ─── one configured app identity
ServiceRequests   1 ─── many RequestActivities
```

Store `RequestStatus` as current state. Store `FromStatus` and `ToStatus` on activity records as event snapshots. Calculate request age from `SubmittedOn` rather than storing an ever-aging number.

## Verification

Walk through create, approve, reject, request-information and complete scenarios using only the proposed fields. Resolve gaps before Day 9.

## Exercises

- **Level 1 — Follow:** Classify every field by entity type.
- **Level 2 — Modify:** Model a service location and defend its field type.
- **Level 3 — Build:** Redesign a single list containing repeated categories and comma-separated history.

## Completion checklist

- [ ] Entities and relationships are clear
- [ ] Current state and history are separated
- [ ] Keys and ownership are documented
- [ ] Calculated duplicates were challenged

## Knowledge check

1. Why separate activity records? 2. Why is `CountRows + 1` unsafe? 3. When is a snapshot justified?

<details><summary>Suggested answers</summary>

1. Events must remain traceable. 2. Concurrent saves can collide. 3. When preserving what was true at an event or meeting a justified reporting need.

</details>

## Next

Day 9 implements the schema in SharePoint.

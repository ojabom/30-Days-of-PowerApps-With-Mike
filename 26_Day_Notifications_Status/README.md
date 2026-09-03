# Day 26 — Notifications and Status Updates

**Estimated time:** 105 minutes

**Capstone milestone:** Notify the right person and show a durable, trustworthy request timeline.

## Learning outcomes

- Separate transient, email and durable activity messages
- Create concise process notifications
- Display ordered activity history
- Prevent duplicate notifications during retries

## Guided build

In the flow, send requester email only after the corresponding SharePoint update succeeds. Include:

- Request reference and title
- New status
- A short decision comment when appropriate
- A safe app or item link
- The next action, if any

Do not include internal diagnostics or unnecessary personal data.

Create a deterministic notification marker or check the recorded transition before sending. A retry after “Approved” must not send a second approval email if no new transition occurred.

In the app, add `galRequestActivity.Items`:

```powerfx
SortByColumns(
    Filter(RequestActivities, Request.Id = gblSelectedRequest.ID),
    "PerformedOn",
    SortOrder.Descending
)
```

Validate delegation for the lookup filter in your environment. Display activity type, message, performer and time. Add an empty state: “No activity has been recorded yet.”

Refresh request and activity sources when the user explicitly opens or refreshes the detail. Do not poll continuously without a business requirement.

## Verification

Approve and reject separate test requests. Confirm one status update, one activity record and one intended email per transition.

## Exercises

- **Level 1 — Follow:** Add the activity gallery.
- **Level 2 — Modify:** Write useful approved and rejected email content.
- **Level 3 — Build:** Prove that a safe flow retry does not duplicate activity or email.

## Completion checklist

- [ ] Timeline is ordered and request-specific
- [ ] Emails contain a clear next action
- [ ] No diagnostic data is exposed
- [ ] Retry behaviour is tested

## Knowledge check

1. Which messages must be durable? 2. Why send after the update? 3. Why avoid continuous polling?

<details><summary>Suggested answers</summary>

1. Business events that form history. 2. So notification does not claim an uncommitted outcome. 3. It adds load and complexity without guaranteed value.

</details>

## Next

Day 27 measures and improves performance.

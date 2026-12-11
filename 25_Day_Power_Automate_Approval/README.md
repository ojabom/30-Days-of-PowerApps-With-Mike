# Day 25 — Power Automate Approval

**Estimated time:** 150 minutes

**Capstone milestone:** Send a saved request through a guarded, traceable single-step approval.

## Learning outcomes

- Trigger a flow from Power Apps with a stable item ID
- Retrieve authoritative SharePoint data
- Start and wait for an approval
- Handle approval, rejection and duplicate execution
- Return a concise result to the app

## Flow design

Create an instant cloud flow named `flwSubmitServiceRequest` with **Power Apps (V2)** trigger and numeric input `RequestID`.

Add these actions in this order. The order matters: an app waits a maximum of **120 seconds** for a flow to respond, and an approval usually takes far longer, so the flow must answer the app *before* it starts waiting.

1. **Get item** from `ServiceRequests` using `RequestID`.
2. **Guard condition:** continue only when status is Draft or Submitted and no decision has already been recorded.
3. **Get item** from `RequestCategories` using the request lookup ID.
4. Validate that an approver email exists; if not, **Respond to a PowerApp or flow** with `Succeeded = false` and a message, then **Terminate**.
5. Update status to Submitted only if required.
6. Create a Submitted activity.
7. **Respond to a PowerApp or flow** with `Succeeded`, `Status` (`Submitted`) and `Message`. The app gets its answer here and moves on; the flow keeps running.
8. **Start and wait for an approval** assigned to the configured approver.
9. Branch on the approval outcome.
10. Update request to Approved or Rejected with decision comment, person and timestamp.
11. Create the matching activity and send the requester an email (Day 26 builds on this).

Use the SharePoint ID as the flow input. Do not trust title, approver or status supplied by the client when the flow can retrieve them authoritatively.

From the app after a successful form save:

```powerfx
UpdateContext({ locSubmittingForApproval: true });
IfError(
    Set(
        gblApprovalResult,
        flwSubmitServiceRequest.Run(frmRequest.LastSubmit.ID)
    );
    UpdateContext({ locSubmittingForApproval: false });
    Notify(gblApprovalResult.message, NotificationType.Success),
    UpdateContext({ locSubmittingForApproval: false });
    Notify("The request was saved but approval could not start. Retry from the request.", NotificationType.Error)
)
```

Because the response comes before the approval, the app always shows “Submitted” straight away. The final decision arrives later through the request status (Day 26). An alternative is a separate flow triggered when the SharePoint item changes; use that if you need the approval to start even when the app is closed.

## Verification

Test approval, rejection, missing approver and repeated invocation. The same request must not create multiple active approvals.

## Exercises

- **Level 1 — Follow:** Complete one approval.
- **Level 2 — Modify:** Preserve rejection comments.
- **Level 3 — Build:** Add an idempotency guard and prove duplicate runs do not create duplicate approvals.

## Completion checklist

- [ ] Flow uses SharePoint ID
- [ ] Approver comes from authoritative configuration
- [ ] All outcomes update request and activity
- [ ] Duplicate invocation is guarded
- [ ] App handles flow-start failure

## Knowledge check

1. Why pass only the item ID? 2. What is idempotency? 3. When should approval be asynchronous?

<details><summary>Suggested answers</summary>

1. The flow retrieves trusted current data. 2. Repeating an operation has no unintended duplicate effect. 3. Always, for human approvals: an app only waits 120 seconds for a flow's response, so respond first and let the approval continue in the background.

</details>

## Next

Day 26 completes notifications and the status timeline.

## Official reference

- [Create and test an approval workflow](https://learn.microsoft.com/en-us/power-automate/modern-approvals)
- [Call flows from canvas apps (120-second limit)](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/working-with-flows)

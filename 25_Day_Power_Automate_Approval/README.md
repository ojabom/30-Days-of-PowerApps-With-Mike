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

Add these actions:

1. **Get item** from `ServiceRequests` using `RequestID`.
2. **Guard condition:** continue only when status is Draft or Submitted and no decision has already been recorded.
3. **Get item** from `RequestCategories` using the request lookup ID.
4. Validate that an approver email exists; terminate with a controlled failure if not.
5. Update status to Submitted only if required.
6. Create a Submitted activity.
7. **Start and wait for an approval** assigned to the configured approver.
8. Branch on the approval outcome.
9. Update request to Approved or Rejected with decision comment, person and timestamp.
10. Create the matching activity.
11. Respond to Power Apps with `Succeeded`, `Status` and `Message`.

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

Your flow may wait longer than an interactive app call permits. If so, use an asynchronous SharePoint-triggered design and show “Submitted” rather than waiting for the final decision in the app.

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

1. The flow retrieves trusted current data. 2. Repeating an operation has no unintended duplicate effect. 3. When waiting can exceed the interactive app request window or decisions occur later.

</details>

## Next

Day 26 completes notifications and the status timeline.

## Official reference

- [Create and test an approval workflow](https://learn.microsoft.com/en-us/power-automate/modern-approvals)

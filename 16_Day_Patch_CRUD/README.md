# Day 16 — Patch and CRUD

**Estimated time:** 105 minutes

**Capstone milestone:** Perform explicit, targeted updates without replacing the form unnecessarily.

## Learning outcomes

- Explain create, read, update and delete
- Use `Defaults`, `Patch`, `Remove` and the record returned by `Patch`
- Choose forms for broad edit experiences and `Patch` for targeted actions
- Avoid count-based identifiers

## Guided build

After a new form submission, assign a user-facing reference from the server ID. In `frmRequest.OnSuccess` (Day 18 extends this same formula with loading and error handling, so keep it intact):

```powerfx
Set(
    gblSelectedRequest,
    Patch(
        ServiceRequests,
        Self.LastSubmit,
        { RequestReference: "SR-" & Text(Self.LastSubmit.ID, "000000") }
    )
);
Notify("Request " & gblSelectedRequest.RequestReference & " created.", NotificationType.Success);
Back(ScreenTransition.UnCover)
```

Build a quick-title correction using an existing source record:

```powerfx
Set(
    gblSelectedRequest,
    Patch(
        ServiceRequests,
        gblSelectedRequest,
        { Title: Trim(txtQuickTitle.Text) }
    )
)
```

The returned record contains server-updated values; keep it rather than assuming the local copy is current.

Use `Patch(ServiceRequests, Defaults(ServiceRequests), {...})` only when you can supply every required field and correctly shape complex values. Attachments remain form-based in this challenge.

Do not hard-delete business requests by default. Prefer a governed Cancelled or Archived state. If practising `Remove`, use a disposable test record and explicit confirmation.

## Verification

Create two requests quickly. Their references must come from different SharePoint IDs. Update one title and confirm the other record is unchanged.

## Exercises

- **Level 1 — Follow:** Patch a simple existing field.
- **Level 2 — Modify:** Use the returned record to refresh the selected detail.
- **Level 3 — Build:** Design a safe cancel action and explain why it is preferable to deletion.

## Completion checklist

- [ ] Reference comes from the saved ID
- [ ] Base record originates from the data source
- [ ] Returned record is captured
- [ ] Destructive deletion is not the default workflow

## Knowledge check

1. Why use `Self.LastSubmit.ID`? 2. What does `Patch` return? 3. When is a form preferable?

<details><summary>Suggested answers</summary>

1. The server has assigned a unique ID. 2. The created or updated record. 3. For broad editable records, validation and attachments.

</details>

## Next

Day 17 makes submission rules explicit and usable.

## Official reference

- [Patch function](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-patch)

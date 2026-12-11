# Day 18 — Error Handling and Recovery

**Estimated time:** 105 minutes

**Capstone milestone:** Preserve user work and provide a safe recovery path after a failed operation.

## Learning outcomes

- Use `IfError`, `FirstError` and form error information
- Distinguish validation, permission, connection and service failures
- Prevent double submission
- Give users a retry path without exposing sensitive diagnostics

## Guided build

Create `locSaving` on the request screen. Submit action:

```powerfx
UpdateContext({ locSaving: true });
IfError(
    SubmitForm(frmRequest),
    UpdateContext({ locSaving: false });
    Notify("The request could not be submitted. Review the form and try again.", NotificationType.Error)
)
```

Because form completion is asynchronous, replace `frmRequest.OnSuccess` with this final version. It keeps the Day 16 reference assignment (only for new requests) and adds the loading reset:

```powerfx
UpdateContext({ locSaving: false });
Set(
    gblSelectedRequest,
    If(
        IsBlank(Self.LastSubmit.RequestReference),
        Patch(
            ServiceRequests,
            Self.LastSubmit,
            { RequestReference: "SR-" & Text(Self.LastSubmit.ID, "000000") }
        ),
        Self.LastSubmit
    )
);
Notify("Request " & gblSelectedRequest.RequestReference & " saved.", NotificationType.Success);
Back(ScreenTransition.UnCover)
```

> This is the version of `OnSuccess` the rest of the course uses. If you skipped Day 16, don't drop the `Patch`: without it new requests never get an `SR-` reference.

```powerfx
frmRequest.OnFailure = UpdateContext({ locSaving: false }); Notify(Coalesce(Self.Error, "Save failed."), NotificationType.Error)
```

Disable the submit control while `locSaving` is true and show a loading label. For a direct targeted update:

```powerfx
IfError(
    Patch(ServiceRequests, gblSelectedRequest, { Title: Trim(txtQuickTitle.Text) });
    Notify("Title updated.", NotificationType.Success),
    Notify("Update failed. Your entered value remains available; try again.", NotificationType.Error)
)
```

Do not display raw connector payloads, stack information or confidential data to ordinary users. Capture diagnostic context separately for support.

## Verification

Test a normal save, double-click, invalid record, lost permission or safe simulated failure. Confirm loading always clears and user input remains.

## Exercises

- **Level 1 — Follow:** Add a retry action.
- **Level 2 — Modify:** Add a user-safe support reference using a session-local timestamp or GUID.
- **Level 3 — Build:** Create an error matrix covering cause, message, retained work and recovery.

## Completion checklist

- [ ] Loading prevents duplicate submission
- [ ] Success and failure both clear loading
- [ ] User work survives failure
- [ ] Raw sensitive details are not shown

## Knowledge check

1. Can validation prevent network failure? 2. Why clear loading in both outcomes? 3. What should an error message contain?

<details><summary>Suggested answers</summary>

1. No. 2. Otherwise the screen can remain blocked. 3. What happened, what remains safe and what the user can do next.

</details>

## Next

Day 19 correctly reads and writes SharePoint complex fields.

## Official reference

- [IfError and related functions](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-iferror)

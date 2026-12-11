# Day 15 — Forms and Form Modes

**Estimated time:** 120 minutes

**Capstone milestone:** Create reliable new, edit and view modes for a request.

## Learning outcomes

- Configure `DataSource`, `Item` and form mode
- Use `NewForm`, `EditForm`, `ViewForm`, `SubmitForm` and `ResetForm`
- Understand data cards and update values
- Handle form success and failure

## Guided build

Insert `frmRequest` on `scrRequestForm`:

```powerfx
DataSource = ServiceRequests
```

```powerfx
Item = gblSelectedRequest
```

New-request action:

```powerfx
Set(gblSelectedRequest, Blank());
NewForm(frmRequest);
Navigate(scrRequestForm, ScreenTransition.Cover)
```

Edit action from a selected record:

```powerfx
Set(gblSelectedRequest, ThisItem);
EditForm(frmRequest);
Navigate(scrRequestForm, ScreenTransition.Cover)
```

View action uses `ViewForm(frmRequest)`. Save with `SubmitForm(frmRequest)`. Cancel with:

```powerfx
ResetForm(frmRequest);
Back(ScreenTransition.UnCover)
```

Set a first version of `frmRequest.OnSuccess` (Day 16 adds the request reference and Day 18 gives the final version):

```powerfx
Set(gblSelectedRequest, Self.LastSubmit);
Notify("Request saved.", NotificationType.Success);
Back(ScreenTransition.UnCover)
```

Set `OnFailure`:

```powerfx
Notify(Coalesce(Self.Error, "The request could not be saved."), NotificationType.Error)
```

Add only the intended fields. Unlock data cards only for a documented requirement, and preserve their `DataField` and `Update` mapping.

## Verification

Create a record, edit it, view it read-only and cancel an unsaved change. Check that the correct record remains selected.

## Exercises

- **Level 1 — Follow:** Add and reorder required fields.
- **Level 2 — Modify:** Show a mode-aware title using `frmRequest.Mode`.
- **Level 3 — Build:** Prevent navigation that would silently discard unsaved changes using `frmRequest.Unsaved`.

## Completion checklist

- [ ] New, edit and view use the correct mode
- [ ] Save runs only through the form
- [ ] Failure keeps the form available for correction
- [ ] Cancel discards changes deliberately

## Knowledge check

1. What does `NewForm` change? 2. Where is the saved record available? 3. Why avoid unnecessary card unlocking?

<details><summary>Suggested answers</summary>

1. The form enters New mode and uses defaults. 2. `Form.LastSubmit` in `OnSuccess`. 3. It makes generated mappings easier to break.

</details>

## Next

Day 16 introduces targeted updates with `Patch`.

## Official reference

- [Understand canvas-app forms](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/working-with-forms)

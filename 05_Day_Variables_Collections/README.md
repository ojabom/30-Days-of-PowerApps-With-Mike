# Day 5 — Variables and Collections

**Estimated time:** 90 minutes

**Capstone milestone:** Manage user, view and sample-request state without unnecessary variables.

## Learning outcomes

- Choose formulas, global variables, context variables or collections by scope
- Use `Set`, `UpdateContext`, `ClearCollect`, `Collect` and `Remove`
- Inspect state in Studio
- Avoid storing values that can always be calculated

## State guide

| Need | Choice |
| --- | --- |
| Always calculable | Formula or named formula |
| Needed across screens | Global variable with `Set` |
| Temporary screen state | Context variable with `UpdateContext` |
| Small in-memory table | Collection |
| Shared durable records | Connected data source |

## Guided build

On a temporary setup button:

```powerfx
Set(
    gblCurrentUser,
    { FullName: User().FullName, Email: Lower(User().Email) }
)
```

Set `scrRequests.OnVisible`:

```powerfx
UpdateContext({ locViewMode: "Compact", locShowFilters: false })
```

Toggle the view from a button:

```powerfx
UpdateContext({ locViewMode: If(locViewMode = "Compact", "Cards", "Compact") })
```

Append the `ClearCollect` formula from [`local-requests.powerfx`](../assets/sample-data/local-requests.powerfx) to the setup button. Set a temporary gallery’s `Items` to `colSampleRequests`.

On its row:

```powerfx
Set(gblSelectedRequest, ThisItem);
Notify("Selected " & ThisItem.RequestReference, NotificationType.Information)
```

Do not create `gblRequestCount`; use `CountRows(colSampleRequests)` because the value is derivable.

## Verification and mistakes

Initialise twice: `ClearCollect` must not duplicate records. Toggle twice: the view returns to Compact. Navigate away and back: screen-local state resets.

| Problem | Fix |
| --- | --- |
| Duplicate rows | Use `ClearCollect` for a known reset |
| Context value needed elsewhere | Use a global only if cross-screen scope is real |
| Collection treated as shared data | Move durable records to SharePoint |

## Exercises

- **Level 1 — Follow:** Collect one fictional request.
- **Level 2 — Modify:** Remove one selected local record after confirmation.
- **Level 3 — Build:** Document every variable’s owner, scope, initial value and reset point; remove derivable state.

## Completion checklist

- [ ] State types were created and inspected
- [ ] Reinitialising does not duplicate rows
- [ ] Selected record works across screens
- [ ] Saved as `Day 5 - Added intentional app state`

## Knowledge check

1. Why is a collection not a shared database? 2. Which function creates a global variable? 3. What should you prefer for an always-calculable value?

<details><summary>Suggested answers</summary>

1. It is local to the running app. 2. `Set`. 3. A formula rather than duplicate state.

</details>

## Next

Day 6 makes the app shell responsive.

## Official references

- [Variables in canvas apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/working-with-variables)
- [Data sources and collections](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/working-with-data-sources)

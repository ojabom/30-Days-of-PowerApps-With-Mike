# Day 12 — Galleries

**Estimated time:** 120 minutes

**Capstone milestone:** Build compact-list and card views with selection and empty states.

## Learning outcomes

- Configure gallery data, template and selection
- Use `ThisItem` safely
- Present the same records in compact and card formats
- Distinguish empty data from visible results

## Guided build

On `scrRequests`, add `galRequestsCompact` and set `Items` to `ServiceRequests`. Inside the template display:

```powerfx
ThisItem.RequestReference
```

```powerfx
ThisItem.Title
```

```powerfx
ThisItem.RequestStatus.Value
```

```powerfx
Text(ThisItem.SubmittedOn, "dd mmm yyyy")
```

On the row action:

```powerfx
Set(gblSelectedRequest, ThisItem)
```

Outside the gallery, show `gblSelectedRequest.Title` only when a record exists.

Duplicate the data presentation as `galRequestsCards`, redesign its template as a card and use the same `Items`. Set visibility:

```powerfx
galRequestsCompact.Visible = locViewMode = "Compact"
```

```powerfx
galRequestsCards.Visible = locViewMode = "Cards"
```

Keep Compact as the default. Add `conRequestsEmpty.Visible`:

```powerfx
IsEmpty(galRequestsCompact.AllItems) && locViewMode = "Compact"
```

Create the equivalent cards condition. The empty state must explain what happened and offer a useful action such as New request or Clear filters.

## Verification

Select several records, switch views and resize the app. Selection meaning, visible status text and row actions must remain clear.

## Common mistakes

| Problem | Fix |
| --- | --- |
| Every row shows one value | Use `ThisItem`, not the selected record, inside templates |
| Child action does not select the row | Use `Select(Parent)` when appropriate or set selection explicitly |
| Card view duplicates logic | Share one Items formula and selection pattern |
| Blank white area | Add a purposeful empty/no-results state |

## Exercises

- **Level 1 — Follow:** Add category and priority to each row.
- **Level 2 — Modify:** Add a visible selected-row treatment that meets contrast needs.
- **Level 3 — Build:** Design a mobile compact template without clipping or excessive height.

## Completion checklist

- [ ] Compact is default
- [ ] Both views show the same records
- [ ] Selection works
- [ ] Status is textual
- [ ] Empty state is clear

## Knowledge check

1. What does `ThisItem` mean? 2. Why keep both views on one query? 3. Why is blank space not an empty state?

<details><summary>Suggested answers</summary>

1. The current gallery template record. 2. To avoid inconsistent logic. 3. It gives no explanation or recovery action.

</details>

## Next

Day 13 adds search, filters and sorting.

## Official reference

- [Show items in a gallery](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/add-gallery)

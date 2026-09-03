# Day 13 — Search, Filter and Sort

**Estimated time:** 120 minutes

**Capstone milestone:** Let users find their requests and understand every active filter.

## Learning outcomes

- Compose search, filtering and sorting in one readable formula
- Handle blank and All selections
- Toggle sort direction
- Distinguish no records from no matching results

## Guided build

Add `txtSearchRequests`, `drpStatusFilter`, `drpPriorityFilter`, `btnSortRequests` and `btnClearFilters`. Include `All` as the first filter choice.

Set `btnSortRequests.OnSelect`:

```powerfx
UpdateContext({ locSortDescending: !locSortDescending })
```

Use this initial gallery formula, adapting `.Value`/`.Text` to the selected controls:

```powerfx
With(
    {
        query: Trim(txtSearchRequests.Value),
        status: drpStatusFilter.Selected.Value,
        priority: drpPriorityFilter.Selected.Value
    },
    SortByColumns(
        Filter(
            ServiceRequests,
            RequestedBy.Email = User().Email,
            status = "All" || RequestStatus.Value = status,
            priority = "All" || Priority.Value = priority,
            IsBlank(query) || StartsWith(Title, query) || StartsWith(RequestReference, query)
        ),
        "Created",
        If(locSortDescending, SortOrder.Descending, SortOrder.Ascending)
    )
)
```

Use the exact internal name for the created column shown by your source. Apply the same formula to both galleries.

Clear filters:

```powerfx
Reset(txtSearchRequests);
Reset(drpStatusFilter);
Reset(drpPriorityFilter);
UpdateContext({ locSortDescending: true })
```

Show active filters in text. If the source contains data but the gallery does not, display “No requests match these filters” and a Clear filters action. If the user truly has no records, display “You have not created a request yet” and New request.

## Verification

Test each filter alone, every filter together, blank search, partial beginning text, ascending/descending and clear. Day 14 determines whether every operation is delegable for your exact SharePoint fields.

## Exercises

- **Level 1 — Follow:** Add a priority filter.
- **Level 2 — Modify:** Show a count and human-readable filter summary.
- **Level 3 — Build:** Create a narrow-screen filter drawer with Apply and Clear actions.

## Completion checklist

- [ ] Combined filters return expected records
- [ ] Clear resets all state
- [ ] Empty and no-results messages differ
- [ ] Both gallery views use identical query logic

## Knowledge check

1. Why handle `All` explicitly? 2. Why use `With`? 3. Why separate empty from no results?

<details><summary>Suggested answers</summary>

1. It means do not restrict that dimension. 2. It names inputs and improves readability. 3. The causes and useful recovery actions differ.

</details>

## Next

Day 14 tests the formula for delegation and scale.

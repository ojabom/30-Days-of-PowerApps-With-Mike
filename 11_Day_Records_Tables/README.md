# Day 11 — Records and Tables

**Estimated time:** 90 minutes

**Capstone milestone:** Read, filter and shape connected request records with clear record scope.

## Learning outcomes

- Distinguish a record from a table
- Use dot notation, `ThisItem`, `ThisRecord` and `As`
- Apply `First`, `LookUp`, `Filter`, `ShowColumns` and `AddColumns`
- Recognise when table shaping affects delegation

## Guided build

Add temporary labels and inspect these results:

```powerfx
First(ServiceRequests).Title
```

```powerfx
LookUp(ServiceRequests, ID = gblSelectedRequest.ID).RequestReference
```

Create an active-category gallery:

```powerfx
SortByColumns(
    Filter(RequestCategories, IsActive = true),
    "SortOrder",
    SortOrder.Ascending
)
```

Make scope explicit in a request table:

```powerfx
Filter(
    ServiceRequests As request,
    request.IsArchived = false
)
```

For a small local collection, shape a new table:

```powerfx
ShowColumns(
    AddColumns(
        colSampleRequests As request,
        Summary,
        request.RequestReference & " · " & request.Title
    ),
    RequestReference,
    Title,
    Summary
)
```

`AddColumns` returns a new table; it does not modify the original. Do not assume a shaping formula remains delegable against SharePoint—Day 14 audits that boundary.

## Verification

Confirm `First` and `LookUp` return one record, while `Filter`, `ShowColumns` and `AddColumns` return tables. Select fields only after you know the shape.

## Common mistakes

| Problem | Fix |
| --- | --- |
| A table is supplied where a record is expected | Use `First` or `LookUp` with a justified rule |
| An identifier is ambiguous | Name the record scope with `As` |
| Original data does not change | Remember table-shaping functions return new values |

## Exercises

- **Level 1 — Follow:** Find one request by `RequestReference`.
- **Level 2 — Modify:** Add a local `Summary` column without changing the source.
- **Level 3 — Build:** Rewrite an ambiguous nested formula with named record scopes.

## Completion checklist

- [ ] I can state whether each formula returns a record or table
- [ ] Active categories sort correctly
- [ ] Record scope is explicit
- [ ] Saved as `Day 11 - Practised records and tables`

## Knowledge check

1. Does `Filter` return one record? 2. What does `As` improve? 3. Does `AddColumns` edit SharePoint?

<details><summary>Suggested answers</summary>

1. No, it returns a table. 2. Record-scope clarity. 3. No, it returns a shaped table value.

</details>

## Next

Day 12 builds the connected request galleries.

## Official reference

- [Tables and records](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/working-with-tables)

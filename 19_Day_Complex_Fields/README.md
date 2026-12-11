# Day 19 — Complex Fields and Relationships

**Estimated time:** 120 minutes

**Capstone milestone:** Correctly patch SharePoint choice, lookup and person values and create activity history.

## Learning outcomes

- Inspect complex field record shapes
- Read and patch choices and lookups
- Build a SharePoint person record when required
- Create related activity records

## Guided build

Read common values:

```powerfx
ThisItem.RequestStatus.Value
```

```powerfx
ThisItem.Category.Value
```

```powerfx
ThisItem.RequestedBy.DisplayName
```

Before wiring `cmbCategory`, check its selection mode. The **modern combo box selects multiple items by default** (`SelectMultiple = true`). `Category` is a single-value lookup, so set `SelectMultiple` to `false`; otherwise `cmbCategory.Selected` reads the first of several picks and the user can choose more than the column can store.

Patch choice and lookup values from approved controls:

```powerfx
Patch(
    ServiceRequests,
    gblSelectedRequest,
    {
        Priority: { Value: drpPriority.Selected.Value },
        Category: {
            Id: cmbCategory.Selected.ID,
            Value: cmbCategory.Selected.Title
        }
    }
)
```

Create an activity record. Confirm field names and person schema in your environment:

```powerfx
Patch(
    RequestActivities,
    Defaults(RequestActivities),
    {
        Title: "Request submitted",
        Request: { Id: gblSelectedRequest.ID, Value: Text(gblSelectedRequest.ID) },
        ActivityType: { Value: "Submitted" },
        ActivityMessage: "Request submitted for review.",
        ToStatus: "Submitted",
        PerformedOn: Now(),
        PerformedBy: {
            Claims: "i:0#.f|membership|" & Lower(User().Email),
            Department: "",
            DisplayName: User().FullName,
            Email: User().Email,
            JobTitle: "",
            Picture: ""
        }
    }
)
```

Some SharePoint lookup controls expect the target display value rather than the ID as `Value`. Inspect the generated form update record and data-source metadata; use the shape your source accepts.

## Verification

Patch one test record and inspect it in SharePoint. Confirm choice, category and person render as structured fields—not JSON-like text.

## Exercises

- **Level 1 — Follow:** Display all complex fields.
- **Level 2 — Modify:** Patch priority and category.
- **Level 3 — Build:** Create a related activity and retrieve the request’s ordered timeline.

## Completion checklist

- [ ] Record shapes were inspected
- [ ] Choice and lookup updates succeed
- [ ] Person value resolves in SharePoint
- [ ] Activity points to the correct request

## Knowledge check

1. Why does `.Value` appear often? 2. Why is a person not plain email text? 3. What establishes the activity relationship?

<details><summary>Suggested answers</summary>

1. Choice/lookup fields are records. 2. SharePoint expects a structured identity record. 3. The Request lookup’s target ID.

</details>

## Next

Day 20 adds attachments through their supported form pattern.

## Official reference

- [Understand data sources](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/working-with-data-sources)

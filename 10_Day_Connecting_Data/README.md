# Day 10 — Connecting to Data

**Estimated time:** 90 minutes

**Capstone milestone:** Connect all lists and add transparent refresh and connectivity feedback.

## Learning outcomes

- Distinguish connector, connection and data source
- Add SharePoint data sources
- Refresh related data deliberately
- Diagnose permission and wrong-site problems

## Guided build

In **Data → Add data**, select SharePoint, the approved connection and exact learning site. Add `RequestCategories`, `ServiceDeskUsers`, `ServiceRequests` and `RequestActivities`.

Prove each source with a temporary gallery whose `Items` is the source and whose template uses `ThisItem.Title`.

Add `lblConnectionStatus.Text`:

```powerfx
If(Connection.Connected, "Online", "Offline — current information may be unavailable")
```

Do not promise offline editing; this challenge does not implement SharePoint conflict resolution.

Add `btnRefreshRequests.OnSelect`:

```powerfx
IfError(
    Concurrent(
        Refresh(ServiceRequests),
        Refresh(RequestCategories),
        Refresh(ServiceDeskUsers),
        Refresh(RequestActivities)
    );
    Set(gblLastRefreshOn, Now());
    Notify("Information refreshed.", NotificationType.Success),
    Notify("Refresh failed. Check access and try again.", NotificationType.Error)
)
```

If Studio reports locale separators or result-type issues, follow its suggestions and test each branch. Display the last successful refresh:

```powerfx
If(
    IsBlank(gblLastRefreshOn),
    "Not refreshed during this session",
    "Last refreshed " & Text(gblLastRefreshOn, "dd mmm yyyy, hh:mm")
)
```

Do not copy full lists into collections without a measured reason. Collections can be stale, incomplete and change delegation behaviour.

## Common mistakes

| Problem | Fix |
| --- | --- |
| List not found | Verify exact site and list access |
| App works only for maker | Grant underlying SharePoint permission |
| Old values remain | Add purposeful `Refresh` |
| Slow startup | Remove unnecessary full-list preloads |

## Exercises

- **Level 1 — Follow:** Connect and display active categories.
- **Level 2 — Modify:** Disable refresh while offline and explain why.
- **Level 3 — Build:** Build a temporary diagnostics panel with connection, source and refresh information.

## Completion checklist

- [ ] All sources connect
- [ ] Read access was verified
- [ ] Refresh feedback is honest
- [ ] Underlying permissions are understood
- [ ] Saved as `Day 10 - Connected SharePoint data`

## Knowledge check

1. What is a connection? 2. Does app sharing grant list access? 3. Why avoid automatic full-list caches?

<details><summary>Suggested answers</summary>

1. An authenticated service instance. 2. No. 3. They can be incomplete, stale and memory-heavy.

</details>

## Next

Day 11 works with records, tables and record scope.

## Official references

- [Add data connections](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/add-data-connection)
- [Understand data sources](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/working-with-data-sources)

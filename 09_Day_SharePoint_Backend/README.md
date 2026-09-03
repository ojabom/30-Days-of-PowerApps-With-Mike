# Day 9 — Building the SharePoint Backend

**Estimated time:** 120 minutes

**Capstone milestone:** Create and verify the four SharePoint lists.

## Learning outcomes

- Create lists from a documented schema
- Configure lookup, choice, person and date fields
- Create parent lists before child lookups
- Add useful indexes and fictional test data

## Guided build

Use an approved non-production site and [the schema guide](../docs/sharepoint-schema.md).

1. Create `RequestCategories` first. Add the rows in [`categories.csv`](../assets/sample-data/categories.csv).
2. Create `ServiceDeskUsers`. Use [`service-desk-users.csv`](../assets/sample-data/service-desk-users.csv) only as fictional reference data.
3. Create `ServiceRequests`. Add simple columns, then the `Category` lookup to `RequestCategories:Title`.
4. Create `RequestActivities`. Add the `Request` lookup to `ServiceRequests:ID`.
5. Configure choice labels exactly as documented, person fields for one person, date-only versus date-time deliberately, and request attachments enabled.
6. Add the recommended indexes.
7. Use [`requests.csv`](../assets/sample-data/requests.csv) as fictional reference data. Resolve person and lookup values only after their targets exist.

For each list, create, edit, filter and delete a temporary verification item. Record the site, list names, internal field names, choice casing and attachment setting privately—never credentials.

## Common mistakes

| Problem | Fix |
| --- | --- |
| Lookup target missing | Create the parent list first |
| Encoded internal names | Create important fields without spaces initially |
| Person import fails | Use an approved resolvable tenant test user |
| Choice comparison fails | Match choice labels exactly |
| Large view fails later | Index important supported filters before growth |

## Exercises

- **Level 1 — Follow:** Create and verify all four lists.
- **Level 2 — Modify:** Build a SharePoint “My Active Requests” view.
- **Level 3 — Build:** Produce a private environment sheet of names, IDs, owners and retention assumptions.

## Completion checklist

- [ ] Column types match the schema
- [ ] Lookups resolve
- [ ] Filters are indexed
- [ ] Only fictional data is used

## Knowledge check

1. Why create categories first? 2. Why do internal names matter? 3. Does indexing make every formula delegable?

<details><summary>Suggested answers</summary>

1. The request lookup needs it. 2. Formulas and integrations may use them. 3. No; connector and operation support still determine delegation.

</details>

## Next

Day 10 connects the app to SharePoint.

## Official reference

- [Connect SharePoint to a canvas app](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/connections/connection-sharepoint-online)

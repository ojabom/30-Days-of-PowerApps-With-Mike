# Day 14 — Delegation

**Estimated time:** 120 minutes

**Capstone milestone:** Prove that request queries remain correct beyond tiny demonstration datasets.

## Learning outcomes

- Explain server-side delegation
- Identify warnings and unsupported operations
- Use the data-row-limit test
- Rewrite or document nondelegable requirements

## Core idea

A delegable query is translated and executed by the data source. A nondelegable query may retrieve only the first configured portion and then process locally, producing incomplete results without an obvious runtime error.

## Guided audit

1. Save a version before testing.
2. In Settings, temporarily set the data row limit to **1**.
3. Ensure a matching record is not the first SharePoint item.
4. Test the Day 13 search and filters.
5. Inspect blue underlines/yellow warning indicators and their exact messages.
6. Use Monitor if the result remains unclear.

Prefer supported patterns such as direct equality, `StartsWith` on supported text columns and `SortByColumns` on supported fields. Treat `Search`, substring `in`, `Distinct`, shaped tables and complex-field operations cautiously; support differs by connector and field type.

Start with the smallest query:

```powerfx
Filter(ServiceRequests, RequestedBy.Email = User().Email)
```

Then add status, priority, search and sorting one at a time. The first addition that introduces a warning identifies the requirement to redesign or document.

Do not “fix” delegation by raising the limit. The default is 500 and the setting now goes up to 10,000, but a bigger number only changes the size of a possibly incomplete subset. It's also slower to load.

## Decision record

For every nondelegable requirement document:

- Expected maximum volume
- User impact if results are incomplete
- Alternative formula or indexed field
- Possible server-side view/data-model change
- When Dataverse or another source should be considered

Return the data row limit to its agreed value after testing.

## Exercises

- **Level 1 — Follow:** Find and explain one delegation warning.
- **Level 2 — Modify:** Rebuild the gallery formula incrementally.
- **Level 3 — Build:** Write a decision record for full substring search against a large SharePoint list.

## Completion checklist

- [ ] Row-limit-1 test was performed
- [ ] Query was rebuilt one condition at a time
- [ ] Remaining limitations are documented
- [ ] No warning was hidden by increasing the limit

## Knowledge check

1. Why can nondelegation return believable but wrong results? 2. Does a collection need delegation? 3. Is raising the limit to 10,000 a scale solution?

<details><summary>Suggested answers</summary>

1. The local subset can contain valid-looking matches while omitting later records. 2. No, it is already local, but it may itself be incomplete. 3. No.

</details>

## Next

Day 15 creates the new, edit and view form experience.

## Official reference

- [Delegation overview](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/delegation-overview)

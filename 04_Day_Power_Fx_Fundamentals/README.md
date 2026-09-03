# Day 4 — Power Fx Fundamentals

**Estimated time:** 90 minutes

**Capstone milestone:** Calculate request guidance, target days and a readable summary.

## Today’s mission

Learn to reason about formulas as typed expressions rather than magic text. You will combine values, operators and functions into small, testable decisions.

## Learning outcomes

- Recognise text, number, Boolean, date, record and table values
- Use `If`, `Switch`, `With`, `Text`, `DateAdd` and `Coalesce`
- Read nested formulas from the inside out
- Match a formula’s result type to its property

## Guided build

Add `lblTargetDays.Text`:

```powerfx
With(
    { priority: drpPriority.Selected.Value },
    "Target response: " &
    Switch(
        priority,
        "Urgent", "same day",
        "High", "2 working days",
        "Normal", "5 working days",
        "Low", "10 working days",
        "select a priority"
    )
)
```

Add `lblTargetDate.Text`:

```powerfx
With(
    { days: Switch(drpPriority.Selected.Value, "Urgent", 0, "High", 2, "Normal", 5, "Low", 10, 5) },
    "Indicative date: " & Text(DateAdd(Today(), days, TimeUnit.Days), "dd mmm yyyy")
)
```

This is a calendar-day illustration. Do not call it a business-day calculation until weekends and holidays are deliberately handled.

Add `lblRequestSummary.Text`:

```powerfx
With(
    {
        cleanTitle: Trim(txtRequestTitle.Value),
        priority: Coalesce(drpPriority.Selected.Value, "Not selected")
    },
    If(
        IsBlank(cleanTitle),
        "Complete the title to generate a summary.",
        cleanTitle & Char(10) & "Priority: " & priority
    )
)
```

Set `lblUrgentWarning.Visible` to `drpPriority.Selected.Value = "Urgent"` and give it clear guidance. Test blank, space-only and valid titles with every priority.

## Common mistakes

| Symptom | Cause | Fix |
| --- | --- | --- |
| Expected text value | A whole record was supplied | Select its text field, such as `.Selected.Value` |
| Formula is difficult to debug | Too much was nested at once | Test each inner expression first |
| Target date skips no weekends | `DateAdd` adds calendar days | Describe the result honestly |

## Exercises

- **Level 1 — Follow:** Display the cleaned title length.
- **Level 2 — Modify:** Require 20 characters for Urgent and 8 for other priorities.
- **Level 3 — Build:** Return an SLA record containing `TargetDays`, `Message` and `NeedsAttention`, then display each field.

## Completion checklist

- [ ] Every formula returns the expected type
- [ ] Every priority branch was tested
- [ ] Blank values are handled
- [ ] Saved as `Day 4 - Added Power Fx request guidance`

## Knowledge check

1. When is `Switch` clearer than nested `If` statements?
2. What does `With` improve?
3. Why can `.Selected` fail in a text property?

<details><summary>Suggested answers</summary>

1. When one expression is compared with several known values. 2. It names intermediate values and reduces repetition. 3. `.Selected` is a record, not necessarily text.

</details>

## Next

Day 5 introduces intentional state with variables and collections.

## Official references

- [Power Fx overview](https://learn.microsoft.com/en-us/power-platform/power-fx/overview)
- [Operators and identifiers](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/operators)

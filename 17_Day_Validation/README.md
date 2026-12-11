# Day 17 — Validation

**Estimated time:** 105 minutes

**Capstone milestone:** Prevent incomplete and inconsistent submissions while explaining how to fix them.

## Learning outcomes

- Separate field rules from business rules
- Validate blank, length, date and conditional requirements
- Focus the first invalid field
- Use form validity without hiding useful explanations

## Guided build

Create local validation named values in the submit behaviour:

```powerfx
With(
    {
        titleValid: Len(Trim(txtRequestTitle.Text)) >= 8,
        descriptionValid: Len(Trim(txtRequestDescription.Text)) >= 20,
        requiredDateValid: IsBlank(dteRequiredBy.SelectedDate) || dteRequiredBy.SelectedDate >= Today(),
        urgentDetailValid: drpPriority.Selected.Value <> "Urgent" || Len(Trim(txtRequestDescription.Text)) >= 50
    },
    If(
        !titleValid,
        Notify("Use at least 8 meaningful title characters.", NotificationType.Error); SetFocus(txtRequestTitle),
        !descriptionValid,
        Notify("Describe the request in at least 20 characters.", NotificationType.Error); SetFocus(txtRequestDescription),
        !requiredDateValid,
        Notify("Required-by date cannot be in the past.", NotificationType.Error),
        !urgentDetailValid,
        Notify("Urgent requests need at least 50 characters of detail.", NotificationType.Error); SetFocus(txtRequestDescription),
        SubmitForm(frmRequest)
    )
)
```

Use actual form-card input names after inspecting the form. **`SetFocus` can't target controls inside an edit form, a container, a gallery or a component.** If your inputs live inside `frmRequest` (they do in this course), drop the `SetFocus` calls, show the validation summary at the top of the form, and rely on the error message to point the user to the field. Keep `SetFocus` only for inputs placed directly on the screen, like the Day 16 quick-edit box.

Set submit `DisplayMode` from `frmRequest.Valid` only if disabled-state guidance remains visible. Otherwise keep the action available and explain issues when selected.

## Verification

Test empty, spaces-only, short, valid, past-date and urgent-short-description cases. Confirm only a fully valid record submits.

## Exercises

- **Level 1 — Follow:** Add inline title validation.
- **Level 2 — Modify:** Add the urgent conditional rule.
- **Level 3 — Build:** Build a validation summary that does not duplicate or contradict inline messages.

## Completion checklist

- [ ] Every invalid branch was tested
- [ ] Messages explain corrections
- [ ] Whitespace is not accepted as content
- [ ] Valid data submits once

## Knowledge check

1. Why validate after `Trim`? 2. What is a business-rule validation? 3. Why can disabling Submit harm usability?

<details><summary>Suggested answers</summary>

1. Space-only values are not meaningful. 2. A rule spanning process/context, such as more detail for Urgent. 3. Users may not know what prevents the action.

</details>

## Next

Day 18 handles failures that validation cannot prevent.

## Official reference

- [SetFocus function](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-setfocus)

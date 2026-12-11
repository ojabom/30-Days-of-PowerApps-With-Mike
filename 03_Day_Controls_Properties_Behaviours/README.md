# Day 3 — Controls, Properties and Behaviours

**Estimated time:** 90 minutes
**Capstone milestone:** Create an interactive request preview that reacts to user input before any data source is connected.

## Today’s mission

Today you will build the first interactive part of the request form. Users will enter a request title, select a priority and see a live preview. You will use declarative formulas for calculated properties and behaviour formulas for actions.

## Learning outcomes

By the end of this lesson, you will be able to:

- Choose controls based on the user’s task
- Distinguish declarative properties from behaviour properties
- Reference one control from another formula
- Reset inputs and provide feedback
- Add basic accessibility properties

## Before you begin

Complete Day 2. Read [Control baseline](../docs/control-baseline.md) and determine whether the text input in your Studio uses `Value` or `Text` to expose entered text.

## Concept in plain language

A control is an object the user sees or interacts with. A property describes something about that control.

Some properties calculate a value continuously:

- `Text`
- `Visible`
- `Color`
- `DisplayMode`
- `Width`

Other properties define a behaviour that runs after an event:

- `OnSelect`
- `OnChange`
- `OnVisible`
- `OnSuccess`
- `OnFailure`

Power Fx is declarative when a property automatically recalculates from its dependencies. It is behavioural when an event triggers one or more actions.

## Business scenario

Requesters should understand what they are submitting before they save it. A live summary reduces avoidable errors and creates space for validation messages later.

## Guided build

### Step 1 — Add a form workspace

On `scrRequestForm`, insert a vertical container and name it `conRequestFormBody`.

Inside it, create two child containers:

- `conRequestInputs`
- `conRequestPreview`

Do not pursue perfect responsiveness yet. The purpose today is to keep related controls grouped. Day 6 will configure the complete responsive behaviour.

### Step 2 — Add the request-title input

Inside `conRequestInputs`:

1. Add text named `lblRequestTitle` with value `Request title`.
2. Add a text input named `txtRequestTitle`.
3. Set its accessible label to `Request title`.
4. Set its hint or placeholder text to `Example: Replace damaged monitor`.

Both the modern and classic text input expose the entered text through `Text`, so formulas below use `txtRequestTitle.Text`. The modern text input updates `Text` as you type by default (`TriggerOutput` = `Keypress`); inside a form it defaults to `Delayed`. `OnChange` fires when the control loses focus.

### Step 3 — Add priority selection

1. Add text named `lblPriority` with value `Priority`.
2. Add a dropdown named `drpPriority`.
3. Set its `Items` property to:

```powerfx
["Low", "Normal", "High", "Urgent"]
```

4. Set the default selection to `Normal`. On the modern dropdown the property is `Default` (it was called `DefaultSelectedItems` in earlier releases, so older tutorials still show that name): set it to `"Normal"`. The modern dropdown is still in preview; if it misbehaves, the classic dropdown uses the same `Default` property.
5. Set an accessible label that explains the purpose rather than repeating a decorative heading.

### Step 4 — Build the live preview

Inside `conRequestPreview`, add `lblPreviewHeading`:

```powerfx
"Request preview"
```

Add `lblRequestPreview` and set `Text` to:

```powerfx
If(
    IsBlank(Trim(txtRequestTitle.Text)),
    "Your request title will appear here",
    txtRequestTitle.Text
)
```

Add `lblPriorityPreview` and set `Text` to:

```powerfx
"Priority: " & drpPriority.Selected.Value
```

### Step 5 — Add a contextual priority message

Add `lblPriorityGuidance` and set `Text`:

```powerfx
Switch(
    drpPriority.Selected.Value,
    "Low", "This can be handled when capacity is available.",
    "Normal", "This follows the standard service timeline.",
    "High", "This is affecting important work.",
    "Urgent", "Use urgent only when work is critically blocked.",
    "Select a priority to see guidance."
)
```

Set its `Visible` property:

```powerfx
!IsBlank(drpPriority.Selected.Value)
```

### Step 6 — Add a clear action

Add a button named `btnClearDraft` with text `Clear`.

Set `OnSelect`:

```powerfx
Reset(txtRequestTitle);
Reset(drpPriority);
Notify(
    "Draft fields cleared.",
    NotificationType.Information
)
```

This is your first chained behaviour formula: reset one control, reset another, then provide feedback.

### Step 7 — Add a temporary Continue action

Add `btnContinueRequest` with text `Continue`.

Set its `DisplayMode` property:

```powerfx
If(
    IsBlank(Trim(txtRequestTitle.Text)),
    DisplayMode.Disabled,
    DisplayMode.Edit
)
```

Set its `OnSelect`:

```powerfx
Notify(
    "The request is ready for the next step.",
    NotificationType.Success
)
```

The button should become available automatically when the user enters a non-blank title.

## Formula lab

### Declarative formula

```powerfx
If(
    IsBlank(Trim(txtRequestTitle.Text)),
    DisplayMode.Disabled,
    DisplayMode.Edit
)
```

This formula belongs to `btnContinueRequest.DisplayMode`. It recalculates when the input value changes.

- `Trim` removes leading and trailing spaces.
- `IsBlank` checks whether a meaningful value remains.
- `If` chooses between disabled and editable display modes.

### Behaviour formula

```powerfx
Reset(txtRequestTitle);
Reset(drpPriority);
Notify("Draft fields cleared.", NotificationType.Information)
```

This formula belongs to `btnClearDraft.OnSelect`. It runs only when the user selects the button.

## Verify your work

Test these cases:

| Test | Expected result |
| --- | --- |
| Title is empty | Preview shows placeholder and Continue is disabled |
| Title contains spaces only | Continue remains disabled |
| Valid title entered | Preview updates and Continue becomes enabled |
| Priority changes | Guidance and preview update immediately |
| Clear selected | Inputs reset and an information message appears |

## Common mistakes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `Value` is not recognised | You inserted a classic text input | Use the control’s `Text` property |
| Dropdown value is blank | The selected record has a different field name | Inspect `drpPriority.Selected` in the formula bar and use the field your control returns |
| Continue stays enabled for spaces | Formula checks only `IsBlank` | Apply `Trim` before `IsBlank` |
| Reset returns an unexpected priority | The dropdown default was not configured | Set and test its default selection |
| Several actions show syntax errors | Authoring locale uses different separators | Follow the separator suggestions from the formula bar |

## Exercises

### Level 1 — Follow

Add a multiline description input named `txtRequestDescription` and display its value in the preview.

### Level 2 — Modify

Require both title and description before enabling Continue. The description must contain at least 20 characters after trimming spaces.

Suggested building blocks:

```powerfx
Len(Trim(txtRequestDescription.Text)) >= 20
```

### Level 3 — Build

Add a visual priority indicator whose text and colour change for Low, Normal, High and Urgent. Do not rely on colour alone: the priority word must remain visible.

## Completion checklist

- [ ] The request title updates the preview
- [ ] Priority guidance changes correctly
- [ ] Continue is disabled for blank or space-only titles
- [ ] Clear resets the draft inputs
- [ ] Interactive controls have accessible labels
- [ ] Priority meaning is not communicated by colour alone
- [ ] I saved with `Day 3 - Added interactive request preview`
- [ ] I captured my progress evidence

## Knowledge check

1. Why does a label’s `Text` formula update without an `OnChange` action?
2. What is the purpose of `Trim` in the validation formula?
3. Why should priority not be represented by colour alone?

<details>
<summary>Show suggested answers</summary>

1. It is a declarative formula with a dependency on another control, so Power Fx recalculates it automatically.
2. It removes surrounding spaces so a space-only entry is not treated as meaningful content.
3. Users may not perceive colour consistently, including people with colour-vision impairments. Visible text preserves the meaning.

</details>

## Stretch challenge

Show a live character count below the description input:

```powerfx
Len(txtRequestDescription.Text) & " characters"
```

Add a helpful message when fewer than 20 characters have been entered.

## Next

On Day 4, you will go deeper into Power Fx values, operators, conditions and reusable expressions so you can reason about formulas instead of memorising them.

## Official references

- [Microsoft Power Fx overview](https://learn.microsoft.com/en-us/power-platform/power-fx/overview)
- [Controls and properties in canvas apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/control-reference)
- [Accessibility guidelines](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/accessible-apps)

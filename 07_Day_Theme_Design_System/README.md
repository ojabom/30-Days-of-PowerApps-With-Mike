# Day 7 — Theme and Design System

**Estimated time:** 90 minutes

**Capstone milestone:** Control colour, typography and spacing from one semantic theme.

## Learning outcomes

- Create an app-level theme record
- Use semantic rather than visual token names
- Apply consistent hierarchy and status styling
- Check contrast and interaction states

## Guided build

In **App → Formulas**, add:

```powerfx
AppTheme = {
    Color: {
        Primary: ColorValue("#0B3B5A"),
        Accent: ColorValue("#2A9D8F"),
        Background: ColorValue("#F5F7FA"),
        Surface: Color.White,
        Border: ColorValue("#D8E0E8"),
        Text: ColorValue("#17212B"),
        TextMuted: ColorValue("#5F6B76"),
        Success: ColorValue("#18794E"),
        Warning: ColorValue("#9A6700"),
        Danger: ColorValue("#B42318"),
        Info: ColorValue("#175CD3")
    },
    Space: { XS: 4, S: 8, M: 16, L: 24, XL: 32 },
    Radius: { Control: 8, Card: 12 },
    Type: { Caption: 12, Body: 14, Section: 18, Title: 28 }
};
```

Follow Studio’s locale separator guidance if required. Apply tokens such as `AppTheme.Color.Background`, `AppTheme.Color.Text` and `AppTheme.Space.M` across the shell.

Before you build the theme tokens, turn on modern theming: **Settings → Updates → New → Modern controls and themes**, then pick a starting theme from **Themes** on the command bar. Modern controls read colours from `App.Theme`; your `AppTheme` tokens below cover everything the built-in theme doesn't (status colours, spacing, radii) and the classic controls you still use.

For status colour, define a **user-defined function** once in **App → Formulas** (user-defined functions are generally available) instead of copying the same `Switch` into every gallery:

```powerfx
StatusColor(status: Text): Color =
    Switch(
        status,
        "Approved", AppTheme.Color.Success,
        "Completed", AppTheme.Color.Success,
        "Rejected", AppTheme.Color.Danger,
        "Awaiting Information", AppTheme.Color.Warning,
        "Submitted", AppTheme.Color.Info,
        AppTheme.Color.TextMuted
    );
```

Then use it wherever a status appears. `RequestStatus` is a SharePoint **choice** column (Day 9), so read its text with `.Value`:

```powerfx
StatusColor(ThisItem.RequestStatus.Value)
```

If you're still on the local `colRequests` sample data from Day 5, where status is plain text, use `StatusColor(ThisItem.RequestStatus)` until you switch to SharePoint on Day 10.

Keep the visible status word; colour is reinforcement, not the only meaning. Review default, hover, pressed, focus and disabled states.

## Common mistakes

| Problem | Fix |
| --- | --- |
| Only some controls update | Replace leftover literal values |
| Status disappears without colour | Retain text or labelled icon meaning |
| Theme is huge | Keep repeated, semantic decisions only |
| Status colour is always grey after Day 10 | The column is a choice: pass `ThisItem.RequestStatus.Value` |

## Exercises

- **Level 1 — Follow:** Replace direct screen backgrounds with the theme token.
- **Level 2 — Modify:** Add and use a focus colour.
- **Level 3 — Build:** Design a dark equivalent and verify contrast before adding a toggle.

## Completion checklist

- [ ] Repeated design values are central
- [ ] Status meaning is textual
- [ ] Interaction states are reviewed
- [ ] Saved as `Day 7 - Added central design system`

## Knowledge check

1. Why is `Danger` a better name than `Red`? 2. Why preserve status text? 3. Which values deserve tokens?

<details><summary>Suggested answers</summary>

1. It describes purpose. 2. Colour is not perceived consistently. 3. Repeated or semantically important decisions.

</details>

## Next

Day 8 designs the data model.

## Official references

- [App object](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/app-object)
- [Accessibility checker](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/accessibility-checker)
- [User-defined functions](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/object-app#formulas-property)
- [Use themes in Power Apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/modern-controls/modern-theming)

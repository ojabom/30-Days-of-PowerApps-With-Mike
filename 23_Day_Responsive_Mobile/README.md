# Day 23 — Responsive Mobile Experience

**Estimated time:** 120 minutes

**Capstone milestone:** Complete every core journey on a narrow touch screen.

## Learning outcomes

- Adapt navigation, forms, filters and galleries for narrow widths
- Prevent horizontal clipping and accidental stretching
- Preserve readable type and practical touch targets
- Test browser and Power Apps Mobile behaviour

## Guided build

Use one documented breakpoint, for example:

```powerfx
App.Width < 768
```

At narrow widths:

- Replace sidebar navigation with compact top navigation or a drawer
- Stack form fields and preview areas
- Show the compact request list rather than wide table columns
- Move secondary filters into a panel
- Keep the primary action visible after scrolling when appropriate
- Use concise labels without removing accessible names

For a responsive request-row height, derive it from intended content rather than screen height. Avoid formulas that grow every row because one optional label is visible elsewhere.

Test orientation change and browser resizing. The authoring canvas alone may not reproduce every published responsive behaviour; save, publish to a test audience and run in real players.

## Mobile journey test

1. Launch and identify current user.
2. Open My Requests.
3. Search and clear filters.
4. Create a request with attachment.
5. Correct validation.
6. Submit once.
7. Open the saved request.
8. Return home.

## Exercises

- **Level 1 — Follow:** Repair one clipping issue.
- **Level 2 — Modify:** Create the mobile filter panel.
- **Level 3 — Build:** Test the full journey at 320, 375 and 430 widths and record defects.

## Completion checklist

- [ ] No core journey requires horizontal scrolling
- [ ] Touch actions are practical
- [ ] Text remains readable
- [ ] Real published player was tested
- [ ] Orientation change was reviewed

## Knowledge check

1. Why not simply shrink the desktop UI? 2. What should mobile filters do? 3. Why test the published player?

<details><summary>Suggested answers</summary>

1. Tasks, hierarchy and available space change. 2. Remain discoverable without dominating the screen. 3. Authoring does not reproduce every responsive condition.

</details>

## Next

Day 24 completes every professional UX state.

## Official reference

- [Create responsive layouts](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/create-responsive-layout)

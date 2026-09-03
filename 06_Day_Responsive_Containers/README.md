# Day 6 — Responsive Containers

**Estimated time:** 120 minutes

**Capstone milestone:** Adapt the app intentionally across phone, tablet and desktop widths.

## Learning outcomes

- Configure responsive display settings
- Use vertical and horizontal auto-layout containers
- Apply fill portions, minimum sizes, padding, gaps and wrapping
- Define and test purposeful breakpoints

## Guided build

Save a `Before Day 6 responsive rebuild` version. In **Settings → Display**, turn off Scale to fit, Lock aspect ratio and Lock orientation where shown.

Create a root vertical container on each screen:

```powerfx
Width = Parent.Width
Height = Parent.Height
X = 0
Y = 0
```

Use responsive padding such as `If(App.Width < 768, 16, 24)`. Add fixed-height header and flexible workspace regions. Inside the workspace, add navigation and main-content containers.

Where the control supports a formula-driven direction:

```powerfx
If(App.Width < 900, LayoutDirection.Vertical, LayoutDirection.Horizontal)
```

Otherwise create narrow and wide presentation shells with complementary `Visible` formulas. Duplicate presentation only—not business logic.

Stack `conRequestInputs` and `conRequestPreview` below 900 pixels. On wide screens, let the main region take the larger fill portion. Constrain very wide content with `Min(Parent.Width, 1200)`.

## Test matrix

| Width | Expected behaviour |
| ---: | --- |
| 375 | One column; no clipping; touch actions reachable |
| 768 | Comfortable stacked/transitional layout |
| 1024 | Useful two-column regions |
| 1440 | Readable maximum content width |

## Common mistakes

| Problem | Fix |
| --- | --- |
| Everything stretches | Add an inner maximum width |
| Controls overlap | Remove manual X/Y positioning inside auto-layout regions |
| Mobile cards are excessively tall | Review fixed child heights and flexible height |
| Scroll hides first content | Use Start alignment in scroll containers |

## Exercises

- **Level 1 — Follow:** Stack request input and preview below 900 pixels.
- **Level 2 — Modify:** Create a narrow header that preserves title and primary action.
- **Level 3 — Build:** Document every major region’s behaviour at all four test widths.

## Completion checklist

- [ ] Root containers fill each screen
- [ ] Narrow screens have no horizontal clipping
- [ ] Primary actions remain reachable
- [ ] Four widths were tested
- [ ] Saved as `Day 6 - Rebuilt responsive app shell`

## Knowledge check

1. Why is Scale to fit not responsive design? 2. What should happen when two columns become too narrow? 3. Why constrain wide content?

<details><summary>Suggested answers</summary>

1. It scales a fixed composition. 2. Stack or change presentation. 3. To preserve readable line length and hierarchy.

</details>

## Next

Day 7 centralises the visual system.

## Official references

- [Build responsive canvas apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/build-responsive-apps)
- [Create responsive layouts](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/create-responsive-layout)
